# Fleeing Algorithm in Dijkstra Map

< **[Back to Programming](../wiki/Program_Home)** >

I used to find the [fleeing AI](http://www.roguebasin.com/index.php?title=Dijkstra_Maps_Visualized) in Dijkstra map quite confusing. After reading [this discussion](https://www.reddit.com/r/roguelikedev/comments/698rcv/stuck_trying_to_make_enemies_flee_with_dijkstra/) on /r/roguelikedev and drawing some diagrams, I finally figured it out.

Following explanation is based on this diagram.

![IMG: Fleeing](../wiki/Image/Program_DijkstraFlee/Fleeing.png)

Suppose PC (@) is standing in a rectangular room (D1) with two corridors leading to the east and south. A goblin (g) is trying to escape from PC.

Step I is simple. We choose PC's position as the starting point and marks its distance as 0. Then we calculate every other grid's distance. We use 10 instead of 1 so that we can avoid float numbers in Step II.

Step II-A (we will talk about II-B later) is also straight forward. Times every grid's distance with `-1.2`.

Step III is a little bit tricky. We choose the farthest grid in Step II (the orange one) as the new starting point and remark the whole dungeon.

In Step IV-A, we add up the results from II-A and III.

Now let's compare distance map I and IV-A. In map I, the goblin (green grid) can move in four directions: north, north-east, south, south-east. But in IV-A, it only has two options: north-east or south-east. If its first step is south-east (blue grid), its second step must be moving south -- that is, into the corridor.

You might be wondering, why times `-1.2` in Step II? It seems like a magic number with no sense. If we use `-1` instead, the results are II-B and IV-B. In the blue grid, the goblin has two choices: it can either disappear in the south corridor, or move to the east corridor. But what we want is enemies should choose the nearest way to escape, even if it means moves slightly closer to PC.

One last thing: Does dungeon shape matter? You can try it yourself in a square dungeon room (D2), and you will find that in this case, distance map IV-A and IV-B is the same.

< **[Back to Programming](../wiki/Program_Home)** >

