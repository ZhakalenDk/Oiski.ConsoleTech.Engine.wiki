```cs
namespace Oiski.ConsoleTech.Engine.Controls
```
```cs
public class TextField : Option
```
#### `Inheritance: TextField -> Option -> SelectableControl -> Label -> Control`

### Properties
Access | Type | Name | Description
---|---|---|---|
public | bool | EraseTextOnSelect | If set to `true`, this will erase any text inside the [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) before its write state is initiated
public | bool | ResetAfterFirstWrite | If set to `true` this will set the `EraseTextOnSelect` property to `false` after the first initiated write state

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) | TextField (string, bool) | Initializes a new instance of type [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) where the `Text` property is set. The parsed in boolean defines whether or not to attach the [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) directly to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine).`Controls` heirachy
public | [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) | TextField(string, [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), bool) | Initializes a new instance of type [TextField](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/TextField) where the `Text` and `Position` properties are set. The parsed in boolean defines whether or not to attach the [SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl) directly to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine).`Controls` heirachy

### Code Example
Coming Soon...