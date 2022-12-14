# Events
**Sharpie** abstracts away dealing with user and system events through the use of the [Event](https://github.com/pavkam/sharpie/blob/main/Sharpie/Event.cs) class. `Event` is the base class used by a number of derivatives:
* [StartEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/StartEvent.cs), emitted right after the event processing starts. Useful indicator that application can start initializing other async structures,
* [StopEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/StartEvent.cs), emitted right after the event processing stops,
* [TerminalAboutToResizeEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/TerminalAboutToResizeEvent.cs), emitted when the terminal is about to be resized. Applications should not rely on this event much as it might not be emitted as expected,
* [TerminalResizeEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/TerminalResizeEvent.cs), emitted when the terminal has been resized. Applications are expected to recalculate their windows and redraw the affected areas when this event is encountered,
* [KeyEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/KeyEvent.cs), emitted when a key has been pressed. Use this event to interact with the user's keyboard input,
* [MouseMoveEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/MouseMoveEvent.cs) is triggered when the mouse is moved over the terminal screen (only if the mouse has been enabled),
* [MouseActionEvent](https://github.com/pavkam/sharpie/blob/main/Sharpie/MouseActionEvent.cs) is triggered when the user presses any button on the mouse or uses the mouse wheel (only if the mouse has been enabled).

# Event Loop
To read these events, an application can create an "event loop" using the `EventPump.ProcessEvents`:
```csharp
foreach (var @event in terminal.Events.Listen(CancellationToken.None))
{
    terminal.Screen.WriteText($"{@event}\n");
    if (@event is KeyEvent { Char.Value: 'C', Modifiers: ModifierKey.Ctrl })
    {
        break;
    }
}
```

In the example above the events are listened to on the main window called `Screen`. If the application has other windows created, it can choose to process events on those windows instead. Developers will need to provide a `CancellationToken` in order to be able to interrupt the execution of the `Listen` loop.

> Note, that this method of processing events is referred to as **raw** or **unsynchronized**. In this mode, **Sharpie** does not try to ensure that all operations are synchronized against a thread/context. See [Thread Safety](Thread-Safety) for more details on this topic.