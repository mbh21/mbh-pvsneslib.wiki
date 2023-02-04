# PVSnesLib - Tutorial 2

## The Seven Modes

There are seven modes in available to be used for SNES games. Currently PVSnesLib does not handle Modes 5 or 6.

The most common mode is Mode 1. Mode 1 allows the following:

* 1, 2, or 3 backgrounds (You do not have to use all 3)
* Backgrounds 1 and 2 allow you to use up to 16 colors for each tile
* Background 3 allows you to use up to 4 colors for each tile
* In general, palettes are broken up into 16 rows of 16 colors.
* The first 8 rows (0-7) in your palette can be used for tiles in backgrounds 1 and 2.
* The second 8 rows (8-15) in your palette are used for your sprites.
* When using background 3, you use palettes of 4 colors. This typically means you are breaking row 0 into 4 parts. Each of which can be used for its own tile.
* The first color in each palette row is the transparent color.
* You want to set set the transparent color to a color that you will not use in tiles that use that palette. A common color to use for transparency is magenta (#ff00ff).
* If the transparent color is used in any upper layer graphics, you will see the lower layer graphics through the transparent areas.
* If the transparent color is used in the lower layer, and no upper layer graphics hide it, the lowest layer will end up being the color used as the transparency (so in the above example, you would see the magenta color show up).

1. aoua
1. aoeueo
1. oueu