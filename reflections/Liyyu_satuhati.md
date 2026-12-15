# Project 5 reflection: JetAuto navigation

## What worked
- We navigated on the map we saved in Project 4 (`explore`). RViz showed it with the costmaps drawn over it.
- We sent targets with 2D Nav Goal in RViz, and the robot drove to different parts of the area without us using the keyboard.
- Without obstacles, the robot drove across the open floor both ways. One time it started beside the desks, passed the end of the divider, went into the far corner, turned and stopped. We didn't see it touch anything, but the divider blocks the view for part of that.
- With a backpack in the way, the robot didn't stop. It went around through the narrow gap on the desk side.
- In RViz we could see where the robot thought it was, where the walls and obstacles were, and where we had put the goal.

## Problems and likely causes
| What we saw | Likely cause |
|---|---|
| The robot squeezed between the desk and the backpack with very little room, and may have brushed the bag. | The bag made a tight passage even tighter. With a small footprint or inflation radius, the planner will accept a gap like this. |
| The robot ended up right against a desk leg, apparently touching it, then turned in place beside it. It looked like a rotate recovery, but we didn't capture the terminal log to confirm that. | The LiDAR only gets a few points from a thin leg, and it can't sense parts of the robot above its scan plane. The footprint, inflation or localization may also have been off. We can't tell which from the video. |
| Much of the Project 4 map is unknown or speckled with small obstacles. | We only covered part of the area while mapping. That limits where we can place goals, and the leftover furniture points become inflated spots in the costmap that take up free space. |

## Troubleshooting
- We watched RViz next to the real robot. This helps separate a planning problem (the path runs too close to an obstacle) from a localization problem (the laser scan doesn't line up with the map walls).
- We sent new goals from RViz during the run.

## What we would change next time
1. Make a better map first. We would cover the whole zone and save it under a clear name.
2. Increase the inflation radius and check the footprint, including the arm and camera mast, so the robot stays farther from legs and bags.
3. Set 2D Pose Estimate before the first goal and check that the scan lines up with the walls.
4. Lower the local planner's maximum speed and turn rate near obstacles.
5. Mark at least four waypoints on the floor, run the same sequence with and without obstacles, and record the robot and the RViz screen together.
6. Write down for each waypoint whether the robot reached it and whether it replanned or ran a recovery behavior.

## Takeaway
In Project 4 we made a map of the room. This time the robot used that map and live LiDAR data to work out where it was and drive to a goal. We didn't see any problems with nothing in the way. It also got around the bag, though it came very close to both the bag and a desk leg. We would start by making a more complete map and using more cautious costmap settings.
