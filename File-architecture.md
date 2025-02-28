This page goes over the file system for modders to use. Any mods will automatically grabbed from their corresponding directory, so all you have to do is add them to the right ones.

By default, names are formatted in `snake_case` to follow [godot's naming conventions](https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html#naming-conventions)
```
res://
├─ assets/                    generic, reusable assets
├─ block/                     blocks go into a subdirectory in here
│  └─ category_name/          type to put the block into (pages, controls, items, or custom category if wanted)
│     └─ block_name/          name to give the block, doesnt need to match the block name but it is reccomended
│        ├─ meta.cfg          metadata for the block
│        ├─ block_name.svg    Togodoo's icons are typically snapped to 16x16 pixels, with a 4x scale.
│        └─ block_name.tscn   this scene should be setup as the block within the central display dock.
├─ block_types/               stores info about block types (currently not implemented)
│  └─ category_name/
│     └─ category_name.svg    icon for the block type
├─ components/                generic, reusable components
├─ project_templates/         generic templates for new projects, will show up in the project manager
├─ property_blocks/           scenes that will be generated into the properties dock when a block is selected
│  └─ property_type.tscn      the file name will be used as the usage tag in metadata files automatically
├─ resources/                 
│  ├─ styles/                 stylebox resources (NOTE: themes will be getting a major refactor soon! mods with this are currently unstable)
|  └─ themes/                 theme resource, and common textures within the theme
├─ scenes/                    generic scenes
└─ templates/                 generic block metadata templates, reccomended you duplicate these and use them within any blocks
```