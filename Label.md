# Label
```cs
namespace Oiski.ConsoleTech.Engine.Controls
```
```cs
public class Label : Control
```
#### `Inheritance: Label -> Control`

### Properties
Access | Type | Name | Description
---|---|---|---|
public | string | Text | The string value inside the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)
public | [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) | Size | The size of the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)
protected | bool[] | VisibleBorder | Defines the visible area of the border for the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label). Use [BorderArea](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/BorderArea) `enum` to access the individual components of the border through this member

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
protected | void | CorrectSize () | This ensures that the width of the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) always encapsulates the `Text` proptery value
public | void | SetBorder ([BorderArea](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/BorderArea), bool) | Define which parts of the border that should be visible when the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) is rendered
public | void | BorderStyle ([BorderArea](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/BorderArea), char) | Change the border style for the [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label)
public | [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) | Label(string, bool) | Initializes a new instance of type [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) where the `Text` is set, and attaches the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) directly to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine).`Controls` heirachy, if the parsed in boolean value is not set to `false`
public | [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) | Label(string, [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), bool) | Initializes a new instance of type [Label](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Label) where the `Text` and `Position` properties are set, and attaches the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) directly to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine).`Controls` heirachy, if the parsed in boolean value is not set to `false`

### Code Example
Coming Soon...