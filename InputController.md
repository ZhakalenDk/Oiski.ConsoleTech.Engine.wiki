# ControlCollection
```cs
namespace Oiski.ConsoleTech.Engine.Input
```
```cs
public class InputController
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) | GetSelectedIndex | The index that defines the current position of the selection marker
public | Action<[SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl)> | AtTarget | The event that is triggered when a [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) is targeted by the selection system. **Note:** This is triggered **before** any other event, which originated in this `class`
public | string | TextInput | The text input gathered while `CanWrite` is active. Use this retrieve string input from the user through the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController)
public | [KeyBindings](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/KeyBindings) | NavigationKeys | The keys used to navigate the selection system.
public | bool | InputEnabled | If `true` input will be enabled for the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController)
public | bool | NavigationEnabled | If `true` navigation will be enabled for the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController)
public | bool | HorizontalNavigationEnabled | If `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) can recieve input on the horizontal navigational axis
public | bool | VerticalNavigationEnabled | If `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) can recieve input on the vertical navigational axis
public | bool | HorizontalClamp | If `true` the selection system won't go negative on the X-axis
public | bool | VerticalClamp | If `true` the selection system won't go negative on the Y-axis
public | bool | CanSelect | If `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) will be able to select a [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) on the selection system
public | bool | CanWrite | If `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) can gather text input from a user. **Note:** Use `TextInput` to retrieve the input

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | void | EnableInput(bool) | Enables the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) for recieving input
public | void | SetNavigation(bool) | When the parsed boolean value is `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) can use the `NavigationKeys` property to increase or decrease the current selected index on either axis
public | void | SetNavigation(string, bool) | When parsed boolean value is `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) can use the `NavigationKeys` property to increase or decrease the current selected index on the axis defines by the parsed in string value. **Note:** Use _Horizontal_ for x-axis and _Vertical_ for y-axis when defining the axis.
public | void | SetClamp(string, bool) | Will clamp the value on the axis defined by the parsed in string value, so the current selection index can't go negative or higher than the amount of **directly** attached [SelectableControls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) in the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine).`Controls` collection
public | void | SetSelect(bool) | If the parsed in boolean value is `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) can select a [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) at the selection index target
public | void | SetWriting(bool) | If the parsed ion boolean value is `true` the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) will be able to recieve text input
public | string | SetTextInput(string) | Set the value of `TextInput` to parsed in string value
public | void | ResetSlection() | Reset the selected index back to zero on both axises
public | void | ListenForInput() | Begin listening for user input
protected virtual | void | Start() | Begin the [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) loop

### Code Example
Coming Soon...