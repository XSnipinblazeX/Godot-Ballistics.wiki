# How It Works

## Initialization and Variables

### Variables
- **`mass`**: Defines the mass of the projectile.
- **`iV`**: Sets the initial velocity magnitude of the projectile.
- **`direction`**: Specifies the initial travel direction of the projectile as a `Vector3`.
- **`spin`**: Represents the initial angular velocity vector of the projectile.
- **`angDamp`**: Angular damping coefficient to simulate spin reduction.
- **`linDamp`**: Linear damping coefficient to simulate air resistance.
- **`Dia`**: Diameter of the projectile.
- **`area`**: Cross-sectional area of the projectile exposed to air resistance.
- **`Air_density`**: Density of the air through which the projectile travels.
- **`rps`**: Revolutions per second of the projectile’s spin.
- **`GRAV`**: Acceleration due to gravity.
- **`MoI`**: Moment of inertia, affecting how the spin changes.
- **`max_time`**: Maximum time for simulation.
- **`time_step`**: Time increment for updating the simulation.
- **`file_path`**: Path for saving and loading simulation data.
- **`tnt`**: Mass of TNT for penetration calculations.
- **`capped`**, **`ballisticCap`**, **`fuseSensitivity`**, **`fuseDelayDistance`**: Parameters related to penetration, fusing, and ballistic caps.

## Penetration Calculation (`_get_penetration_over_speed`)

### Purpose
Calculates the projectile’s penetration capability based on its speed and mass.

### Equation
The penetration is calculated using the formula:

$' \[
\text{penetration} = \left(\frac{v^{1.43} \cdot m^{0.71}}{kf_{br}^{1.43} \cdot \left(\frac{cal}{100}\right)^{1.07}}\right) \cdot 100 \cdot k_{nap} \cdot kf_{apcbc}
]\ '$

Where:
- \( v \) is the velocity of the projectile.
- \( m \) is the mass of the projectile.
- \( kf_{br} \) is the calibration factor related to ballistic resistance.
- \( cal \) is the calibration value related to diameter.
- \( k_{nap} \) is a factor dependent on TNT mass.
- \( kf_{apcbc} \) is a factor related to armor-piercing capability.

## Simulation Initialization (`_ready`)

### Purpose
Sets up the initial conditions for the projectile's trajectory simulation and handles data storage.

1. Initializes velocity and position.
2. Calculates air resistance.
3. Loads or simulates data based on whether the data file exists.

## Data Simulation (`simulate_data`, `compute_data`)

### Purpose
Simulates the projectile’s trajectory over time and saves the results.

1. **`compute_data`**:
   - Computes velocity and spin for each time step.
   - Applies gravity, drag, and Magnus effect.
   - Stores the results in arrays for later use.

2. **`simulate_data`**:
   - Calls `compute_data` to generate data.
   - Saves the simulated data to a file.

## Movement Calculation (`Move`)

### Purpose
Calculates the new velocity of the projectile considering gravity, air drag, and Magnus effect.

### Equations

- **Gravity Effect**:
  $' \[
  \text{velocity}_y = \text{velocity}_y + GRAV \cdot \text{delta}
  \] '$

- **Drag Force**:
  $' \[
  \text{dragforce} = \text{airRes} \cdot \text{velocity.lengthsquared()} \cdot linDamp
  \] '$
  $' \[
  \text{velocity} = \text{velocity} - \text{velocity.normalized()} \cdot \text{dragforce} \cdot \text{delta}^2 \cdot \text{timestep}
  \] '$

- **Magnus Effect**:
 $' \[
  \text{magnusforce} = \left(\text{spin} \cdot rps\right) \cdot \frac{Dia}{2} \cdot \frac{1}{\text{mass} \cdot (\text{velocity.length()} \cdot 2)}
  \]
  \[
  \text{velocity} = \text{velocity} + \text{magnusforce} \cdot \text{delta}
  \] '$

## Collision Detection (`_physics_process`)

### Purpose
Detects collisions and calculates the impact effects.

1. Uses raycasting to predict the projectile’s next position and check for collisions.
2. If a collision is detected:
   - Updates the projectile’s position.
   - Calls a collision handler to process the collision effects.
   - Adjusts velocity and spin based on the collision response.

## Data Storage (`save_data`, `load_data`)

### Purpose
Handles the saving and loading of simulation data.

1. **`save_data`**:
   - Saves velocity and spin data to a JSON file.

2. **`load_data`**:
   - Loads velocity and spin data from a JSON file.

   Parses and converts JSON data into usable format for simulation.

## Summary

This script simulates the trajectory of a projectile taking into account gravity, drag, Magnus effect, and penetration characteristics. It uses advanced calculations to predict the projectile’s behavior and incorporates data storage to optimize performance. The simulation can be adjusted with various parameters to match different projectile types and conditions.
