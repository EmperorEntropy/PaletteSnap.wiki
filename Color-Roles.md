Compared to other color palette generators, one of PaletteSnap's biggest strengths is assigned color roles. Most other generators give `color0` as their output, which is not helpful. PaletteSnap does not do this. It gives you `red`, `green`, etc. instead, which all of having meaning.

### Accent customization
Let's say you want to introduce a new color `crimson` or you don't like how bright the defined accent `magenta` is. You can add or modify any of the accent colors with the `palsnap.toml` file located in `XDG_CONFIG_HOME/palsnap`. By default, it contains
```
black = "#000000"
red = "#ff0000"
orange = "#ffa500"
yellow = "#ffff00"
green = "#008000"
blue = "#0000ff"
cyan = "#00ffff"
magenta = "#ff00ff"
violet = "#7f00ff"
white = "#ffffff"
```
When you make changes to it, be sure to adhere to the same formatting.

### Color roles
Because PaletteSnap's output palette consists of colors like `green` and `yellow`, you can virtually use any pre-assigned color role standard or syntax highlighting guide. No more guessing what `color13` does anymore. You know that error messages should use `red` and warnings should be `yellow`. Some examples of palettes with clear standards are listed below:
- [Everforest](https://github.com/sainnhe/everforest/blob/master/palette.md)
- [Dracula](https://spec.draculatheme.com/)

If you find more, please share them!