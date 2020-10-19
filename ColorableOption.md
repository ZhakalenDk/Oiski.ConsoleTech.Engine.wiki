```cs
namespace Oiski.ConsoleTech.Engine.Color.Controls
```
```cs
public class ColorableOption : Label, IColorableControl
```
#### `Inheritance: ColorableOption -> Option -> SelectableControl-> Label -> Control`

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) |TextColor | The [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) to apply as text color in the `Console`
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) | BorderColor | The [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) to apply as border color in the `Console`
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor)[,] | ColorGrid | The grid that contains the [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) mappings for `this` [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | [ColorableOption](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableOption) | ColorableOption(string, [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor), [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor), bool) | Initializes a new instance of type [ColorableOption](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableOption) where the `Text`, `TextColor` and `BorderColor` is set. The parsed in boolean `value` defines whether or not to attach `this` [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) **directly** to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine)
public | [ColorableOption](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableOption) | ColorableOption(string, RenderColor, RenderColor, Vector2, bool) | Initializes a new instance of type [ColorableOption](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableOption) where the `Text`, `TextColor`, `BorderColor` and `Position` is set. The parsed in boolean `value` defines whether or not to attach `this` [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) **directly** to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine)

### Code Example
Coming Soon...