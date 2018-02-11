This page talks about events, methods and properties of `Rg.Plugins.Popup.Pages.PopupPage` and how to work with them

### Events

* **BackgroundClicked** - Invoked when a background of the popup page is clicked

### Properties

* **IsAnimationEnabled** - Enables or disables an animation of `PopupPage`
* **Animation** - Sets or gets current animation of `PopupPage`
* **CloseWhenBackgroundIsClicked** - Enables or disables closing popup page, when a background of the `PopupPage` is clicked
* **HasSystemPadding** - Enables or disabled applying `SystemPadding` for the `PopupPage` 
* **SystemPadding** - Gets current system padding. [See more information about it](https://github.com/rotorgames/Rg.Plugins.Popup/wiki/PopupPage#system-padding-description)

### Overrided Methods

**OnAppearingAnimationBegin**, **OnAppearingAnimationEnd**, **OnDisappearingAnimationBegin**, **OnDisappearingAnimationEnd**, **OnAppearingAnimationBeginAsync**, **OnAppearingAnimationEndAsync**, **OnDisappearingAnimationBeginAsync**, **OnDisappearingAnimationEndAsync** - These methods are used for customize an animation in the `PopupPage`. [[See more information about overrided methods of PopupPage for animations]]

### System Padding Description

`SystemPadding` is left, top, right and button offsets for native platforms. For example it can be a height of title bar on Android and iOS, software navigation buttons bar on Android AppCompat or height of keyboard from a bottom.

![Android SystemPadding](https://github.com/rotorgames/Rg.Plugins.Popup/blob/master/icons/system-padding-droid.png) ![iOS SystemPadding](https://github.com/rotorgames/Rg.Plugins.Popup/blob/master/icons/system-padding-ios.png)