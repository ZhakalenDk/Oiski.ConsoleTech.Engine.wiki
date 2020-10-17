# Label
```cs
namespace Oiski.ConsoleTech.Engine.Controls
```
```cs
public abstract class SelectableControl : Label
```
#### `Inheritance: SelectableControl -> Label -> Control`

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) | SelectedIndex | Defines the index heriachy of which any [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) is selected in an ascending order.
public | bool | IsSelected | Whether or not the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) is currently selected
public event | Action<[SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl)> | OnSelect | The `event` that would occur when the [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) is selected. The [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) parameter refers to the [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) that fires the `event`
public | [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) | SelectableControl(string, bool) | Initializes a new instance of type [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) where the `Text` property is set. The parsed boolean value defines whether or not to directly attach `this` [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine)

### Code Example
Coming Soon...