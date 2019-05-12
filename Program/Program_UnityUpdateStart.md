# How to Handle Unity's Update() And Start() Properly

< **[Back to Programming](../wiki/Program_Home)** >

This is a reminder of two problems I have encountered when using Unity's `Update()` and `Start()`.

## Update()

Once I put 20 NPCs into the dungeon, the game was slightly laggy. When the amount raised to 50, it became almost unplayable. I spent a week tinkering with every part which I thought might be the cause. Here is the situation:

*   `SchedulingSystem` is a class. NPCs are stored in its private field: `List<Gameobject> schedule`. It also has a public method: `NextActor()`.
*   Every NPC has an `NPCAction` component, in which there is an `Update()` method.
*   `SchedulingSystem.NextActor()` does three things:
    +   Disable current actor's `NPCAction` component.
    +   Move the 'pointer' to the next actor in the `SchedulingSystem.schedule`.
    +   Enable next actor's `NPCAction` component.

For every game turn, 50 `Update()` methods are called. I don't know the technical details, but it seems that an `Update()` takes much time to execute. The solution is simple: call `Update()` only when necessary.

    public void NextActor()
    {
        // Step 1
        currentActor.NPCAction.enable = false;

        // Step 2
        currentActor = GetNextActorInSchedule();

        // Step 3: Do not update NPCs who are far away from PC.
        if (GetDistance(currentActor, PC) > 10)
            NextActor();
        else
           currentActor.NPCAction.enable = true;
    }

## Start()

In order to load game data, actor's components have to implement an interface `ISaveLoadActorData`, so that I can set data like this:

    ISaveLoadActorData[] lad = actor.GetComponents<ISaveLoadActorData>();
    foreach (ISaveLoadActorData l in lad)
        l.Load();

Shortly after, I noticed that an actor's data, after being successfully loaded, is reset to its initial value. We know that when instantiating an object, Unity calls four methods in turn: `Awake()`, `Start()`, `Update()`, and `LateUpdate()`. It turns out that `Start()` is not called right after `Awake()`. So in my case, methods are called in this order:

    actor.Awake();
    actor.Load();
    actor.Start();

In order to fix the problem, first I added a property to `ISaveLoadActorData`:

    public interface ISaveLoadActorData
    {
        bool LoadedActorData { get; }
        void Load(ActorData data);
        void Save(ActorData data);
    }

And tweak `Load()` and `Start()`:

    // Suppose this is the HP component.
    public int HP { get; private set; }
    public bool LoadedActorData { get; private set; }
 
    Load(ActorData data)
    {
        HP = data.HP;
        LoadedActorData = true;
    }
 
    Start()
    {
        if (!LoadedActorData)
            HP = 10;
    }

< **[Back to Programming](../wiki/Program_Home)** >

