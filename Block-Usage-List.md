<table>
 <tr><th>Name</th><th>Description</th><th>Applicable types</th><th>Takes a value</th>
 <tr><td>property_bool</td><td>Used to add a checkbox</td><td>bool</td><td>No</td></tr>
 <tr><td>└─ title_checkbox</td><td>will add a checkbox in the tree dock.</td><td>...</td><td>No</td></tr>
 <tr><td>property_string</td><td>Used to add a line editor, intended for String types.</td><td>String</td><td>No</td></tr>
 <tr><td>property_multiline</td><td>Used to add a multiline text editor, intended for String types.</td><td>String</td><td>No</td></tr>
 <tr><td>property_float</td><td>Used to add a number form</td><td>float, int</td><td>No</td></tr>
 <tr><td>property_color</td><td>Used to add a color picker</td><td>Color</td><td>No</td></tr>
 <tr><td>property_seperator</td><td>Used to add a separator</td><td>Variant</td><td>No</td></tr>
 <tr><td>property_button</td><td>Used to display a button, see Buttons below.</td><td>bool</td><td>No</td></tr>
 <tr><td>├─ button_title</td><td>The title of the button.</td><td>...</td><td>Yes, String</td></tr>
 <tr><td>├─ button_icon</td><td>The icon of the button, if not provided, no icon will display</td><td>...</td><td>Yes, String</td></tr>
 <tr><td>└─ button_min_width</td><td>The minimum width of the button, if not provided, will shrink as far as possible.</td><td>...</td><td>Yes, int</td>
 <tr><td>property_file</td><td>Used to add a file picker</td><td>String</td><td>No</td>
 <tr><td>└─file_filters</td><td>Used to limit what types you can pick, see File filters below.</td><td>...</td><td>Yes, String</td>
</table>

## File filters
Formatted like `*.extension;TITLE & *.other_extension/*.alt_extenstion;OTHER_TITLE`, i.e. Image uses `*.png;PNG & *.jpg/*.jpeg;JPEG & *.svg;SVG`

## Buttons
When using `property_button` properties, they will be true if they were pressed, otherwise false. This can be used to check if the button was pressed in your `_update_block()` function, i.e.;
```GDScript
@onready var block: Block = %Block

func _update_block() -> void:
    if block.get_arg("my_button_property"): # if this argument is true, the button was pressed for this call
        print("Pressed!!!")
```