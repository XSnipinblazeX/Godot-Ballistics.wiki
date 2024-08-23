
## Detailed Technical Explanation of the Armor Script

### Overview

The `armor` script is designed to simulate the behavior of armor plates in a 3D environment. It calculates how projectiles interact with these plates, focusing on penetration resistance, armor angles, and fuse mechanisms. This script helps in determining the effectiveness of armor against incoming projectiles and managing shell detonations.

### Key Variables

1. **`penetration_resistance`**:
   - **Purpose**: Defines the resistance each armor plate offers against projectile penetration.
   - **Details**: Array representing resistance values for different plates.

2. **`constructiveArmorAngle`**:
   - **Purpose**: Adjusts resistance based on the armor plate's angle relative to its in-game orientation.
   - **Details**: Array of angles in degrees, each representing how much the plate's effective resistance is modified by its orientation.

3. **`distanceBetweenPlatesM`**:
   - **Purpose**: Specifies the distances between consecutive armor plates.
   - **Details**: Array representing the distance between each plate in meters, crucial for determining whether a projectile will hit subsequent plates or exit the armor array.

4. **`PlateDimensions`**:
   - **Purpose**: Provides the width and height of each plate.
   - **Details**: Array of `Vector2` objects where X is the width and Y is the height of each plate.

5. **`yield_strength`**:
   - **Purpose**: Indicates the material strength of each plate before it deforms.
   - **Details**: Array representing the yield strength values for different materials, used to assess how much force the plates can withstand.

6. **`damage_control_node`**:
   - **Purpose**: A reference to a node handling post-impact damage control.
   - **Details**: Allows integration with other scripts for managing effects or responses after armor impacts.

### Detailed Method Descriptions

#### 1. `is_armor_plate() -> bool`

- **Function**: Confirms that the node represents an armor plate.
- **Purpose**: Simplifies identification of nodes that act as armor plates in the scene, ensuring only these nodes are considered for armor calculations.

#### 2. `fuse_shell(fuseSensitivity, angle) -> bool`

- **Function**: Determines if a projectile's shell will detonate based on fuse sensitivity and impact angle.
- **Details**:
  - **Fuse Sensitivity**: Represents the threshold for detonation. If the energy from the impact is greater than or equal to this sensitivity, detonation occurs.
  - **Impact Angle**: Affects how the penetration resistance is perceived. A greater angle means higher effective resistance.
  - **Fuse Failure Probability**: Introduces a small chance of fuse failure, simulating rare malfunctions.

  **Calculation**:
  ```gdscript
  return fuseSensitivity <= (penetration_resistance[0] / cos(angle))
  ```
  This compares the fuse sensitivity to the adjusted penetration resistance, factoring in the impact angle. If the sensitivity is less than or equal to this value, detonation is triggered.

#### 3. `get_penetration_resistance(theta, point) -> float`

- **Function**: Calculates the effective armor thickness that a projectile must penetrate, considering the impact angle and hit point.
- **Details**:
  - **Local Space Calculation**: Converts the hit point from global to local space for accurate distance and angle computations.
  - **Armor Thickness Calculation**:
    - Iterates through the `penetration_resistance` array to compute cumulative armor thickness.
    - **Distance Calculation**:
      ```gdscript
      var newDist = abs(distanceBetweenPlatesM[index] / cos(theta))
      ```
      Determines the distance between plates adjusted for the impact angle.
    - **Effective Thickness**:
      ```gdscript
      armorThickness += abs((armor / cos(theta + deg_to_rad(constructiveArmorAngle[index]))))
      ```
      Adjusts resistance based on the impact angle and plate orientation.

  Returns the total thickness of armor that must be penetrated. If the projectile exits the armor array before hitting the next plate, the calculation stops.

#### 4. `get_yield_strength() -> float`

- **Function**: Computes the average yield strength of all armor plates.
- **Details**:
  - **Average Calculation**:
    ```gdscript
    var strength = 0
    for armor in penetration_resistance:
        strength += yield_strength[index]
        index += 1
    return (strength / yield_strength.size())
    ```
    Sums the yield strengths of all plates and averages them. This provides a general measure of the armor's resistance to deformation.

### Summary

The `armor` script effectively simulates armor plate interactions by calculating how projectiles penetrate or deform the plates. It integrates detailed calculations for penetration resistance, impact angles, and fuse activation. The script ensures realistic armor behavior while managing complex interactions and responses to incoming projectiles.

---