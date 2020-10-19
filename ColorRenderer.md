```cs
namespace Oiski.ConsoleTech.Engine.Color.Rendering
```
```cs
public class ColorRenderer : Renderer
```
#### `Inheritance: ColorRenderer -> Renderer`

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor)[,] | ColorGrid | The [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) mapping that matches the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor).`Grid` `chars`
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) | DefaultColor | The `default` [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) to apply to the **screenspace**. **Note:** [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor).`ForegroundColor` is applied as border `ConsoleColor`, where as [RenderColor].`BackgroundColor` is the **screenspace** `ConsoleColor`

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | void | InsertAt([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), char) | Inserts a `char` `value` into the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer).`Grid` and maps the appropriate [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor)
protected virtual | void | MatchColor([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2)) | Maps the entire [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) if it implements [IColorableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/IColorableControl). Otherwise it's ignored
protected | void | InitGrid(int, int) | Initiates the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer).`Grid` and the `ColorGrid`
protected | void | BuildScreenBorder() | Builds the screens border with [RenderColors](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) then builds the `base` border of `chars`
protected | void | RenderCharacter(int, int) | Renders a specific `char` `value` and applies the matching mapped [RenderColors](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) from the `ColorGrid`[`int`, `int`]. The parsed integer `values` represents the X and Y index in the `ColorGrid`

### Code Example
Coming Soon...