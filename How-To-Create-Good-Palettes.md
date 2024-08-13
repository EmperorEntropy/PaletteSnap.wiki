This page assumes you've read [[Palette Generation]] beforehand. If you haven't already, do this first.

This page will walk you through how to make a good palette. Hopefully, you will find it to be useful. For demonstration purposes, we will use actual images to showcase PaletteSnap's capabilities.

**Note:** Although violet is part of the palette, it isn't used, so we will disregard its color.


### Image One

![](https://snipboard.io/Or0VG5.jpg)

We notice that this image has a wide range of colors. It is colorful, and the lighting isn't too extreme. It is bright in the middle but darker around it. Based on the color diversity in the image, it isn't unreasonable to guess that generating a palette with no options would give us a good result.

Indeed, if we run `palsnap gen` without any of the options, we obtain the following palette:

![](https://snipboard.io/coy9lb.jpg)

The accent colors are good and distinct, and the palette is readable. This is an example of an image that works with no options needed! Generally, your first step should be to generate a palette without any options and evaluate the result.

### Image Two

![](https://snipboard.io/AogQTG.jpg)

Unlike the first image, this image has much less color variety. Its lightness is not also as clear. If we run `palsnap gen`, we notice that we get the following output:
```
[19:19:24] Optimizing palette colors for good contrast.                                                                                        
[19:19:41] Current optimization method failed.                                                                                                 
[19:19:41] Trying new optimization method.
[19:19:41] Backup optimization failed.                                                                                                         
[19:19:41] Manual optimization process started.                                                                                               
[19:19:41] Palette results from manual operation will not be as good as automatic optimization.                                               
[19:19:41] Please adjust your settings to prevent manual optimization.                                                                        
[19:19:41] Defining the mode of your image usually prevents manual optimization.                                                              
```
When you sometimes generate a palette with PaletteSnap, you may run into *manual optimization*, which is not ideal. The palette works, but it isn't the best and might not be usable. Usually, this happens when your background `--mode` is `auto`. To fix this, we can let the background be `light`. If you get *manual optimization* with a defined mode, then you will have to tink with the option values.

With this in mind, we try `palsnap gen --mode light`:

![](https://snipboard.io/vNT4UF.jpg)

Here, we don't get *manual optimization*, but our palette isn't very good. There is a lack of color variety. We can easily fix this by using any of the color variety flags. We try `--extra` first, but we get another *manual optimization* fail. We can either adjust `--dominant` or try another color variety flag. Since we want more variety, let's try doing `palsnap gen --mode light --mix`:

![](https://snipboard.io/jWosvb.jpg)

Much better! Our palette consists of unique colors now. Some people may be happy. Others may be unsatisfied with the lack of orange in our orange. We can either increase the mixing amount or decrease the mixing threshold. Some experiments still lead us to the same issue. In this case, we must use another flag with our `--mix` flag: `--tweak` to get the orange in our color. Let's try it:
```
[19:19:24] Optimizing palette colors for good contrast.                                                                                        
[19:19:41] Current optimization method failed.                                                                                                 
[19:19:41] Trying new optimization method.
[19:19:41] Backup optimization failed.                                                                                                         
[19:19:41] Manual optimization process started.                                                                                               
[19:19:41] Palette results from manual operation will not be as good as automatic optimization.                                               
[19:19:41] Please adjust your settings to prevent manual optimization.                                                                        
[19:19:41] Defining the mode of your image usually prevents manual optimization.                                                              
```
We get *manual optimization* again, which is not ideal. This tells us that the default values aren't the best. We can experiment with `mix` and `tweak` values, or we can recall that *manual optimization* usually happens due to a "bad" background color. 

Let's increase the lightness of our background with `--dominant` and adjust the color's chroma since its hue isn't that far from the actual orange hue. We run `palsnap gen --mode light --dominant 7 --mix --tweak -cf 0.75` and get

![](https://snipboard.io/UBFAp4.jpg)

Perfect! Our orange actually looks like orange! We get a palette that works.

Our background image is quite bright and very close to the standard white color. If you are picky, you can keep tweaking settings and see if you get what you want. Of course, we could have used `tweak` without doing any color mixing:

![](https://snipboard.io/I9RNr8.jpg)

This also looks quite good.

### Conclusion

I hope you find this process helpful and that it showed you how different options under PaletteSnap can yield different palettes. Hopefully, it showed you how to get rid of *manual optimization*, which can be quite annoying. Once you find a palette you like, don't forget to cache it!