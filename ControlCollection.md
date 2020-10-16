# ControlCollection
```cs
namespace Oiski.ConsoleTech.Engine.Controls
```
```cs
public class ControlCollection
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | IReadOnlyList<[Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)> | GetControls | Returns an IReadOnlyList<[Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)> containing all [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) in the [ControlCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ControlCollection)
public | IReadOnlyList<[SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl)> | GetSelectableControls | Returns an IReadOnlyList<[SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl)> containing all [SelectableControls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) in the [ControlCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ControlCollection)

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | bool | IsEmpty() | `true`if there's no [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) in the [ControlCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ControlCollection). Otherwise `false`/>
public | void | AddControl([Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)) | Add a [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) to the [ControlCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ControlCollection)
public | bool | RemoveControl([Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)) | `true` if the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) could be removed, otherwise `false`
public | [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) | FindControl(Predicate<[Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)>) | Search the list of [Controls](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) for a [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) and return the first occurence that matches the predicate. If no [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) is found it will return `null`
public | [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) | FindControl([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2)) | Search for a [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) and return the first occurence that matches the [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2). If no match is found it will return `null`

### Code Example
Coming Soon...