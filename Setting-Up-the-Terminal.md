# Prerequisites
In order to use **Sharpie** one needs the following prerequisites:
* NCurses installed. Most Unix-like systems have this library installed by default,
* .NET 6.0+,
* The [Nuget](https://www.nuget.org/packages/Sharpie-Curses) package installed,
* A console app project.

# Initialization
Before the `Terminal` is usable, one needs to check whether the Curses library is available on the current system. This can be achieved by using [NativeCursesProvider](https://github.com/pavkam/sharpie/blob/main/Sharpie/NativeCursesProvider.cs) class as follows:
```csharp
if (NativeCursesProvider.IsAvailable) 
{
    Console.WriteLine("Sorry, Curses library not found.");
    return 1;
}
```

If the library is available, use `NativeCursesProvider.Instance` to get an instance of [ICursesProvider](https://github.com/pavkam/sharpie/blob/main/Sharpie/ICursesProvider.cs). The object implementing this interface is the way the rest of the library interfaces with Curses.

The next step is selecting the terminal options by using the [TerminalOptions](https://github.com/pavkam/sharpie/blob/main/Sharpie/TerminalOptions.cs) class.

And finally, one needs to create an instance of the [Terminal](https://github.com/pavkam/sharpie/blob/main/Sharpie/Terminal.cs) class, passing the `ICursesProvider` and `TerminalOptions` as arguments.

Example:
```csharp
var curses = NativeCursesProvider.Instance;
var options = new TerminalOptions(UseMouse: false);
using var terminal = new Terminal(curses, options);

// .. the rest of your application here.
```

_Note: One needs to make sure to `Dispose` of the terminal instances. Otherwise, the terminal state would not be restored upon application exit._

# Next Steps
Once an instance of `Terminal` is created, one can use all its functionality to interface with Curses. The principal members to look for are:
* `Screen`, which contains a reference to the main Screen window which is automatically set up by Curses,
* `Colors`, which offers functionality to manage colors,
* `SoftLabelKeys`, which allows the creation of bottom status-bar-like artifacts,
* `Events`, to start processing events.

For more information about curses visit [this](https://invisible-island.net/ncurses/) website.
