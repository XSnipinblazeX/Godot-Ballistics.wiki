### Overview

This script simulates projectile interactions with armor or other solid materials, determining the outcomes such as penetration, ricochet, and stopping. It relies on detailed ballistic physics and empirical logic to simulate these interactions realistically. The script integrates collision data from a projectile and evaluates the results based on various physical properties and conditions.

### Key Physics Concepts

1. **Kinetic Energy (KE) Directed Towards the Normal (`eKn`)**:
   - The kinetic energy directed towards the normal of the armor plate is critical as it represents the component of the projectile's energy that impacts the armor surface directly. This energy influences whether the projectile will penetrate or ricochet.
   - **Calculation**:
     ```gdscript
     var Vn = speed * cos(angle)
     var eKn = 0.5 * mass * Vn * Vn
     ```
     Here, `Vn` is the component of the projectile’s velocity that is perpendicular to the armor plate (normal to the surface). The kinetic energy (`eKn`) is then computed using this velocity component, which is essential in evaluating the impact.

2. **Penetration Threshold Energy (`Ep`)**:
   - The energy required to penetrate the armor is based on the armor’s thickness, the projectile’s cross-sectional area, and the armor's yield strength. This threshold determines whether the projectile can breach the armor.
   - **Calculation**:
     ```gdscript
     var Ep = thickness * area * yield_strength
     ```
     `Ep` represents the energy needed to penetrate the armor plate. It combines the material’s resistance (yield strength) with the physical dimensions of the armor and the projectile.

3. **Penetration, Ricochet, and Stopping Logic**:
   - **Penetration (`p`)**: If the kinetic energy (`eKn`) is sufficient to overcome the penetration threshold (`Ep`), the projectile penetrates the armor.
     ```gdscript
     result.p = eKn >= ((Ep / 100) * 0.85)
     ```
     The condition checks if `eKn` is greater than or equal to 85% of the energy required for penetration. This threshold allows for some variation and account for real-world inefficiencies.
   
   - **Stopping (`s`)**: If the projectile doesn’t penetrate but the energy is still relatively high, it may be stopped by the armor.
     ```gdscript
     result.s = (eKn / (Ep / 100)) >= 0.2 and not result.p
     ```
     This condition evaluates if the kinetic energy is sufficient to cause significant damage or stopping but not enough to penetrate.

   - **Ricochet (`r`)**: If the energy is insufficient for penetration and the angle is too steep for effective stopping, the projectile may ricochet.
     ```gdscript
     result.r = (eKn / (Ep / 100)) < 0.2 and not result.s
     ```
     This condition checks if the kinetic energy ratio is below 20% and if the projectile neither penetrates nor stops.

4. **Kinetic Energy Ratio (`KER`)**:
   - Provides a ratio of the kinetic energy of the projectile to the energy required to penetrate the armor.
   - **Calculation**:
     ```gdscript
     result.KER = (eKn / (Ep / 100))
     ```
     This ratio helps in assessing the overall effectiveness of the projectile in terms of its penetration capability.

### Detailed Function Analysis

#### `armor_interation(mass, diameter, speed, yield_strength, thickness, angle) -> Dictionary`

- **Purpose**: Evaluates the interaction between a projectile and an armor plate based on physical properties and impact conditions.
  
- **Physics Implementation**:
  - **Projectile Area**:
    ```gdscript
    var area = PI * ((diameter / 2) * (diameter / 2))
    ```
    Calculates the cross-sectional area of the projectile, which influences the energy transfer and penetration.

  - **Normal Velocity Component**:
    ```gdscript
    var Vn = speed * cos(angle)
    ```
    The component of the velocity normal to the armor surface is used to compute the effective kinetic energy impacting the armor.

  - **Normal Kinetic Energy (`eKn`)**:
    ```gdscript
    var eKn = 0.5 * mass * Vn * Vn
    ```
    Represents the kinetic energy directed towards the armor’s surface, critical for assessing the impact’s effectiveness.

  - **Penetration Threshold Energy (`Ep`)**:
    ```gdscript
    var Ep = thickness * area * yield_strength
    ```
    Computes the required energy to breach the armor based on its physical properties.

#### `_explode_at_pos(pos, vehicle, shell, shellDir, velocity)`

- **Purpose**: Manages the explosion effects when the projectile detonates.
  
- **Physics and Logic**:
  - **Fragmentation Angle**:
    ```gdscript
    var angle = (85 / (velocity.length() / 1000)) / 2
    ```
    Determines the angle at which fragments are projected, influenced by the shell’s velocity. Higher velocity results in a larger angle of fragmentation.

  - **Damage Application**:
    ```gdscript
    vehicle.damage_control_node.apply_fragment_damage(pos, shellDir, angle, shell.tnt, shell.tnt * 3500)
    vehicle.damage_control_node.apply_explosion_damage(pos, shell.tnt)
    ```
    Applies damage to the vehicle based on the explosion’s position, direction, and intensity.

  - **Cleanup**:
    ```gdscript
    shell.queue_free()
    ```
    Removes the shell from the scene, indicating it has been processed and no longer exists.

#### `handle_collision(object, collider, velocity, spin, _normal, penetration, hitPos) -> Dictionary`

- **Purpose**: Determines the outcome of a projectile collision with an armor or solid object.

- **Physics Implementation**:
  - **Impact Angle**:
    ```gdscript
    var theta = acos(abs(velocity.normalized().dot(_normal)))
    ```
    Computes the angle between the projectile’s velocity vector and the armor normal. This angle is crucial for determining how the projectile impacts the surface.

  - **Fuse Activation**:
    ```gdscript
    var fused = collider.fuse_shell(object.fuseSensitivity, theta)
    ```
    Checks if the shell’s fuse activates based on its sensitivity and impact angle. This decides whether the shell will detonate upon impact.

  - **Penetration Resistance**:
    ```gdscript
    var armorT = collider.get_penetration_resistance(theta, hitPos)
    ```
    Retrieves the resistance value of the armor at the impact point, influencing the penetration calculations.

  - **Depth of Penetration**:
    ```gdscript
    depth = (penetration / armorT)
    ```
    Calculates how much of the armor is penetrated based on the armor’s resistance and the projectile’s penetration depth.

  - **Penetration and Ricochet Logic**:
    - **Penetration**:
      ```gdscript
      if penetration >= (armorT * randf_range(0.6, 0.7)) or armorResponse.KER > 0.5:
      ```
      Determines if the projectile penetrates based on the calculated depth and kinetic energy ratio.

    - **Premature Detonation**:
      ```gdscript
      if depth < 0.8 and randi_range(0, 38) >= randi_range(0, 10000):
      ```
      Evaluates the chance of premature detonation if penetration is below 80%.

    - **Ricochet**:
      ```gdscript
      if armorResponse.r and depth < 0.45:
      ```
      Handles scenarios where the projectile ricochets off the surface based on energy and impact angle.

    - **Stopping**:
      ```gdscript
      else:
          collision_response.velocity = Vector3.ZERO
      ```
      Manages situations where the projectile is stopped by the armor.

- **Collision Response**:
  - Updates projectile’s velocity, spin, and active status based on the impact outcomes. Adjusts the projectile’s trajectory and behavior post-impact.

### Summary

This script models the complex interactions between projectiles and armor by integrating advanced ballistic physics and empirical logic. It simulates how projectiles interact with armor based on kinetic energy, impact angles, and material properties. The script determines penetration, ricochet, or stopping outcomes and manages the effects of explosions and damage. Through detailed calculations and conditions, the script aims to provide realistic projectile behavior in a 3D environment.

---