# Label
```cs
namespace Oiski.ConsoleTech.Engine.Controls
```
```cs
public class Menu : Control
```
#### `Inheritance: Menu -> Control`

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [ControlCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ControlCollection) | Controls | The collection of [controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control), which are directly connected to `this` [Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Menu) instance
public |  Action<[SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl)> | OnTarget | The `event` that is triggered when a [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) is targeted by the [OiskiEngines](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine) [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController)

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | void | Show(bool) | If the parsed boolean value is `true´ the [Menu](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Menu) will be rendered by the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine). Otherwise it will not be rendered
protected virtual | void |  MarkTarget([SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl)) | The default behavior attached to the `OnTarget` `event`

### Code Example
Coming Soon...