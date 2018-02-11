The plugin has some changes between v1.0.x and v1.1.x. These changes allow you to use the plugin better and they improve performance and a stable.

## Initialization
Beginning with v1.1.x the plugin must be initialized for each platform. [See more information here](https://github.com/rotorgames/Rg.Plugins.Popup/wiki/Getting-started#initialization).

## Navigation
Beginning with v1.1.x you should not use `PopupNavigation` globally. You should use the instance of the `IPopupNavigation`. [[See for more information|Navigation]]

## PopupPage

#### Changes
* **IsAnimating** to **IsAnimationEnabled**
* `Task` **OnAppearingAnimationEnd()** to `void` **OnAppearingAnimationEnd()** - That to use async OnAppearingAnimationEnd method just use `Task` **OnAppearingAnimationEndAsync()**
* `Task` **OnDisappearingAnimationBegin()** to `void` **OnDisappearingAnimationBegin()** - That to use async OnDisappearingAnimationBegin method just use `Task` **OnDisappearingAnimationBeginAsync()**

#### Features
You can see all new features of PopupPage [[here|PopupPage]].

## Android Back Button
After updating to v1.1.x popup pages will not disappear when an android hardware back button is pressed. It happens because the plugin has used reflection for overriding an android back button. I think that it has been dirty code and it have a lot of problems. [See it for adding an android back button support](https://github.com/rotorgames/Rg.Plugins.Popup/wiki/Getting-started#android-back-button)