### New launch visualizer update

As some may know I removed the previous launch detection code and added a new one based on some math I did, the previous code used math to determine if the next frame position was inside a stage for surface collision and intersecting two lines when falling for platforms.

However this code was not functional for stages that weren't closed or if they were a line (like walk-offs or stages like Castle Siege) so I decided to work it from scratch

Collision detection update:
- There are character states which help the calculator determine if it's being launched, if it's sliding on a surface or is colliding with a wall to determine the math to be done for that frame
- Collisions are based on intersections, launch angle and stage line passthrough angle
- Sliding on floor uses stage layout data, so it takes into account slopes angle

Regarding distance calculation all values were fixed to 6 decimals in an attempt to simulate float precision instead of double so it makes speed and position more precise to in-game calculations.
Also the stage layout colors changed:

- Green = Stage and platforms collisions
- Blue = Camera bounds
- Red = Blast zone
- Purple = Wall jump disabled walls
- Red = Walls/Ceilings with length less than 7 units

The last two are for visualization of semi-techable walls.

Stage data stored in the calculator has been updated with legal omega stages + legal 3ds stages, as well as a new format which has most data that was dumped from the lvd files

### KO calculator

Because of this heavy update for distance calculation the KO calculator was affected, the increased precision of collision detection and distance calculation made percentage calculation 1.5 sec slower.
This made KO percent calculation take around 2 seconds and for best DI ~6 min **while using previous settings**.

At the cost of reduced decimal precision the speed has been improved to less ~0.3 sec for KO percent calculation and ~2 min for best DI percentage calculation to improve calculation time.

### Bug reports

I tested this through the week to find any bugs I found and I'm sure it has less than the previous version, however if it shows weird stuff please send me a DM or tweet me with your error, please try to send the link found on share to make it easier to replicate the error and try to fix it. 