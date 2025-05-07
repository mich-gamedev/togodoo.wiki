## File System
A mod's file system generally looks like this;
```
mod_name/
├─ info.cfg
└─ index.pck
```
> [!NOTE]
> This folder should be outside the godot project.
* info.cfg is all the mod's metadata, see Mod info below.
* index.pck will be created later, and it holds all your project files from godot
## Mod info
If you look in `res://vanilla/`, you'll see an `info.cfg`. these files hold all the metadata for a mod, letting togodoo display it in-app nicely.
#### info.cfg 
```INI
[display]
display_name="Vanilla"
description="The base contents of the app."
version="1.0.0"
author="_michdev"
changelog=""
icon="res://icon.svg"
web_icon="https://raw.githubusercontent.com/mich-gamedev/togodoo/fdc890560d2e2c169a03a6f0afaff1cdb80432b4/icon.svg"

[links]
discord=""
github="https://github.com/mich-gamedev/togodoo"
gitlab=""
custom=[]
custom_icon=[]
custom_tooltip=[]

[logic]
name="vanilla"

```
> [!IMPORTANT]
>Currently display/changelog, display/web_icon, and links/ are not used, but may be at a later time.
<details open>
<summary>Setting info</summary>
<h3>Display</h3>
<table>
 <tr><th>Property</th><th>Description</th></tr>
 <tr><td>display_name</td><td>The name shown in the mod manager, should be properly capitalized with spaces i.e. 'My Cool Mod'</td></tr>
 <tr><td>description</td><td>Info about the mod's purpose and usage, does support BBCode formatting.</td></tr>
 <tr><td>version</td><td>Shown beside the name in the mod manager, mostly arbitrary. standard is <a href=https://semver.org/>semantic versioning</a></td></tr>
 <tr><td>author</td><td>Your name :]</td></tr>
 <tr><td>icon</td><td>Path to your icon</td></tr>
</table>
<h3>Logic</h3>
<table>
 <tr><th>Property</th><th>Description</th></tr>
 <tr><td>name</td><td>The name used by app when managing settings, should be the exact same as the folder name & will be used in Settings functions
</details>