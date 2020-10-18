```cs
namespace Oiski.ConsoleTech.Engine.Rendering
```
```cs
public class Renderer
```

### Properties
Access | Type | Name | Description
---|---|---|---|
protected | int | BorderThickness_X | Defines the thickness of the border on the X-axis used to frame the **screenspace**
protected | int | BorderThickness_Y | Defines the thickness of the border on the Y-axis used to frame the **screenspace**
public | char[,] | Grid | This is the defined **screenspace**, which includes the border of the rendered **screenspace**.
public | [RenderConfiguration](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderConfiguration) | Configuration | The configuration for how the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) should behave when rendering the base **screenspace**. This is by default set to have a width and heigth that represents the dimensions of the current `Console` window.

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public virtual | void | InitRenderer () | This will initiate the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) and apply the associated [RenderConfiguration](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderConfiguration).
protected virtual | void | InitGrid (int, int) | Initialize the two-dimensional `char` grid
protected virtual | void | BuildScreenBorder () | Builds the border used to frame the **screenspace**
public virtual | void | InsertAt ([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), char) | Insert a `char` value in the [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) defined position, which is a zero based index that defines where the insertion should happen
public virtual | void | InsertAt ([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), string) | Insert a range of `chars` represented as a `string` at the zero indexed [Vector2]() position
protected virtual | void | RenderCharacter (int, int) | Writes the `char` from the `Grid` at the parsed in integer index to the `Console` window
public virtual | void | Render () | This will render the current `Grid` as a 2-dimensional screen in the `Console`

### Code Example
Coming Soon...