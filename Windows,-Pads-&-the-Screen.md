# Window
The [Window](https://github.com/pavkam/sharpie/blob/main/Sharpie/Window.cs) is a core concept in Curses. Any interaction with the actual terminal surface and user events is done through a `Window`. One can create any number of windows (as long as Curses allows that) through the `Screen.CreateWindow` method. Window instances allow for a multitude of features such as drawing text, erasing, refreshing, reading and etc.

## Sub-Windows
Sub-Windows are just normal Windows that have as parents other windows. Sub-windows share a region of cells with their parent. Any operation on any other of them would result in changes to the other. They are useful in splitting parts of a window into smaller regions, all with their own text wrapping, attributes, and backgrounds. One can create a sub-Window by calling the `Screen.CreateSubWindow` method.

## Pads
The [Pad](https://github.com/pavkam/sharpie/blob/main/Sharpie/Pad.cs) is a type of window that is not actually drawn on the screen. It can be of any size and can be asked to draw parts of itself on the screen at given coordinates. Pads are useful when the contents of a given window would exceed the terminal size. For example, one could implement a scrollable area that would show parts of the pad in a smaller viewport. Use `Screen.CreatePad` to create a new pad.

## Sub-Pads
Following the same logic as sub-Windows, sub-Pads offer the same functionality, only for Pads. The `Screen.CreateSubPad` will allow one to create a sub-Pad.

# Screen
The [Screen](https://github.com/pavkam/sharpie/blob/main/Sharpie/Screen.cs) is a type of Window that is special in Curses. It is automatically created and fills in the entire available area of the Terminal. All important interactions with the visible area of the terminal are done through the Screen. The creation of other windows is also done through the Screen class (see `Create*` set of methods).

The Screen instance can be obtained through `Terminal.Screen` property of an initialized terminal.


