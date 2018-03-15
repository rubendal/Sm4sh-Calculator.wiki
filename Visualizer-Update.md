Previous calculator versions used Plotly (a plot library for Javascript) to visualizer launch and stage layout, however it had some issues as:

* Could slow down calculator's load time
* Changing launch data required adding stage data again, which slowed the calculator down (making quick changes to the calculator slowed it down drastically)
* Weird controls (area selection to zoom in, double click to reset)
* Tooltips length was limited, also numbers displayed were wrong most of the time

So I made an update with an implementation without using external libraries (using HTML Canvas and Javascript) to improve the visualizer

### Features

* Creates stage and launch visualizations faster than previous version, changing data doesn't slow down the calculator
* Better controls
    * Hold left click and move the mouse to drag the visualizer content
    * Scroll to zoom in/out
    * Double click to reset visualizer viewport
* More data on tooltips
    * Displays stage vertex coordinates
    * Display launch markers frame and coordinates
    * Doesn't show duplicated tooltips for launch coordinates
    * Best DI vector field displays tooltip with best DI angle and position coordinate
    * Displays up to 5 tooltips on points closest to the mouse pointer position
* Can save visualizer display as an image with right click

Bug fixes for the KO Calculator included on this update:
* Previous version had a bug which used a lower % distance calculation (around 0.02%), which made visualizer not use the KO marker and inaccurate distance calculation
* Calculate DI based on KO % has been fixed and is now working
* Vector field DI angle interpolation has been fixed for interpolated positions calculations