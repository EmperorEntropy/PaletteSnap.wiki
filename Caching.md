Unlike most color palette generators, PaletteSnap's caching is done manually instead of automatically. The reason behind this design choice was to reduce clutter and allow users to experiment with options before deciding on a palette for their images. 

All cached palettes are found in the palsnap's cache folder (located at the `XDG_CACHE_HOME/palsnap`). Note that in this folder, there is a file called `palette.toml`. **Do not remove or modify it.** As a consequence of this, none of your cached palettes can have the name "palette."

Below are all the caching commands:
```
palsnap cache set <name>
palsnap cache remove <name1> <name2> ...
palsnap cache load <name>
palsnap cache random
palsnap cache clear
palsnap cache list
palsnap cache rename <oldName> <newName>
palsnap cache check
```
- `set` caches the *most recent generated palette* with the given name. 
- `remove` removes the cached palettes given names. You can pass more than one name.
- `load` loads the cached palette. Templating and program refreshing are done for you.
- `random` picks one of the cached palettes to load randomly.
- `clear` removes *all* of the cached palettes.
- `list` lists all of the cached palettes and counts them for you.
- `rename` renames a cached palette.
- `check` checks all the palette and returns those with invalid PaletteSnap templating variables.

As mentioned in [[Palette Generation]], you can cache palettes with the `--cache` option for the `gen` command instead of using `cache set`. A benefit of using `cache set` is that you can generate the palette and preview it first before deciding to cache it.