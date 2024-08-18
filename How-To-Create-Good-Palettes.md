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
[17:09:34] Current optimization method failed.                                                                                                 
[17:09:34] Trying new optimization method.                                                                                                    
[17:09:38] Backup optimization succeed.                                                           
```
It looks like our primary optimization failed, but thankfully, our backup optimization saved us. However, the palette we get is far from ideal:

![](https://snipboard.io/LNizyR.jpg)

The accent colors are readable, and we can distinguish between them (well most of them). Despite the fact the palette satisfies both requirements, it is not a good palette.

#### Optimization Explanation

Hitting *backup optimization* or *manual optimization* is a sign that our current PaletteSnap settings are not good. If we take a closer look and recall PaletteSnap's palette generation process, the main culprit behind our primary optimization method failing most of the time is the background color. For a palette to be good, its background color must be sufficiently light or sufficiently dark. In our example, our background color is a varient of gray, but this gray is not light enough or dark enough. This is why our primary optimization method fails, and we get a poor palette from the other optimization methods. To fix this, we have to define a `mode` for our palette. If we still run into a failure for our primary optimization method even we a defined mode, then we simply have to tweak other settings.

This doesn't mean that all results from *backup optimization* are bad. Sometimes, the results from it are actually good. On the other hand, results from *manual optimization* are even worse than results from *backup optimization* and should not be used (unless you want to).

With the above explanation in mind, we try `palsnap gen --mode light`:

![](https://snipboard.io/vNT4UF.jpg)

Here, our primary optimization method worked, but our palette still isn't very good. There is a lack of color variety. We can easily fix this by using any of the color variety flags. Usually, we would try to use `--extra` first, but it doesn't look like it would be enough for our image. Let's try `--mix` and see what we get:

![](https://snipboard.io/jWosvb.jpg)

Much better! Our palette consists of unique colors now. Some people may be happy. Others may be unsatisfied with the lack of orange in our orange. We can either increase the mixing amount or decrease the mixing threshold. Some experiments still lead us to the same issue. In this case, we must use another flag with our `--mix` flag: `--tweak` to get the orange in our color. Let's try it:

![](https://snipboard.io/j8Adgl.jpg)

An improvement. But can we make it more orange if we want to? The answer is yes. Let's increase the chroma with `-cf 0.5`:

![](https://snipboard.io/3nSoAy.jpg)

Perfect! Our orange actually looks like orange! We get a palette that works.

### Conclusion

I hope you find this process helpful and that it showed you how different options under PaletteSnap can yield different palettes. Hopefully, it showed you how to get rid of *backup optimization* and *manual optimization*, which can be quite annoying. Once you find a palette you like, don't forget to cache it!