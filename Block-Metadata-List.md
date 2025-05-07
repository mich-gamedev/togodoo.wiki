if tag has `(needs value)` beside it, the tag is formatted like `tag=value`
```
property_bool : used to add a checkbox, intended for bool types.
└─ title_checkbox : will add a checkbox in the tree dock, first property in list that has this will be used.

property_string : used to add a line editor, intended for String types.

property_multiline : used to add a multiline text editor, intended for String types.

property_float : used to add a number form, intended for float and int types.

property_color : used to add a color picker, intended for Color types.

property_seperator : used to add a seperator, can be any type (won't change anything)

property_button : used to display a button.
├─ button_title : the title of the button. (needs value)
├─ button_icon : the icon of the button, if not provided, no icon will be given. (needs value)
└─ button_min_width : the minimum width of the button, if not provided, will shrink as far as possible. (needs value)

property_file : used to add a file picker, intended for String types
└─ file_filters: used to limit what types you can pick, see File filters below. (needs value)
```

## File filters
formatted like `*.extension;TITLE & *.other_extension/*.alt_extenstion;OTHER_TITLE`, i.e. Image uses `*.png;PNG & *.jpg/*.jpeg;JPEG & *.svg;SVG`