# How To Add A GameModeManager To Your Game

< **[Back to Programming](../wiki/Program_Home)** >

A game mode is linked to a specific UI layout and keybindings. For example, in
`InventoryMode`, we would like to print a list of items on the screen and
pressing Down arrow key will highlight the next item in the list. While in
`NormalMode`, the dungeon map, rather than the inventory list, is visible, and
pressing Down arrow key will move PC around. So a `GameModeManager` can help us
to switch between different UI and inputting components at ease.

The scripts are available here:

* [GameModeManager.cs](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/GameModeManager.cs)
* [Canvas_Message.cs](https://github.com/Bozar/AxeMan/blob/master/Assets/Scripts/Canvas_Message.cs)

First, we need to define game modes, which is an `enum` type data tags. For
example, `GameModeTag.NormalMode`, `GameModeTag.ExamineMode` and
`GameModeTag.StartMode`. Then we shall define an interface, `IGameModeManager`:

    public interface IGameModeManager
    {
        GameModeTag CurrentGameMode { get; }
        void SwitchGameMode(SwitchGameModeEventArgs e);
    }

We can set the initial value for `CurrentGameMode` inside `GameModeManager`. And
use `SwitchGameMode()` to change the current mode and notify other game
components. `SwitchGameModeEventArgs` is defined like this:

    public class SwitchGameModeEventArgs : EventArgs
    {
        public GameModeTag LeaveMode { get; }
        public GameModeTag EnterMode { get; }
        public CommandTag CommandTag { get; }
    }

`LeaveMode` is the current game mode and `EnterMode` is the new mode.
`SwitchGameModeEventArgs` definitely requires these two properties. `CommandTag`
is optional. Sometimes we also need to know player's input when switching game
modes.

We shall implement `IGameModeManager.SwitchGameMode()` like this.

    public void SwitchGameMode(SwitchGameModeEventArgs e)
    {
        OnSwitchingGameMode(e);
        OnSwitchedGameMode(e);
        CurrentGameMode = e.EnterMode;
    }

First publish two events, `SwitchingGameMode` and `SwitchedGameMode`. Then update
`CurrentGameMode` accordingly. A UI or input component may either suscribe the
events or react to `CurrentGameMode` directly. We will talk about input system
in another article: [Redesign Input System In
Unity](../wiki/Program_InputWithGameMode). Let's take a look at a UI component
as a reference. `Canvas_Message` subscribes `SwitchingGameMode` and it should
only show its content, lines of recent combat logs, when in `NormalMode`.

    private void Canvas_Message_SwitchingGameMode(object sender,
        SwitchGameModeEventArgs e)
    {
        if (e.LeaveMode == GameModeTag.NormalMode)
        {
            SwitchVisibility(false);
        }
        else if (e.EnterMode == GameModeTag.NormalMode)
        {
            SwitchVisibility(true);
        }
    }

< **[Back to Programming](../wiki/Program_Home)** >

