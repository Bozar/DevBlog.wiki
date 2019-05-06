# Use Sponge Algorithm to Generate a Dungeon

< **[Back to Programming](../wiki/Program_Home)** >

Dungeons in [Fungus Cave](https://github.com/Bozar/FungusCave) are filled with sponge-like wall blocks, see image blow.

![IMG: Sponge](../wiki/Image/Program_DungeonSponge/Sponge.png)

The dungeon is generated in three steps:

*   Build wall blocks.
*   Convert some floor blocks to pool.
*   Convert some wall blocks to fungus.

A wall block can be generated like this:

*   Pick up a rectangular area in which there are no wall tiles.
*   Shrink the area by 1 gird in all four directions, so that you can always walk around this wall block.
*   Fill the area with walls.
*   Dig a tunnel from bottom to top or from left to right.
*   Dig another tunnel if the wall block is big enough.
*   Each corner has roughly 66% percent to be chopped off.

The pool generation is relatively simple. Choose a floor tile, and then let the water flow recursively until it fills a rhombus area.

Lastly, we replace some wall blocks with fungus.

You can find the generation scripts here:

*   [Wall](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/BlueprintSponge.cs)
*   [Pool](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/BlueprintPool.cs)
*   [Fungus](https://github.com/Bozar/FungusCave/blob/master/Assets/Scripts/BlueprintFungus.cs)

< **[Back to Programming](../wiki/Program_Home)** >

