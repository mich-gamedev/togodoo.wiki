## Setup
You'll generally want a folder outside of the project to store all your mod files, this will make more sense later

## File System
a mod's file system generally looks like this;
```
mod_name/
├─ info.cfg
└─ index.pck
```
info.cfg is all the mod's metadata, see Mod info below.
index.pck will be created later, and it holds all your project files from godot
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
this is what you should also format your mod's `info.cfg` as in it's folder, each property is explained below.
> [!IMPORTANT]
>Currently display/changelog, display/web_icon, and links/ are not used, but may be at a later time.
<details open>
<summary>Setting info</summary>
<h3>display</h3>
<pre>
display_name : the name shown in the mod manager, should be properly capitalized with spaces i.e. `My Cool Mod`
description  : info about the mod's purpose and usage, does support BBCode formatting.
version      : shown beside the name in the mod manager, mostly arbitrary.
author       : your name :]
icon         : a path to your icon
</pre>
<h3>logic</h3>
<pre>
name         : the name your mod will be given inside the Settings class.
</details>