Myles Reflection 
Assessment questions
1. What is the difference between mapping and navigation?

Mapping is generating the environment for the robot to understand its surroundings. navigation then uses said map to determine the robot's location and plan a route towards our selected location.

2. What is localization and why is it necessary?

Localization is the way we determine the robot's position and orientation within a map, it is necessary so that the robot can figure out where it's facing and its location so that it knows how to start its routing for it to know where it needs to go.

3. What does the global planner do?

The global planner determines the path from the robot's current position to the designated location, its job is to find a valid route from where it is to where we want it to go while avoiding obstacles

4. What does the local planner do?

Local planner determines the robot's movements while following the path determined by the global planner, it uses the sensor data and map to adjust the robot's speed and direction.

5. How does the robot detect and avoid obstacles?

Our class robots use LiDAR to detect its surroundings and obstacles, this is used to update the costmaps for the local planner, this allows the nav to adjust the robot's movement to find a path around obstacles, we saw this happen when it navigated around my backpack in the demo we took for the video.

6. What happens if no valid path exists?

If no valid path exists the robot should stop instead of trying to continue into the obstacle, depending on if set or not it may attempt rotating to see if there are other paths available,

7. How does RViz help during navigation?

RViz allows us to see the saved map, its estimated position as well as sensor readings costmaps, and its planned paths, it also allows us to set the robot's initial position and orientation, during the testing we used RViz to help monitor the robot's movement and compare its perceived position to its actual position in the room
