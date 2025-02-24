Colors are used in many graphics programs.

# Blocks

## Picking a color from a palette
The simplest way to get a color is with the **color picker**. It appears as a white rounded rectangle. When clicked, a palette of colors pops opens, from which one can choose a color.


![Image](https://github.com/user-attachments/assets/d7e44a1d-1e41-4dde-86b3-bef76c7a8837)


## Creating a color from red, green, and blue components
The **color with** block allows one to specify the desired percent of red, green, and blue. The example below builds a color with the maximum amounts of red and blue and no green (making purple):


![Image](https://github.com/user-attachments/assets/79a7d12b-9935-4f0b-8f44-27e29d2391e9)


Note that we use a range from 0 to 255 (inclusive) for each component.

## Creating Colors Using Sliders
This block allows users to select colors using sliders. By adjusting the sliders, users can mix and create their desired **color**. Each slider controls the values of red (R), green (G), and blue (B), while the button on the right allows users to adjust the **brightness** (lightness) of the selected color.


![Image](https://github.com/user-attachments/assets/8b2f813d-68d2-4302-afc7-002071a3f00d)


Changes made to the sliders are applied immediately, and the selected color is dynamically updated in the R, G, and B display areas.


## Generating a random color
The **random color** block generates a random color each time it is called.


![Image](https://github.com/user-attachments/assets/c4cded21-d4f8-42fa-8264-0141d91c413c)


Specifically, each of the red, green, and blue components is a number from 0 to 255 (inclusive), with equal likelihood.


# Technical details
In block components, colors are represented by text in the form "rr,gg,bb", where "rr", "gg", and "bb" stand for red, green, and blue values (0 - 255) respectively. Generally, this format is not visible to the user, but it can be seen by running the program below.
Block Composer colors are represented as text of the form "rr,gg,bb" where "rr", "gg", and "bb" represent the red, green, and blue components, respectively, in the range 0 to 255. 
Generally, this format is not visible to the user, but it is exposed by the following program:


![Image](https://github.com/user-attachments/assets/94333d95-8029-4292-8441-b3d3161bc29d)


which prints `"255,255,255"`.

Note that blending light is different from blending pigments. Blending red, green, and blue light in equal ratios yields white light, while blending red, green, and blue paint yields a muddy color.