# How To Search Game Objects In Unity

< **[Back to Programming](../wiki/Program_Home)** >

## Abstract

This article introduces two ways to search game objects in Unity based on custom criteria:

*   Iterate elements in a collection and find the one we want.
*   Publish a searching event and the matched subscriber will push itself into a collection.

You might be interested in these scripts:

*   [SearchObject](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/SearchObject.cs)
*   [SubscribeSearch](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/SubscribeSearch.cs)
*   [SearchUI](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/SearchUI.cs)
*   [SubscribeSearchUI](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/SubscribeSearchUI.cs)

The diagram below shows the main components of the search system.

![IMG: Search system](../wiki/Image/Program_SearchObjectInUnity/SearchSystem.png)

## Introduction

Unity provides several ways to find game objects by type, tag and name. However, sometimes we need more specific criteria. Suppose we'd like to descibe an object by two data tags. The main tag separates a static `MainTag.Building` from a dynamic `MainTag.Actor`. The sub tag tells us who the actor actually is. Can we use Unity's default methods to search a game object with `MainTag.Actor` and `SubTag.Dummy`? Maybe the tag and object name can be used as `MainTag` and `SubTag`, but this is rather awkward. On another occasion, suppose we are building a 2D Roguelike game, [Axe Man](https://github.com/Bozar/AxeMan) for instance, and every object's position can be described as a pair of integer coordinates like a chess on the chess board. How to get all the objects whose coordinate is `[2, 3]`?

We have to design a method `Search()` to meet our needs. But before that, I'd like to separate game objects into two categories. Dungeon objects, as you can see in the diagram below, refer to everything in the lower left corner. UI objects are text that fill the rest of the screen.

![IMG: Axe Man screenshot](../wiki/Image/Program_SearchObjectInUnity/AxeMan.png)

## Search Dungeon Object

How to search dungeon objects? First let's summon a powerful spell called wishful thinking. Suppose we already have a black box, `Search()`. What does it do? Obviously it should output a collection of game objects. How about inputs? As we have disscussed in the Introduction, we'd like to search objects based on a pair of integers or custom data tags. So the interface should look like this:

    public interface ISearchObject
    {
        GameObject[] Search(int x, int y);
        GameObject[] Search(CustomTag cTag);
    }

Now we have two hunting dogs. How do we teach these good boys to hunt rabbits? If the rabbits are restricted in a wood, we can search the wood inch by inch. In programming language, that means iterate elements in a collection and find out those we want. This leads to two questions:

*   How to create such a collection?
*   How to tell whether an object matches our requirement?

Since we want to find an object based on two integers, how about using a 2D array as the collection? After creating a new object, we add it to `GameObject[,] dungeonBoard`. Then we can either iterate every element in the array or get an element by calling `dungeonBoard[x, y]`.

There are two things worth mentioning. First, how to handle the situation in which more than one objects occupy the same position? Perhaps we can use a dictionary `Dictionary<CustomTag, GameObject>` as `dungeonBoard`'s elements. Or we can create several 2D arrays: `actorBoard`, `itemBoard` and `buildingBoard`. Second, when you move an object or remove it from the game, you must change the `dungeonBoard` accordingly. As you can imagine, this is an error prone task.

Finding the desired object is relatively easy. We need to convert a game objet's `Vector3` position to a pair of coordinates and compare it with our inputs. Here is an example about conversion: [ConvertCoordinate](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/ConvertCoordinate.cs). We also need to attach a component to dungeon object which contains the `CustomTag`. You can implement this feature in any way you like.

Iterating elements in a collection works, however it demands us to add and remove objects carefully, and we have to find a way to deal with stacking objects. Is there another way to implement `ISearchObject`? Yes, we can do this by publishing two events: `SearchingPosition` and `SearchingCustomTag`. The event args are defined like this:

    public class SearchingPositionEventArgs : EventArgs
    {
        public SearchingPositionEventArgs(int[] position, Stack<GameObject> data)
        {
            Position = position;
            Data = data;
        }
        public int[] Position { get; }
        public Stack<GameObject> Data { get; }
    }


    public class SearchingCustomTagEventArgs : EventArgs
    {
        public SearchingCustomTagEventArgs(CustomTag cTag, Stack<GameObject> data)
        {
            CTag = cTag;
            Data = data;
        }
        public CustomTag CTag { get; }
        public Stack<GameObject> Data { get; }
    }

When a new object is created, it has to subscribe these two events. When we publish the searching event, if an object has the same `Position` or `CTag` as the event arg, the object pushes itself into `Stack<GameObject> Data`. The last step is return `Data` as an array.

## Search UI Object

Since every UI object belongs to a canvas, we can use two tags to describe such an object: `CanvasTag` and `UITag`. We need to attach a component to the UI prefab. When a UI object is created, the attached component subscribes the event `SearchingUI`. `SearchingUIEventArgs` is defined like this:

    public class SearchingUIEventArgs : EventArgs
    {
        public SearchingUIEventArgs(string canvasTag, string uiTag)
        {
            CanvasTag = canvasTag;
            UITag = uiTag;
        }
        public string CanvasTag { get; }
        public string UITag { get; }
        public GameObject Data { get; set; }
    }

Both `CanvasTag` and `UITag` are of enum types. When publishing a searching event, we need to convert them to strings, and they should match the name of a canvas and a UI object respectively.

`ISearchUI` is defined like this:

    public interface ISearchUI
    {
        GameObject Search(CanvasTag cTag, UITag uTag);
    }

## Conclusion

When a new object is created, we either put it into a collection, or let it subscribe events. When we want to find an object, we iterate the collection or publish a searching event. The event pattern might be a better approach because it does not require us to manage a central data hub. Finally, in order to identify an object, we need to mark it with some data tags.

< **[Back to Programming](../wiki/Program_Home)** >

