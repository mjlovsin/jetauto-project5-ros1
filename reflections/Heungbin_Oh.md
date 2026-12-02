## Assessment questions
1. What is the difference between mapping and navigation?

   Mapping builds a representation of the area, while navigation uses a saved map to localize the robot and move autonomously to target points.

2. What is localization and why is it necessary?

   Localization estimates the robot's pose on the map. It is necessary so the navigation system can plan and guide the robot to its targets.

3. What does the global planner do?

   The global planner plans a route through the map from the robot's current pose to the target.

4. What does the local planner do?

   The local planner handles movement along the route, responding to nearby obstacles and costmap changes by adjusting the robot's motion.

5. How does the robot detect and avoid obstacles?

   Sensors provide information about obstacles. Costmaps represent them for navigation, and the local planner can detour around them.

6. What happens if no valid path exists?
 
   if no valid path exists, the robot can’t reach the goal and should stop rather than continue.

7. How does RViz help during navigation?

   RViz lets the operator initialize the robot's pose, send waypoints, and observe the map, costmaps, and planner behavior during navigation.