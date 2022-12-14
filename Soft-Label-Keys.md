This feature allows applications to allocate a bottom row of the screen to draw a status bar of sorts that displays a number of labels.
It can be optionally enabled through the `TerminalOptions` class when initializing the `Terminal` instance.

![image](https://user-images.githubusercontent.com/7327309/207664161-d208a926-a7ca-4683-b107-3b3ac255fefc.png)

Use the `Terminal.SoftLabelKeys` property to obtain the instance of [SoftLabelKeyManager](https://github.com/pavkam/sharpie/blob/main/Sharpie/SoftLabelKeyManager.cs) class. This object will allow the developer to set the labels (using `SetLabel()` method), or change the bar's style and background.

