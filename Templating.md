PaletteSnap creates two folders: the config folder and the cache folder. The config folder is determined by the `XDG_CONFIG_HOME` env, and it is `XDG_CONFIG_HOME/palsnap`. For a macOS, this folder should be `~/.config/palsnap/`. In this config folder, there are two things:
- `templating.toml` to define your templates.
- `templates` folder to place you templates.

### templating.toml

An example of `templating.toml` is below:
```
[[sioyek]]
name = "sioyek.config"
alias = "prefs.config"
dir = "/Applications/sioyek.app/Contents/MacOS/"
cmd = ""

[[sketchybar]]
name = "sketchybarrc"
alias = ""
dir = "~/.config/sketchybar/"
cmd = "sketchybar --reload"
```
Explanations:
- `[[<process_name>]]` is the process name of the program. **It is important that the name corresponds to the program's process when opened**. If your program is open, running `pgrep -a <process_name>` should show a numerical ID.
- `name` is the name of the template file. It should include the file name extension and should be located in `~/.config/palsnap/templates` folder.
- `alias` is the name you want the template file to have upon generation.
- `dir` is the directory where the template file will generate in.
- `cmd` is the **refresh command**. Sometimes, you might want to change your colorscheme when some programs are open. PaletteSnap will run this shell command to refresh the program.

If your refresh command needs to use "", escape them with `\"`.

### templates folder
Once you set up the information about the template, you place your template in the `~/.config/palsnap/templates` folder. Variables in the template are represented as words surrounded by `{{` and `}}`. Here is a list of all the variables:
```
{{image}}
{{mode}}
{{fg}}
{{bg}}
{{bg1}}
{{bg2}}
{{bg3}}
{{bg4}}
{{bg5}}
{{black}}
{{red}}
{{orange}}
{{yellow}}
{{green}}
{{blue}}
{{cyan}}
{{magenta}}
{{violet}}
{{white}}
```
The variables are replaced with the corresponding colors in hex. For hex values without #, use something like `{{cyan.digits}}`. 

RGB colors can be represented as
```
{{magenta.r}} {{magenta.g}} {{magenta.b}}
```
Normalized rgb values are
```
{{magenta.nr}} {{magenta.ng}} {{magenta.nb}}
```
HSL values are
```
{{magenta.h}} {{magenta.s}} {{magenta.l}}
```
If you want to lighten/darken a specific color by a percentage, you can do so like this:
```
{{blue.lighten(0.3)}}
{{blue.darken(0.2)}}
# there is also a specific one called modeInverse.
# if your bg is dark, it lightens the color. else, it darkens it
{{blue.modeInverse(0.25)}}
```
Finally, there are two more special variables. `{{image.name}}` is the image name (with extension) instead of the full image path. `{{mode | test1 | test2}}` shows `test1` if the mode is light and `test2` otherwise.
