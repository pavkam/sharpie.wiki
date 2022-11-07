**Sharpie** abstracts away dealing with user and system events through the use of the [Event](https://github.com/pavkam/sharpie/blob/main/Sharpie/Event.cs) class. `Event` is the base class used by a number of derivatives:
* [TerminalResizeEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/TerminalResizeEvent.cs), emitted when the terminal has been resized. Applications are expected to recalculate their windows and redraw the affected areas when this event is encountered,
* [KeyEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/KeyEvent.cs), emitted when a key has been pressed. Use this event to interact with the user's keyboard input,
* [MouseMoveEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/MouseMoveEvent.cs) is triggered when the mouse is moved over the terminal screen (only if the mouse has been enabled),
* [MouseActionEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/MouseActionEvent.cs) is triggered when the user presses any button on the mouse or uses the mouse wheel (only if the mouse has been enabled).

To read these events, an application has to create an "event loop" using the `Window.ProcessEvents`:
```csharp
foreach (var @event in terminal.Screen.ProcessEvents(CancellationToken.None))
{
    terminal.Screen.WriteText($"{@event}\n");
    if (@event is KeyEvent { Char.Value: 'C', Modifiers: ModifierKey.Ctrl })
    {
        break;
    }
}
```

In the example above the events are listened to on the main window called `Screen`. If the application has other windows created, it can choose to process events on those windows instead.

Note the `CancellationToken.None` -- application developers can supply a cancellation token to this method to allow interrupting the loop in a safe manner. `break`-in from it is also an option, as shown in the example.