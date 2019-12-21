# Redesign Input System In Unity

< **[Back to Programming](../wiki/Program_Home)** >

Work in progress.

## Introduction

This article explains my approach to listen keyboard input in Unity. You might be interested in these code:

*   [InputManager](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/InputManager.cs)
*   [MovementInput](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/MovementInput.cs)
*   [PCInputManager](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/PCInputManager.cs)
*   [PCInputSwitcher](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/PCInputSwitcher.cs)

Here is the framework of the input system:

![IMAGE: Input system framework](../wiki/Image/Program_HandlePlayerInputInUnity/InputSystem.png)

## It Just Works

For a really simple game, the input system might look like this:

    private void Update()
    {
        PlayerInput();
    }
 
    private void PlayerInput()
    {
        if (Input.GetKeyDown(KeyCode.A))
        {
            Attack();
        }
        else if (Input.GetKeyDown(KeyCode.LeftArrow))
        {
            MoveLeft();
        }
    }

There are two potential problems. First, the conditional statement grows as the game requires more and more inputs, to an extent that it takes three and a half day to reach the closing bracket. Second, when game rule becomes complicated, more things happen before and after a single `Attack()`. Obviously it is a bad idea to put keyboard input and game logic into one place.

    if (Input.GetKeyDown(KeyCode.A))
    {
        if (TargetIsInSight())
        {
            Attack();
            EndTurn();
        }
        else
        {
            PrintErrorMessage();
        }
    }

## Decouple Input & Executing Command

In our previous example, two things happen in a row:

    Listen input --> Execute command

Why not add more parts and cut the chain into three segments?

    [Listen input --> Convert to command] --> [Broadcast command] --> [Execute command]

The first segment requires at least one converter:

    public interface IConvertInput
    {
        CommandTag ConvertInput();
    }
 
    public class MovementInput : IConvertInput
    {
        public CommandTag ConvertInput()
        {
            if (Input.GetKeyDown(KeyCode.LeftArrow))
            {
                return CommandTag.Left;
            }
            return CommandTag.INVALID;
        }
    }

`PCInputManager` boradcasts the command to subscribers.

    public class PCInputManager
    {
        private CommandTag command;
 
        private void Update()
        {
            command = MovementInput.ConvertInput();
            if (command != CommandTag.INVALID)
            {
                // Publish an event that contains the valid command.
            }
        }
    }

The third part, executing command, is irrelevant to our topic. As you can see, our second problem, separating game logic from keyboard input, is solved.

## Multiple Input Converters

Instead of putting all keyboard inputs into `MovementInput`, we create multiple converters. Each of them implements `IConvertInput` and focuses on a specific group of inputs. For example, `MovementInput`, `SkillInput` and `InventoryInput`. We also need to tweak the code inside `PCInputManager`.

    public class PCInputManager
    {
        private IConvertInput[] inputs = new IConvertInput[] { MovementInput, SkillInput };
        private CommandTag command;
 
        private void Update()
        {
            foreach (IConvertInput i in inputs)
            {
                command = MovementInput.ConvertInput();
                if (command != CommandTag.INVALID)
                {
                    // Publish an event that contains the valid command.
                    break;
                }
            }
        }
    }

## Input Switcher

There is one remaining problem. The same key bechaves differently in various game modes. The `LeftArrow` key, for example, moves PC one step left in normal game mode. When player opens inventory, the same key should move the cursor, instead of PC, left. To solve this problem, we create one game object for each game mode: `PC` for normal mode, `AimMarker` for aim mode, etc. Every game object has an input manager, but they share the same set of input converters. However, since every input manager has an `Update()` method, how to disable `PCInputManager.Update()` in aim mode? We use another class, `XInputSwitcher`, that subscribes certain events and switch on or off managers.

    private void PCInputSwitcher_EnteringAimMode(object sender, EventArgs e)
    {
        PCInputManager.enabled = false;
    }

< **[Back to Programming](../wiki/Program_Home)** >

