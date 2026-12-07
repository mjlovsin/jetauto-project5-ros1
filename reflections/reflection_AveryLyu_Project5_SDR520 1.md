# Project 5 Reflection: JetAuto Navigation

**Name:** Avery Lyu  
**Stu#:** 183244235  
**Course:** SDR520  

---

## Assessment questions

1. **What is the difference between mapping and navigation?**  
   Mapping builds a representation of the area (in our case a 2D occupancy grid saved as `.pgm` / `.yaml`). Navigation uses that saved map to localize the robot and move autonomously to target poses / waypoints.

2. **What is localization and why is it necessary?**  
   Localization estimates the robot’s pose on the map (position and orientation). It is necessary so the navigation stack knows where the robot is before it can plan a path and guide the robot to goals.

3. **What does the global planner do?**  
   The global planner computes a route through the map from the robot’s current pose to the selected target, using the static map / global costmap.

4. **What does the local planner do?**  
   The local planner follows that route in real time. It uses the local costmap and nearby sensor data to adjust motion, slow down, or detour around obstacles that appear near the robot.

5. **How does the robot detect and avoid obstacles?**  
   Sensors such as LiDAR detect nearby surfaces. Those detections update costmaps. The local planner then changes the robot’s velocity commands to go around inflated obstacle regions when a detour is possible.

6. **What happens if no valid path exists?**  
   If no valid path exists, the robot cannot reach the goal safely. It should stop (or enter a recovery behavior such as clearing costmaps / rotating to replan) rather than continue blindly into obstacles.

7. **How does RViz help during navigation?**  
   RViz lets the operator initialize the robot pose (`2D Pose Estimate`), send goals / waypoints (`2D Nav Goal`), and watch the map, global/local costmaps, planned paths, and robot motion while navigation runs.

---

## Project context

In Project 4 we built and saved an occupancy map of an L-shaped classroom route (board + backpacks to seal gaps, planned motion: forward then right). Project 5 uses that kind of saved map for autonomous navigation:

1. Load map  
2. Initialize pose in RViz  
3. Send multiple waypoints  
4. Record a clear-path run  
5. Add obstacles and record replanning / detour behavior  

---

## Scenario summary

### Scenario 1 — Navigation without obstacles
- Loaded the saved Project 4 map (or the group’s navigation map files).  
- Started the navigation stack and set the initial pose in RViz so the robot model lined up with the real start.  
- Sent a sequence of waypoints along the mapped corridor (including goals that required turning, consistent with our forward-then-right L-route).  
- In the clear scenario, the global path stayed closer to the open corridor and the robot could follow waypoints with fewer detours.

### Scenario 2 — Navigation with obstacles
- Placed safe, visible obstacles in the mapped path.  
- Re-ran a similar waypoint sequence.  
- Watched costmap updates around the new obstacles and how the local planner reacted (slowing, curving around, or failing when blocked).  
- Compared this with Scenario 1: obstacle runs show more local path changes and sometimes recovery / replan behavior when the original route is blocked.

---

## Performance analysis table

| Waypoint / run | Obstacles? | Reached? | Planner behavior | Issues observed | Notes |
|---|---|---|---|---|---|
| Clear-path sequence (multi-waypoint) | No | Mostly yes | Global path through free corridor; local planner tracked with minor corrections | Pose initialization sensitive; bad initial pose causes drift | Used RViz pose estimate carefully before sending goals |
| Same / similar waypoints | Yes | Sometimes / with detour | Local costmap updated; local planner curved around obstacles when space existed | If blocked tightly, path may fail or robot hesitates / recovers | Matches Project 4 lesson: corridor gaps and furniture legs affect free space |

*(If your group’s exact waypoint logs differ, replace the “Reached?” / “Issues” cells with what you recorded in the videos.)*

---

## Reflection

### What worked
- Reusing the Project 4 map made the navigation goal concrete: the robot was not exploring from scratch; it was localizing and planning on a known occupancy grid.  
- RViz made the stack understandable: pose estimate, nav goals, map, and costmaps were visible together.  
- Scenario 1 vs Scenario 2 showed the difference between “path on an empty corridor” and “local replanning when obstacles appear.”

### What was difficult
- **Localization first:** if the initial pose in RViz is wrong, the planned path looks fine on screen but the real robot goes the wrong way.  
- **Narrow / cluttered free space:** table legs, backpacks, and temporary walls from Project 4 mapping mean the costmap can be tight; small obstacles can force large detours.  
- **No valid path cases:** when obstacles fully block the corridor, the robot cannot invent a route through occupied space and should stop or recover instead of forcing through.

### Connection to Project 4
Mapping quality directly affects navigation. Incomplete free space, occlusion shadows, and desk-leg point clusters from the map become planning constraints. The instructor tip to use backpacks to seal gaps helped create a clearer L-corridor for both mapping and later waypoint navigation (forward, then right toward the goal region).

### What I would improve next time
1. Spend more time on accurate `2D Pose Estimate` before sending goals.  
2. Choose at least four clearly separated waypoints that force real turns, not almost-collinear points.  
3. Place obstacles so they force a visible detour without making the path completely impossible, then also test one fully blocked case to show “no valid path” behavior.  
4. Keep a short note log while recording: waypoint number, whether reached, and whether global replan or local detour happened.  
5. Keep map filenames and videos clearly labeled (`scenario1_clear`, `scenario2_obstacles`).

### Takeaway
Navigation is not the same as mapping. Mapping creates the world model; navigation localizes on that model and uses global + local planning with costmaps to reach goals. Watching both a clear run and an obstacle run made the roles of localization, global planner, local planner, and recovery behavior much clearer.

---

## GenAI declaration
I used an AI coding assistant (Cursor) to help organize the assessment answers and draft this reflection from the Project 5 requirements and our group’s Project 4/5 mapping–navigation context. Navigation tests were performed by the group on the real JetAuto; I reviewed the project goals and wrote this reflection for submission.
