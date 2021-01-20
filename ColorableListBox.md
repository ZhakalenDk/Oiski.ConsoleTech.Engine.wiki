```cs
namespace Oiski.ConsoleTech.Engine.Color.Controls
```
```cs
public class ColorableListBox<T> : SelectableControl, IColorableControl
```
#### `Inheritance: ColorableListBox -> SelectableControl -> Label -> Control`

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) | TextColor | The color of the text inside the [ColorableListBox<T>](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableListBox)
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) | BorderColor | The color of the border for the [ColorableListBox<T>](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableListBox)
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) | HighlightColor | The color applied to the highlighted [ListBoxItem<ValueType>]() in the [ColorableListBox<T>](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableListBox)
public | [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor)[,] | ColorGrid | The 2-dimensional [RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor) grid mapping the colors for the [IColorableControl]()
public | `int` | LeftMargin | The offset from the left border
public | `int` | RightMargin | The offset from the right border
public | `int` | TopMargin | The offset from the top border
public | `int` | BottomMargin | The offset from the bottom border
public | [ListBoxItemCollection<T>]() | Items | The collection of [ListBoxItem<ValueType>]()
public | `int` | MaxPrPage | The maximum amount of [ListBoxItem<ValueType>]() that can be displayed at any given time in the [ColorableListBox<T>](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableListBox). This defines the inner height of the content section.
public | `bool` | SelectableItems | Whether or not the items in the list can be navigated and selected
public | [ListBoxItem<T>]() | GetSelectedItem | Returns the currently selected [ListBoxItem<ValueType>]() in the list. If `SelectableItems` is not `true` this will return `null`
public | `int` | SelectedItemIndex | The index of the currently highlighted [ListBoxItem<ValueType>]()

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
protected override | `char`[,] | Build () | Builds the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) as a 2-dimensional array. This is used by the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer) to draw the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) in the `Console` window. Override this to define how a [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control) should be drawn out by the [Renderer](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Renderer). This will return a two dimensional array that contains the visual blueprint for the [Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)
public | `void` | [ColorableListBox](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableListBox)(`string`,`int`,`int`,[RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor),[RenderColor](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/RenderColor),`bool`) | Creates a new instance of type [ColorableListBox<T>](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableListBox) where the header text and colors are set. Additionally the inner width and max displayable item count is also set.
protected virtual | `void` | Update ([Control](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/Control)) | The event that handles the navigation of the items in the listbox when `SelectableItems` is `true`.
protected virtual | `void` | Select ([SelectableControl](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/SelectableControl)) | The behavior that is triggered when the [ColorableListBox<T>](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ColorableListBox) is selected

### Code Example
Coming Soon...