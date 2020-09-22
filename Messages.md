# Messages
Here are listed all the possible messages send by one of the included objects.
The information provided in the brackets describes the info1 and info2 of a message.

Whenever an item is provided as an information it represents the ak::ID of an item in the object.
All the provided events are described by ak::core::eventType.

### Action
- Clicked()
- Focused()

### CheckBox
- Clicked()
- State changed()
- Toggeled to checked()
- Toggeled to unchecked()

### ColorEditButton
- Changed()

### PropertyGrid
- Changed(item)

### Table
- Changed(row, column)
- Clicked(row, column)
- Double clicked(row, column)
- Focused(row, column)

### TextEdit
- Cursor position changed()
- Selection changed()
- Text changed()

### Tree
- Activated(item)
- Clicked(item)
- Collapsed(item)
- Double clicked(item)
- Expanded(item)
- Focused(item)
- Selection changed()
