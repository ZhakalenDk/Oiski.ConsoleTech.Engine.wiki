```cs
namespace Oiski.ConsoleTech.Engine.Controls
```
```cs
public class ListBoxItemCollection<T> : IEnumerable
```

### Properties
Access | Type | Name | Description
---|---|---|---|
public | [ListBoxItem](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ListBoxItem) | this[int _index] | Returns an instance of type [ListBoxItem<ValueType>]() from the [ListBoxItemCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ListBoxItemCollection) at the specified `int` index
public | `int` | Count | The amount of items currently in the collection

### Methods
Access | Return Type | Definition | Description |
---|---|---|---|
public | `void` | AddItem([ListBoxItem](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ListBoxItem)) | Adds an item to the collection
public | `void` | AddItem(`string`,`T`) | Creates and adds a new [ListBoxItem<ValueType>]() where the text and value is set
public | `void` | RemoveItemAt(`int`) | Remove a [ListBoxItem<ValueType>]() from the collection at the specified `int` index
public | `bool` | RemoveItem([ListBoxItem](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ListBoxItem)) | Remove a item from the collection
public | [ListBoxItem](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ListBoxItem) | FindBy(`T`) | Searches the collection for an item with a value that matches `T` value. Returns the first occurence where the [ListBoxItem<ValueType>].`Value` = `T`
public | `IEnumerator<`[ListBoxItem](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ListBoxItem)`>` | GetEnumerator () | Returns an enumerator that iterates over the [ListBoxItemCollection](https://github.com/ZhakalenDk/Oiski.ConsoleTech.Engine/wiki/ListBoxItemCollection)

### Code Example
Coming Soon...