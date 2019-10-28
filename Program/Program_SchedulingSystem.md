# A Turn-Based Scheduling System

< **[Back to Programming](../wiki/Program_Home)** >

Scheduling system is one of the key components of a turn-based game. We need a data container which stores game objects in a given order and allows us to do four things:

*   Add a game object to the container.
*   Remove a game object from the container.
*   Get the current pointed game object.
*   Move the pointer to the following game object.

And there are two actions that are closely related to the data container:

*   Let other game components move the pointer when necessary.
*   Notify other parts of the game system when the pointer is moved.

First let's take a look at the data container. [Schedule](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/Schedule.cs) implements `ISchedule` and stores game objects in a private `List<GameObject>`.

    public interface ISchedule
    {
        void Add(GameObject actor);
        void Remove(GameObject actor);
        GameObject Current { get; }
        GameObject GotoNext();
    }

Be careful when implementing `GotoNext()` and `Remove()` because we might get a null object.

    public class Schedule : ISchedule
    {
        private int pointer = 0;
        private List<GameObject> schedule = new List<GameObject>();
 
        public GameObject GotoNext()
        {
            pointer++;
            // Reset pointer when it goes out of boundary.
            if ((pointer > schedule.Count - 1) || (pointer < 0))
            {
                pointer = 0;
            }
            return schedule[pointer];
        }
 
        public void Remove(GameObject actor)
        {
            GameObject pointedActor = schedule[pointer];
            if (actor == pointedActor)
            {
                pointedActor = GotoNext();
            }
            schedule.Remove(actor);
            // Update the pointer after removing an element.
            pointer = schedule.IndexOf(pointedActor);
        }
    }

We create another class, [TurnManager](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/TurnManager.cs) to manipulate the data container.

    public interface ITurnManager
    {
        void StartTurn();
        void EndTurn();
        GameObject NextActor();
    }

Inside `TurnManager`, which implements `ITurnManager`, `StartTurn()` and `EndTurn()` publish one or more events to notify other game components. `NextActor()` wraps multiple public methods:

    public GameObject NextActor()
    {
        EndTurn();
        Schedule.GotoNext();
        StartTurn();
 
        return Schedule.Current;
    }

`TurnManager` also subscribes an event, `CheckingSchedule`, so that it will call `NextActor()` implicitly.

    private void TurnManager_CheckingSchedule(object sender,
        CheckScheduleEventArgs e)
    {
        // Suppose `StartNextTurn()` is defined elsewhere.
        if (StartNextTurn(e))
        {
            NextActor();
        }
    }

We call `TurnManager.StartTurn()` once to start the game. After that, actors should take action in turn if `TurnManager_CheckingSchedule()` is set properly.

< **[Back to Programming](../wiki/Program_Home)** >

