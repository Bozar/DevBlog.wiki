# A Code Sample For Auto Exploration

< **[Back to Programming](../wiki/Program_Home)** >

The theory about auto exploration is well explained in [Roguebasin](http://www.roguebasin.com/index.php?title=Dijkstra_Maps_Visualized), but it is kinda tricky to implement. My auto exploration is composed of three parts:

*   [AutoExplore](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/AutoExplore.cs) has one and only one public method which outputs the result of pathfinding.
*   `AutoExplore` is supported by [PCAutoExplore](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/PCAutoExplore.cs) and [NPCAutoExplore](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/NPCAutoExplore.cs). Both of them implements `IAutoExplore`.

Let's take a look into `AutoExplore`'s method `public int[] GetDestination()`. It returns an array `[x, y]` or `null` by going through 4 steps:

    // Step 1: Initialize the 2D distance array.
    int[,] distance = ResetBoard(out Stack<int[]> start);
 
    // Step 2: Return null if there is nowhere to explore.
    if (start.Count < 1)
        return null;
 
    // Step 3: Set the distance.
    SetDistance(distance, start);
 
    // Step 4: Output the result.
    int[] target = GetTarget();
    return target;

Inside `ResetBoard()`, first we create a 2D array as large as the dungeon:

    int[,] dungeon = new int[dungeonWidth, dungeonHeight];

Then we define three special distances:

    int startPoint = 0;
    int impassable = 999999;
    int unexplored = 111111;

The next step is to iterate every element `[i, j]` in the `dungeon` and set the initial value. We also need to push all start points into `Stack<int[]> start`. The final step is to return the initialized array:

    if (IAutoExplore.IsStartPoint(i, j))
        dungeon[i, j] = startPoint;
        start.Push(new int[] {i, j});
    else if (IsImpassable(i, j))
        dungeon[i, j] = impassable;
    else
        dungeon[i, j] = unexplored;
 
    return dungeon;

The order matters. A valid start point could be impassable. If an NPC wants to approach PC, he would mark PC's current positon as the start point, which is occupied and therefore impassable.

Step 2 is simple. Now let's talk about Step 3. `SetDistance(int[,] dungeon, Stack<int[]> start)` works recursively:

    // Stop condition.
    if (start.Count < 1)
        return;
 
    int[] check = start.Pop();
    if (dungeon[check[0], check[1]]) == unexplored
        dungeon[check[0], check[1]] = GetDistance(check);
 
    int[][] neighbor = GetNeighbor(check);
    foreach (var n in neighbor)
        if (dungeon[n[0], n[1]] == unexplored)
            start.Push(n);
 
    SetDistance(dungeon, start);

Since impassable grids and start points are already marked in `dungeon`, we only need to check and set value for `unexplored` grids. `int GetDistance(int[] center)` does three things:

*   Check the eight grids surrounding center by calling `GetNeighbor(int[] center)`.
*   Find the minimal distance.
*   Increase it by `gridSize`, which is a static integer.

The last step in auto exploration, as you can see in Step 4, is to find the grid with minimal distance surrounding the actor. If there are more than one such grids, pick one randomly.

The interface `IAutoExplore` is not indispensable, but it adds flexibility. The same code can be used for PC's auto exploration and NPCs' pathfinding by implementing `IAutoExplore.IsStartPoint()` in different ways.

In order to let an NPC flee away from PC, you have to tweak `SetDistance()`. I have talked about [the fleeing algorithm](../wiki/Program_DijkstraFlee) before.

PC should stop auto exploration when he can see an enemy or he has explored everywhere. Sometimes an actor dances around two grids repeatedly. We need to at least preventing PC from doing so. We can add these features into `PCAutoExplore`.

< **[Back to Programming](../wiki/Program_Home)** >

