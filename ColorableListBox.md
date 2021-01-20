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
public | [RenderColor]() | TextColor | The color of the text inside the [ColorableListBox<T>]()
public | [RenderColor]() | BorderColor | The color of the border for the [ColorableListBox<T>]()
public | [RenderColor]() | HighlightColor | The color applied to the highlighted [ListBoxItem<ValueType>]() in the [ColorableListBox<T>]()
public | [RenderColor]()[,] | ColorGrid | The 2-dimensional [RenderColor]() grid mapping the colors for the [IColorableControl]()
public | `int` | LeftMargin | The offset from the left border
public | `int` | RightMargin | The offset from the right border
public | `int` | TopMargin | The offset from the top border
public | `int` | BottomMargin | The offset from the bottom border
public | [ListBoxItemCollection<T>]() | Items | The collection of [ListBoxItem<ValueType>]()
public | `int` | MaxPrPage | The maximum amount of [ListBoxItem<ValueType>]() that can be displayed at any given time in the [ColorableListBox<T>](). This defines the inner height of the content section.
public | `bool` | SelectableItems | Whether or not the items in the list can be navigated and selected
public | [ListBoxItem<T>]() | GetSelectedItem | Returns the currently selected [ListBoxItem<ValueType>]() in the list. If `SelectableItems` is not `true` this will return `null`
public | `int` | SelectedItemIndex | The index of the currently highlighted [ListBoxItem<ValueType>]()

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
protected override | `char`[,] | Build () | Builds the [Control]() as a 2-dimensional array. This is used by the [Renderer]() to draw the [Control]() in the `Console` window. Override this to define how a [Control]() should be drawn out by the [Renderer](). This will return a two dimensional array that contains the visual blueprint for the [Control]()
public | `void` | [ColorableListBox]()(`string`,`int`,`int`,[RenderColor](),[RenderColor](),`bool`) | Creates a new instance of type [ColorableListBox<T>]() where the header text and colors are set. Additionally the inner width and max displayable item count is also set.
protected virtual | `void` | Update ([Control]()) | The event that handles the navigation of the items in the listbox when `SelectableItems` is `true`.
protected virtual | `void` | Select ([SelectableControl]()) | The behavior that is triggered when the [ColorableListBox<T>]() is selected

### Code Example
Coming Soon...