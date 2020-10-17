```cs
namespace Oiski.ConsoleTech.Engine
```
```cs
public struct Vector2
```

### Fields
Access | Type | Name | Description
---|---|---|---|
public readonly | int | x | The vectors value on the X-axis
public readonly | int | y | The vectors value on the Y-Axis


### Methods
Access | Type | Definition| Description
---|---|---|---|
public | [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) | Vector2(int, int) | Initializes a new instance of type [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) where `X` and `Y` are set.
public static | bool | operator ==([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2)) | Compares two [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) `objects` and will return `true` if the two [Vector2's](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) contain the same `x` and `y` values. Otherwise it returns `false`
public static | bool | operator !=([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2)) | Compares two [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) `objects` and will return `true` if the two [Vector2's](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) does not contain the same `x` and `y` values. Otherwise it returns `false`
public | string | ToString() | A string representation of the current [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) as "(_`x`,`y`_)"
public | bool | Equals(object) | Will determine if `this` instance is equal to the parsed in `object` and returns `true` if they're equal. Otherwise returns `false`
public | int | GetHashCode() | Returns the hash code for `this` instance as A 32-bit signed `integer`

### Code Example
Coming Soon...