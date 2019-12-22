# Redesign Input System In Unity

< **[Back to Programming](../wiki/Program_Home)** >

I have written an article about input system before: [How To Handle Player Input
In Unity](../wiki/Program_HandlePlayerInputInUnity). Here is a revised input
system which works together with [game mode system](../wiki/Program_GameMode).
The scripts are available here:

* [InputManager](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/InputManager.cs)
* [MovementInput](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/MovementInput.cs)
* [PCInputManager](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/PCInputManager.cs)

An input system listens player's input, converts the input to a user defined
command, and then notify other game components about the command. The command in
our case is an `enum` type data tag, which might be `CommandTag.Confirm`,
`CommandTag.Left` or `CommandTag.SkillQ`. Let's have a look at the output part
first.

In order to broadcast the command, we need to publish an event,
`PlayerInputting`. The event argument, `PlayerInputEventArgs`, is defined as
follows:

    public class PlayerInputEventArgs : EventArgs
    {
        public CommandTag Command { get; }
        public GameModeTag GameMode { get; }
    }

We could implement `InputManager.Update()` to publish `PlayerInputting` event
repeatedly:

    private void Update()
    {
        CommandTag command = ConvertInput();
        var ea = new PlayerInputEventArgs(
            GameModeManager.CurrentGameMode, command);

        if (command != CommandTag.INVALID)
        {
            OnPlayerInputting(ea);
        }
    }

Refer to [How To Add A GameModeManager To Your Game](../wiki/Program_GameMode)
to learn more about game mode system.

Now there are three remaining questions. Firstly, how to implement
`InputManager.ConvertInput()`? Secondly, two keys might be converted to the same
command. For example, both `Left arrow key` and `h` refer to `CommandTag.Left`.
How shall we handle this situation? Lastly, suppose both `NormalMode` and
`InventoryMode` should respond to `CommandTag.Left`. But only `InventoryMode`
can react to `Enter`. How to solve this problem?

Our input conversion system is composed of two parts: input converter and
mode-based input manager.

Converters are named as `XInput` and implement `IConvertInput`:

    public interface IConvertInput
    {
        CommandTag ConvertInput();
    }

A converter translates some of player's inputs into a group of related commands.
Let's take `MovementInput` as an example:

    public class MovementInput : IConvertInput
    {
        public CommandTag ConvertInput()
        {
            bool left = Input.GetKeyDown(KeyCode.H)
                || Input.GetKeyDown(KeyCode.LeftArrow);
            bool right = Input.GetKeyDown(KeyCode.L)
               || Input.GetKeyDown(KeyCode.RightArrow);

            if (left)
            {
                return CommandTag.Left;
            }
            else if (right)
            {
                return CommandTag.Right;
            }
            return CommandTag.INVALID;
        }
    }

In the code above, we bind both `Left arrow key` and `h` to `CommandTag.Left`.
`CommandTag.INVALID` is the default output of an input converter.

Mode-based input managers are named as `XInputManager`. They implement
`IInputManager` and group converters in a specific order.

    public interface IInputManager
    {
        IConvertInput[] GetInputComponent();
    }

    public class PCInputManager : IInputManager
    {
        private IConvertInput[] inputComponents;

        public IConvertInput[] GetInputComponent()
        {
            return inputComponents;
        }

        private void Start()
        {
            inputComponents = new IConvertInput[]
            {
                GetComponent<MovementInput>(),
                GetComponent<LogInput>(),
                GetComponent<SkillInput>(),
                GetComponent<ExamineInput>(),
                GetComponent<WizardInput>(),
            };
        }
    }

Now it is time to implement `InputManager.ConvertInput()`.

    public CommandTag ConvertInput(IConvertInput[] input)
    {
        CommandTag command;
        foreach (IConvertInput i in input)
        {
            command = i.ConvertInput();
            if (command != CommandTag.INVALID)
            {
                return command;
            }
        }
        return CommandTag.INVALID;
    }

Suppose `PCInputManager` is available throughout the whole game, we could
rewrite `InputManager.Update()` as follows.

    private void Update()
    {
        CommandTag command = ConvertInput(PCInputManager.GetInputComponent());
        var ea = new PlayerInputEventArgs(
            GameModeManager.CurrentGameMode, command);

        if (command != CommandTag.INVALID)
        {
            OnPlayerInputting(ea);
        }
    }

However, the real case is that `PCInputManager` is available in `NormalMode` and
in `AimMode`, we would like to enable `AimMarkerInputManager`. So `InputManager`
contains `private Dictionary<GameModeTag, IInputManager> modeInputDict` which
links game modes to input managers. Here is the final version of
`InputManager.Update()`.

    private void Update()
    {
        if (!modeInputDict.TryGetValue(
            GameModeManager.CurrentGameMode, out IInputManager manager))
        {
            return;
        }

        CommandTag command = ConvertInput(manager.GetInputComponent());
        var ea = new PlayerInputEventArgs(
            GameModeManager.CurrentGameMode, command);

        if (command != CommandTag.INVALID)
        {
            OnPlayerInputting(ea);
        }
    }

You may have already figured out that our third problem has been solved. Let's
explain the solution in more detail. By adding `MovementInput` to
`NormalModeInputManager` and `InventoryModeInputManager`, both of them responds
to moving commands. If we do not add `ConfirmInput` to `NormalModeInputManager`,
we can guarantee that pressing `Enter` will have no effect in `NormalMode`.

< **[Back to Programming](../wiki/Program_Home)** >

