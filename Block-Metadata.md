When creating a new block, they need a meta.cfg to function, which tells Togodoo things like the tag to give it, the icon to display, or properties it has and how to use them.

Godot's *.cfg files use INI formatting, see [ConfigFile](https://docs.godotengine.org/en/stable/classes/class_configfile.html) for formatting rules

Also see `res://templates/`, which has templates you can duplicate to make your own metadata file easily.
```
[display]
display_name="Block Name Here"              Default name of block, and the name that shows up in "Create new block" menu
description="Block description here."       Description of block that shows up in "Create new block" menu
icon=""                                     Icon that gets used in editor for your block, should be in #FFFFFF as it will be tinted
[logic]
scene=""                                    Path to scene that will be instances as the block in the central display dock
format="BlockNameHere"                      Tag that the block uses when saved to a *.togodoo file
[properties]
                                            Put the property name and default value here, snake_case is reccomended
                                            NOTE: if you need a color, copy the color's HEX code, 
                                            open res://components/convenience/hex_to_rgb.gd,
                                            and then navigate to File > Run, and it will copy the color to clipboard.
[hints]
                                            Put the tooltip here, formatted as property_name="tooltip here"
[usage]
                                            Put usage tags here, formatted as property_name="property_tag_0,property_tag_1,etc"
                                            BUILT IN USAGE TAGS:
                                            - "none" : the default tag if unused, won't show up in properties dock
                                            - "property_bool" : adds a checkbox to properties dock 
                                            - "property_string" : adds a single-lined textbox to properties dock
                                            - "property_multiline" : adds a multi-lined textbox to properties dock
                                            - "property_seperator" : adds a seperator to the properties dock
                                            - "title_checkbox" : adds a checkbox next to block's title in tree, only the first property with this tag will be used currently.
```