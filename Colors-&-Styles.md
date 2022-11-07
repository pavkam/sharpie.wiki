# Color Support
Color support is provided through the [ColorManager](https://github.com/pavkam/sharpie/blob/main/Sharpie/ColorManager.cs) class. The instance of this class can be obtained by referencing the `Terminal.Colors` property after the terminal is initialized.

There are three important properties one can consult to check for color features of the terminal:
* `Enabled` is `true` if the color support has been enabled at the terminal initialization time (through `TerminalOptions`),
* `ColorsAreSupported` specifies whether the terminal supports colors in general, and,
* `CanRedefineColors` specifies whether the terminal allows redefining the colors.

Normally all modern terminals support colors and most, if not all applications will enable color support. But these properties are still kept for sanity reasons. `CanRedefineColors` on the other hand depends on the terminal emulator being used. Most will support color redefinition as well.

## Color Mixtures
To use colors in a **Sharpie** application, one needs to create [ColorMixture](https://github.com/pavkam/sharpie/blob/main/Sharpie/ColorMixture.cs) instances. A `ColorMixture` is a combination of a _foreground_ and a _background_ color. Each cell on the terminal uses these two colors to draw, thus, a mixture is always required.

To manipulate `ColorMixture` instances, one can use `ColorManager.MixColors` and `ColorManager.ReMixColors` methods. The application can then cache the `ColorMixture` instances and use them all over the code. For example, one could define a `ButtonColorMixture` that would be a standard mixture used throughout the entirety of the application.

## Redefining Colors
For terminals that support this functionality, one can use `ColorManager.RedefineColor` method to change the `RGB` of individual colors to any value beyond the standard ones. This is useful for applications looking for more realistic color palettes. To obtain the `RGB` of a color, one can use `ColorManager.BreakdownColor` on a given color.

For convenience, the standard colors are defined in [StandardColor](https://github.com/pavkam/sharpie/blob/main/Sharpie/StandardColor.cs) enum.

# Video Attributes
The [VideoAttrbute](https://github.com/pavkam/sharpie/blob/main/Sharpie/VideoAttrbute.cs) enum defines a large number of attributes that can be applied to text within the terminal. For example `VideoAttribute.Underline` will draw underlined text if applied. Attributes are flags and can be combined together such as:
```csharp
var attrs = VideoAttribute.StandOut | VideoAttribute.Underline;
```

Note that not all attributes are available on all terminals. To check for supported attributes use `Terminal.SupportedAttributes` value:
```csharp
var attrs = terminal.SupportedAttributes.HasFlag(VideoAttribute.Underline) ? VideoAttribute.Underline : VideoAttribute.Italic;
```

# Styles
Finally, the combination of `ColorMixture` and `VideoAttributes` is called a [Style](https://github.com/pavkam/sharpie/blob/main/Sharpie/Style.cs). Application developers are encouraged to create styles and cache them for the entirety of the application's lifetime. This eases the development and allows maintaining a consistent look-and-feel of the UI within the terminal.
