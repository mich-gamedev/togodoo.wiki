## Filesystem
All blocks are stored in the `res://blocks/` directory of the project.
```
res://
└─ blocks/
   └─ <category_name>/
      └─ <block_name>/
```
Note the `<block_name>` doesn't entirely matter, as it's not actively used beyond organization. `<category_name>` will be used in-app to separate blocks though, but it's mostly#  aesthetic.

## Organization
Togodoo has 4 built-in block categories, and it is recommended (though not required) that you stick to these.
<table>
 <tr><th>Category</th><th>Path</th><th>Description</th></tr>
 <tr><td>Items</td><td>res://blocks/items/</td><td>Simple, single-element blocks with little-to-no logic</td></tr>
 <tr><td>Controls</td><td>res://blocks/controls/</td><td>Slightly more complex blocks that often have their own unique logic, but not project automation</td></tr>
 <tr><td>Pages</td><td>res://blocks/pages/</td><td>General blocks that will organize other blocks and store them as children.</td></tr>
 <tr><td>Widgets</td><td>res://blocks/widgets/</td><td>The most complex type, will directly automate projects</td></tr>
</table>

## Metadata
Within a block's folder, it always has a `meta.cfg` file that should look like this (template found in `res://templates/block_meta_no_comments.cfg`)
```INI
[display]
display_name="Block Name Here"
description="Block description here."
icon=""
credit=""
[logic]
scene=""
format="BlockNameHere"
can_have_chilren=false
[properties]

[hints]

[usage]
```
<details open>
<summary>Setting info</summary>
<h3>Display</h3>
<table>
 <tr><th>Property</th><th>Description</th></tr>
 <tr><td>display_name</td><td>The name that will show up in the app</td></tr>
 <tr><td>description</td><td>The description that will show in the new block menu</td></tr>
 <tr><td>icon</td><td>A path to the used icon</td></tr>
 <tr><td>credit</td><td>"from (mod) v(version), by (your name)", i.e. "from Vanilla v1.0.0, by _michdev"</td></tr>
</table>
<h3>Logic</h3>
<table>
 <tr><th>Property</th><th>Description</th></tr>
 <tr><td>scene</td><td>The scene that will be spawned in to the display when added</td>
 <tr><td>format</td><td>The name that will be used in the internal project file, should be PascalCase</td>
 <tr><td>can_have_children</td><td>Whether or not the block can have children added to it</td>
</table>
<hr>
</details>

It can help alot to look at the [existing blocks from the project](https://github.com/mich-gamedev/togodoo/tree/master/blocks) as a reference

### Properties
The properties, hints, and usage sections are all used to define your own custom properties
* Inside `[properties]`, you should list every property the block may have (in snake_case) and it's default value as the value
* Inside `[hints]`, you should reuse the defined property names to write tooltips
* Inside `[usage]` is where most of the logic starts, as it's how you define the behavior of the properties
### Usage tags
By default, properties will not be displayed in the app, since you need to define how they will behave with usage tags.
* For a boolean checkbox for example, you'd do `my_property = "property_bool"`
* For a string, you'd do `my_property = "property_string"`
See [Usage tags list](https://github.com/mich-gamedev/togodoo/wiki/Block-Usage-List) for a list of all usage tags.
> [!NOTE]
> For `property_*` tags, only the first one found is applied.
