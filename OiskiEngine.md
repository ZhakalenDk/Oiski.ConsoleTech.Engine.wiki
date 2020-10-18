```cs
namespace Oiski.ConsoleTech.Engine
```
```cs
public static class OiskiEngine
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public static | [RenderConfiguration](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderConfiguration) | Configuration | The confiuration that is used to set the how the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) behaves
public static |  [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) | Input | The [OiskiEngines](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine) [InputController](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/InputController) that will listen and registrer input from an user.
public static | [ControlCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ControlCollection) | Controls | Contains all the controls that are attached **directly** to the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine)

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public static | void | ChangeRenderer ([Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer)) | Change the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) for the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine). **Note:** The `default` [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) will be sufficient in most cases.
public static | void | Run () | Begin the execution of the [OiskiEngine](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/OiskiEngine) and it's internal functionalities

### Code Example
Coming Soon...