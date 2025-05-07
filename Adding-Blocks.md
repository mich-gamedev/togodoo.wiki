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
* Items (`res://blocks/items/`) — Simple, single-element blocks with little-to-no logic
* Controls (`res://blocks/controls/`) — Slightly more complex blocks that often have their own unique logic, but not project automation
* Pages (`res://blocks/pages/`) — general blocks that will organize other blocks and store them as children.
* Widgets (`res://blocks/widgets/`) — the most complex type, will directly automate projects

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
<h3>display</h3>
<pre>
display_name      : the name that will show up in the app
description       : the description that will show in the new block menu
icon              : a path to the used icon
credit            : "from (mod) v(version), by (your name)", i.e. "from Vanilla v1.0.0, by _michdev"
</pre>
<h3>logic</h3>
<pre>
scene             : scene that will be spawned in to the display when added
format            : the name that will be used in the internal project file, should be PascalCase
can_have_children : whether or not the block can have children added to it
</pre>
<hr>
</details>

it can help alot to look at the [existing blocks from the project](https://github.com/mich-gamedev/togodoo/tree/master/blocks) as a reference

### properties
the properties, hints, and usage sections are all used to define your own custom properties
* inside `[properties]`, you should list every property the block may have (in snake_case) and it's default value as the value
* inside `[hints]`, you should reuse the defined property names to write tooltips
* inside `[usage]` is where most of the logic starts, as it's how you define the behavior of the properties
### usage tags
by default, properties will not be displayed in the app, since you need to define how they will behave with usage tags.
* for a boolean checkbox for example, you'd do `my_property = "property_bool"`
* for a string, you'd do `my_property = "property_string"`
see [Usage tags list](https://github.com/mich-gamedev/togodoo/wiki/Block-Usage-List) for a list of all usage tags.
> [!NOTE]
> for `property_*` tags, only the first one found is applied.
