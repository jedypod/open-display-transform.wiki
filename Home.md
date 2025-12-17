# Open Display Transform Wiki

On this wiki you will find a collection of tool documentation and nerdy ramblings about display transforms and tertiary subjects. I think explaining is important. I'll do my best to simplify and distill things down as much as possible, but I will assume some foundational knowledge of digital color topics.

# Display Transforms

- **[An Introduction](doc-introduction)**  
  High-level introduction to what this project is all about.
- **[OpenDRT Quick-Start](doc-quickstart)**  
  How to install OpenDRT in Nuke and Resolve, and some description of the parameters.

# Look Transforms
- stay tuned...

# Technical

- **[Image States](tech_image-states)**  
  How an image gets from a scene to your display.
- **[Gamut Volume](tech_gamut-volume)**  
  Dimensionality of a gamut volume.
- **[RGB Tonemap](tech_rgb-tonemap)**  
  All about per-channel display transforms. How they work and what effects they have on the look and behavior of images.
- **[Tonescale](tech_tonescale)**  
  How to compress scene-referred intensity down into the more limited display-referred output range. Using a norm to preserve color.
- **[Chroma](tech_chroma)**  (in progress)  
  Compressing chroma in order to preserve tonality and get the most out of our limited display device.
- **[Whitepoint](tech_whitepoint)**  (in progress)  
  Technical whitepoint vs. creative whitepoint. filmlight link, chromaticity of peak, could be anything
- **[High Dynamic Range](tech_hdr)**  (in progress)  
  What is HDR and how does the render transform change for these types of displays?

## Support Materials

- **[Footage](support_footage)**  
  A collection of sources for scene-linear source footage.

## Educational Resources

- [Cinematic Color - From your Monitor to the Big Screen](https://www.imageworks.com/sites/default/files/2023-10/Cinematic-Color-imageworks-library-cinematic_color_0.pdf)