# Definitions
I realize I've come this far without too much discussion of technical terms and definitions. But maybe it's time for some definitions so we can all be on the same page in the following discussions.

---

> **Color Model**  
> A generic name for a way of representing and encoding color. Most images we commonly interact with are encoded with an RGB color model. HSV is another color model you may have used, which represents hue, saturation, and value, instead of red green and blue intensities.

---

> **Colorspace**  
> A map describing how color can is represented. Attributes:
>  - **Whitepoint** - coordinate of the neutral point, or achromatic axis. The color of white.
>  - **Primaries or Gamut** - coordinates for the red, green, and blue primaries. The colors of each tristimulus.
>  - **Transfer function** - The shape of the curve used to encode values in the colorspace.  

---

> **Chromaticity**  
> A coordinate on a 2-dimensional chromaticity diagram. Represents the "hue" and "saturation" of a color, without the luminance of the color. The CIE 1931 system of colorimetry is commonly used to this day. 

> **Chromaticity Diagram**  
> ![Chromaticity Diagram](images/chromaticity_diagram.png)  
> A plot of chromaticities. Above you can see the horseshoe shape of the spectral locus (the outer boundary of the human visual system), with a few different gamuts plotted: Rec.709, Rec.2020, and Arri Wide Gamut. You can also see the [Planckian Locus](https://en.wikipedia.org/wiki/Planckian_locus), and the little cross is the [D65 whitepoint](https://en.wikipedia.org/wiki/Illuminant_D65).
---

So we talked a bit about scene-referred and display-referred colorspaces. A scene-linear colorspace used by a camera manufacturer might use a linear transfer function (obviously), a custom set of primaries optimized for the camera's sensor, and a D65 whitepoint. This would define a colorspace. There might also be a log encoded version. This would be a slightly modified version of the colorspace with a logarithmic transfer function instead of a linear one.

## Gamut Volume

Chromaticity diagrams like the one above are over-used. So many introductory color science videos start with "Colorspace! Here's a chromaticity diagram". I think starting with this is confusing, and of limited use because it only shows a part of what's going on: the chromaticities. We also care about the intensity values and 3-dimensionality of the pixels. So we'll also use our familiar little display gamut volume cube plot. Here with it's top on.  
![RGB Cube: top on](images/plot_rgb-cube_top-on.png)  

And here with its top off, so we can get a better view.
![RGB Cube: top off](images/plot_rgb-cube_top-off.png)  

> "That's disgusting. What is this, a European beach??"  
>   -- Angry Reader

If we plot a simple gradient of varying intensity from 0 to 1, with equal values in red, green, and blue, we can see what is called the **Achromatic Axis**. This is the vertical line in the colorspace where the tristimulus values are equal to each other: r=g=b.    
![RGB Cube: Achromatic Axis](images/plot_rgb-cube_achromatic.png)  

In the above topless cube, we can see primary colors (red, green, blue) form the lower corners, and the secondary colors (cyan, magenta, yellow) form the upper corners. If we add color into our gradient in these six directions, maybe something like this:
![RGB Cube: Achromatic Axis to Full Chroma image](images/plot_rgb-cube_achromatic-to-full_image.gif)  

We get a line going straight down from the peak achromatic whitepoint down to the individual corners mentioned above.
![RGB Cube: Achromatic Axis to Full Chroma](images/plot_rgb-cube_achromatic-to-full.gif)  

At the **achromatic axis**, there is no color information. At any of the faces of the cube, this is the **gamut boundary**.

We can think of **chroma** as the distance from the achromatic axis. We can think of **hue** as the angle of the stimulus relative to the achromatic axis.  
![RGB Cube: Hue Rotation](images/plot_rgb-cube_hue-rotate.gif)  

> [**Nuke Script**](nuke/plot_rgb-cube-gamut-volume.nk)  
> Here's the nuke script used to generate these plots if you want to play.