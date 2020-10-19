```cs
namespace Oiski.ConsoleTech.Engine.Color.Rendering
```
```cs
public struct RenderColor
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | ConsoleColor | ForegroundColor | The `ConsoleColor` to apply as `Console.ForegroundColor`
public | ConsoleColor | BackgroundColor | The `ConsoleColor` to apply as `Console.BackgroundColor`

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | string | ToString() | A formated `string` representing `this` instance as (`ForegroundColor`, `BackgroundColor`)
public | void | ToConsole() | Writes the [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) into the `Console` with the appropiate color applied as (`ForegroundColor`, `BackgroundColor`)
public | bool | Equals(object) | This will return `base`.Equals(object)
public | int | GetHashCode() | this will return `base`.GetHashCode()
public static | bool | operator ==([RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor), [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor)) | Compares the parsed [RenderColors](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) for equality. Returns `true` if the color `values` are equal. Otherwise `false`
public static | bool | operator !=([RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor), [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor)) | Compares the parsed [RenderColors](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) for inequality. Returns `true` if color `values` are not equal. Otherwise `false`
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) | RenderColor(ConsoleColor, ConsoleColor) | Initialize a new instance of type [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) where the foreground and background `ConsoleColors` are set.

### Code Example
Coming Soon...