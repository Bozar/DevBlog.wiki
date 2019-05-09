# A Simple Rhombus FOV Algorithm

< **[Back to Programming](../wiki/Program_Home)** >

Actors in [Fungus Cave](https://github.com/Bozar/FungusCave) have a rhombus field of view. This algorithm has following features:

*   It is not so complicated as [recursive shadow casting](http://www.roguebasin.com/index.php?title=Shadow_casting).
*   Walls do not block line of sight, but they make grids which are farther away from the observer darker.
*   You can easily add more obstacles in addition to walls and light sources.

FOV is calculated by three classes:

*   [FieldOfView](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/FieldOfView.cs) creates a 2D array. Each grid in the array can be of one of three status: `Unknown`, `Visited` and `InSight`. When drawing FOV, the first step is turning all `InSight` grids to `Visited`.
*   [RenderSprite](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/RenderSprite.cs) is the last step in drawing FOV. Every sprite checks its position in the observer's FOV status array and changes color accordingly: white for `InSight`, grey for `Visited`, and black for `Unknown`.
*   [FOVRhombus](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/FOVRhombus.cs) reads observer's position as input and changes the FOV status array.

`FOVRhombus` creates another 2D array called `distanceBoard`, see below.

    3 3 3 3  |  3 4 4 4
    2 2 2 3  |  2 2 # 4
    1 1 2 3  |  1 1 2 4
    @ 1 2 3  |  @ 1 2 3

The algorithm changes FOV status in three steps:

*   Starting from observer's position, traverse the whole `distanceBoard` array and calculate the distance between the observer and each grid. If the grid is a wall, push its position into `wallStack`.
*   For each wall in the `wallStack`, check surrounding grids in a rhombus shape. If distance(grid, observer) is greater than distance(wall, observer), increases the grid's distance by 1 (or any positive number you like.)
*   For each grid in the `distanceBoard`, if the value is less than or equals to observer's max sight range, change the corresponding grid in FOV status array to `InSight`.

Multiple walls cannot make the same grid even darker. If there are multiple obstacles that cast shadow, only the darkest shadow takes effect. If there are light sources, just reduce the distance.

< **[Back to Programming](../wiki/Program_Home)** >

