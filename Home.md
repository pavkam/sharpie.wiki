Welcome to **Sharpie**, the Curses-based terminal manipulation library for modern .NET.

Start by reading about [Setting Up The Terminal](Setting-Up-the-Terminal), and feel free to report any [issues](https://github.com/pavkam/sharpie/issues) and improvement requests.

The library was born out of my necessity for a simple .NET library for using the terminal. The standard .NET `Console` class was not suitable for my needs as it abstracts things way too much. The only viable way was either to write an `xterm`/`vt1000` emulation library from scratch or use an existing one such as `ncurses`. I chose the latter as `ncurses` is well-established, maintained and available on multiple platforms.

The philosophy behind this library is simple -- _provide a thin layer over ncurses_ and still hide away as many details as possible. Some of `ncurses` functionality is deliberately not used or disabled as it doesn't add any value or creates too many complications. For example, things such as `nl`, `halfdelay` modes and all `mv*` functions and etc are deliberately not used.

On the other hand, colour management is not totally abstracted away. Things like `colorpair` is simply packaged in `ColorMixture` class to make it more .NET-ish but otherwise unchanged.

You can learn more by studying the source code.

**Enjoy!**