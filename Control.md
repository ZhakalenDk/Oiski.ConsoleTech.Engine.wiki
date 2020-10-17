# Control
```cs
namespace Oiski.ConsoleTech.Engine.Controls
```
```cs
public abstract class Control
```
### Fields
Access | Type | Name | Description
---|---|---|---|
protected | char[,] | grid | The local two-dimensional grid holds the unrendered _template_ for the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)
protected readonly | char[] | border | The symbols used to construct the border of the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)

### Properties
Access | Type | Name | Description |
---|---|---|---|
public | int | IndexID | The ID that defines this object in the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) herirachy
public | int | ZIndex | This is the index identifier that determines in which order controls should be rendered. **Note:** Lower numbers will render **on top** of higher numbers.
public | [Vector2]() | Size | The [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) size for the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)
public | [Vector2]() | Position | The [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) position in screenspace cordinates

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | void | SetZIndex(int) | Set the ZIndex for this [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)
public | [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)| Control(bool) | 