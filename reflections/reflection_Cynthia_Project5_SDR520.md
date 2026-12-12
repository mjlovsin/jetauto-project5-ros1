# Project 5: JetAuto Navigation Reflection

**Name:** Cynthia Salazar  
**Course:** SDR520

## Assessment questions

**1. What is the difference between mapping and navigation?**

Mapping creates a representation of the robot’s surroundings. Navigation uses that saved map to determine where the robot is and plan how to reach a destination. In Project 4, the group created the map. In Project 5, the robot used it to move autonomously.

**2. What is localization and why is it necessary?**

Localization estimates the robot’s position and orientation within the map. The navigation system needs this information to plan a route from the correct starting point. During our testing, I helped my teammate compare the robot’s actual position with its estimated pose in RViz and adjust it to match more closely.

**3. What does the global planner do?**

The global planner calculates an overall route from the robot’s estimated position to the selected goal, using the map and the navigation costs assigned to different areas.

**4. What does the local planner do?**

The local planner determines the robot’s immediate movement while following the overall route. It uses nearby sensor readings and the local costmap to adjust movement around obstacles. Our obstacle run demonstrated this behavior when the robot changed its route around the backpack.

**5. How does the robot detect and avoid obstacles?**

The LiDAR detects surrounding surfaces. These readings update costmaps, which represent obstacles and the areas around them that the robot should avoid. When enough space remains, the navigation system can guide the robot around an obstacle. In our test, the robot passed around the backpack instead of continuing straight into it.

**6. What happens if no valid path exists?**

If the navigation system cannot find a safe route, the robot may stop, attempt configured recovery behaviors, or report that the goal could not be reached. Recovery can include clearing costmaps or attempting to plan again. Our recordings demonstrate an available detour around the backpack, rather than a completely blocked route.

**7. How does RViz help during navigation?**

RViz displays the saved map, the robot’s estimated pose, sensor information, costmaps, and planned paths. It also allows the operator to set the initial pose and send navigation goals. During our project, it helped us compare the robot’s estimated position and direction with its actual placement in the room.

## Performance analysis

The group used approximately four navigation goals, based on my recollection: a forward goal, intermediate goals to guide the turn, and a return goal. The recordings do not show every goal selection clearly enough to confirm the exact count.

| Run | Obstacles? | Observed result | Navigation behavior | Issues observed |
|---|---|---|---|---|
| Clear-path route | No added obstacle | The robot travelled through the area and returned toward the starting area | Followed the selected route and changed direction | The wall appeared slightly closer in the map display than it was in the room |
| Repeated route | Backpack added | The robot passed around the backpack and returned toward the starting area | Changed its movement to take a detour around the obstacle | Clearance near a desk leg was tight during the return |

## Reflection

### What our group did

Our group used the saved map from Project 4 to navigate the JetAuto autonomously. Navigation goals were selected in RViz to move it forward, guide it through a turn, and bring it back toward the starting position. The route was first tested without an added obstacle. After charging the robot and adjusting its estimated pose in RViz, the group repeated the route with a backpack placed in its path.

### My role

I helped my teammate adjust the robot’s estimated position and direction in RViz by comparing the display with its actual position in the room. My teammate operated the controls while I gave feedback on the adjustment. I also recorded the robot during testing and placed the backpack for the obstacle run.

### What worked

The robot completed the clear-path movement without hitting a wall, even though there was a slight mismatch between the map display and the real space. During the obstacle run, it went around the backpack without hitting it and returned toward the starting area. This showed me how navigation can use a saved map while still responding to an obstacle introduced after mapping.

### What went wrong and why

The first run showed a slight mismatch between the robot’s representation of the space and the actual room. The wall appeared closer than it really was. The map had been created while the robot’s battery was low, which I suspected contributed to the earlier mapping problems, but this was not tested separately.

Before the obstacle run, the robot was charged and its estimated position and direction were corrected in RViz. This adjustment changed the robot’s localization estimate, rather than editing the saved map. Because both changes happened before the second run, I cannot say how much improvement came from charging and how much came from correcting the pose.

The return recording also shows tight clearance near a desk leg. Although the robot avoided the backpack, this is something I would examine more carefully before describing the whole route as having comfortable clearance.

### What I would improve next time

I would start with a charged battery and carefully check the robot’s pose in RViz before sending goals. I would also record each waypoint and its result during testing, so the performance table could report an exact count instead of relying on memory. Recording the RViz screen alongside the robot would make it easier to connect changes in the planned path with the physical movement.

I would also check clearance around furniture throughout the route, including the return to the starting area.

### Takeaway

This project helped me understand why having a saved map is only part of autonomous navigation. The robot also needs a useful estimate of where it is within that map and current sensor information about obstacles. Helping adjust its pose in RViz made localization more concrete for me. Watching it go around the backpack showed how the robot could adapt its movement while still working toward the selected goal.

## GenAI declaration

I used Codex to help organize this reflection, clarify technical concepts, and review visual samples from the group’s recordings. The personal observations and description of my contribution came from my experience during the project.
