```cs
namespace Oiski.ConsoleTech.Engine.Rendering
```
```cs
public class RenderConfiguration
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) | Size | This is the **horizontal** and **vertical** size of the screenspace that the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) will render
public | char | GetCornerChar | The `char` the [Renderer] will use as **corner** for the screen border
public | char | GetVerticalChar | The `char` the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) will use as **vertical** screen border
public | char | GetHorizontalChar | The `char` the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) will use as **horizontal** screen border

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | void | ChangeBorderStyle([BorderArea](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/BorderArea), char) | Change the style of the border defined by parsed in [BorderArea](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/BorderArea)
public | [RenderConfiguration](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderConfiguration) | RenderConfiguration([Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2), char, char, char) | Initializes a new instance of type [RenderConfiguration](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderConfiguration) where the size of the **screenspace** is defined by the [Vector2](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Vector2) parameter. The border of the **screenspace** is rendered based on parsed in `char` parameters. 

### Code Example
Coming Soon...