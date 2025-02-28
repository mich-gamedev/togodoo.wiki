Togodoo is a tree-based to-do app made in Godot, and heavily inspired by;
* Godot's scene tree — Notes are organized in blocks, and they can be children of other blocks called Pages, behaving similarly to godot's control nodes for UI
* HTML — similarly to Godot's scene tree, HTML is formatted as a tree, and in Togodoo, projects are simple text files;
```
[Page] New Page
 [Text] Description of topic.
 [Indent] Topic indent
  [Point] Bullet Point 1
  [Point] Bullet Point 2
  [Point] Bullet Point 3
 [Text] Conclusion of topic.
 [Page use_preset_color=false color=Color("#f5a97f")] Important!!
  [Text] [wave]Very[/wave] important note, that should be noticed
```
this human-readable format means you can write them manually, make your own tools to generate them, or use them in other apps
* Text-based user interfaces (TUI) — the interface is heavily inspired by the simplicity of TUIs

