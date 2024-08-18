To generate a palette from an image, the simplest way to do so is
```
palsnap gen <image_path>
```
But that is not very interesting. PaletteSnap's biggest strength is its flexibility. Using its options, you can make changes to your palette to get what you want. To understand these options, you must first understand how PaletteSnap works.

### Overview
PaletteSnap's process can be summarized as the following steps:
1. Pick a background color via KMeans clustering. Use it to determine the palette mode (light/dark) if not given.
2. From the background color and image, pick a foreground color.
3. Based on the accent colors defined in `palsnap.toml`, find the accent colors red, blue, etc. based on the image. It does this by picking the 10,000 most similar colors from the image to the accent color. After that, it applies KMedoids clustering to get the "best" color that matches the accent color.
4. Perform color variety options if given.
5. Finally, adjust the lightness of the colors in CIELab color space to ensure readability. This is done using optimization algorithms.

Based on this process, there are some options you can define to influence it:
- `--skip` lets PaletteSnap to only generate the palette. It does not perform templating or refresh programs. Useful for [[Previewing]].
- `--mode` defines the palette mode. It states whether the chosen background color should be `light` or `dark`. If it is not given, PaletteSnap will pick the most dominant color in the image as the background color and find the mode from it.
- `--dominant` is used when the **`--mode` is defined**. It defines the number of colors to choose from with KMeans clustering. Then, the background color is determined by the lightest/darkest of these colors. A larger value means a darker background color or a lighter one.
- `--sample` defines the number of similar colors to pick for step 3. It is **not** recommended to make the number too large. Otherwise, your computer may crash. This is because KMedoids clustering is computationally expensive.
- `--iterations` or `-i` defines the maximum number of iterations for each optimization algorithm.
- `--weight` is used for the final step when the lightnesses of the colors are adjusted. Some outputs may result in different colors having the same lightness. A higher weight increases the chances of unique lightness values for the final colors.
- `--cache` allows you to cache the palette. See [[Caching]] for more details.

### Varieties
Unlike other color palette generators, PaletteSnap has something called **color varieties**, which are useful for increasing the variety of your color palette. There are three variety types
- `--extra` uses color harmonies to introduce extra colors for the generator to pick from.
- `--mix` mixes the chosen colors with the original accent colors.
- `--tweak` tweaks the hue and chroma of the chosen colors to further increase their likeness toward the original accent colors. It performs this in Oklch color space.
Note that these varieties are *not* mutually exclusive. You can even use all three in your palette generation!

#### Mix Settings
For the `--mix` option, PaletteSnap mixes the chosen colors with a certain percentage of the original accent colors (`mixAmount`) until the color distance between the mixed color and the original accent color is within a certain distance (`mixThreshold`).
- `--mixAmount` or `-ma` defines the amount to mix with.
- `--mixThreshold` or `-mt` defines the threshold distance to stop mixing.

#### Tweak Settings
- `--hueThreshold` defines the distance threshold for the hue. If the chosen color's hue is greater than the original color's hue, then the chosen color's hue must be modified.
- `--hueFactor` states what factor of the original accent's hue the chosen color's hue be.
- `--chromaThreshold` is the threshold for the chroma. Unlike the thresholds for mixing and hue, it is **not** based on distance. But rather, it is based on the ratio between the original accent's chroma and the chosen color's chroma.
- `--chromaFactor` states what factor of the original accent's chroma the chosen color's chroma should be.

With these settings, you should be able to get the palette you want! Readable, usable, and based on your image. If you keep running into *manual optimization* or struggle to get a good palette, I highly recommend you take a look at [[How To Create Good Palettes]].