Make sure all scripts are accessible and there are no compiler errors




For the bullet:

Attach the SaveableTrajectory script to your projectile(meshinstance3D)

Fill out the variables.

**Make sure to set the projectile ID and the filepath where the cache will be saved**

Add a child node to the projectile and attach the custom collision handler.

Assign that node to the main projectile script.

Firing and spawning has yet to be implemented. So you'll have to come up with your own solution. I just make the ballistics and damage model. Everything else is up to you

Repeat for raycast.

For possible targets/vehicles:

For the main vehicle attach the Damage Control and add the modules (any node that contain a transform variable) and their appropriate health. And position them where ever.

For the armor:

Attach the armor script to the StaticBody3D.

For spaced armor, specify the armor thickness (penetration resistance), constructive angle, and distance between plates in the array and (if this version is implemented) yield strength. 

*NOTE: Constructive armor angle is RELATIVE to the angle of the ACTUAL mesh

If there is a vehicle or damage model that if the shell penetrated should interact with. Attach the Damage control to the armor plate.

