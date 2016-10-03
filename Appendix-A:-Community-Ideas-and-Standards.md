This page shall serve as a way of indicating potential ideas for common standards across community-driven mods.

# Module Type Names
So that it's easier for mission makers, please include the type names of any and all modules that your mod bundle includes in the description of your mod bundle on Steam Workshop (or any other outlets you are distributing to).

# Making PDF Manuals
So far, the best way to make PDF manuals for modules is to create an HTML version first (using the example HTML page in the ktanemodkit), then doing a **Print to PDF** inside of [Chrome](www.google.co.uk/chrome). Print to a **US Letter** page size.

# Component SVG Icons
To ensure that the manual page you make follows the same ilk of manual pages from the vanilla modules, you should be providing a black-and-white or monochromatic SVG (or line-art) image of your module. You can use software such as [Illustrator](http://www.adobe.com/uk/products/illustrator.html) to edit an existing SVG file, or if you're looking for a free open-source alternative, you could try [Inkscape](https://inkscape.org/en/).

# Harder Modules
A small standard has started to appear with regards to modules that surpass the difficulty level of the average module.

## Theming
Currently, harder modules have the same backing texture, but use the [Mobile Diffuse Tint Shader](https://github.com/keeptalkinggame/ktanemodkit/blob/master/Assets/Examples/Assets/Shaders/KT_Mobile-Diffuse-tint.shader) with a tint value of `[R=1.0f, G=0.1f, B=0.1f, A=1.0f]`, to give the module backing a red hue.