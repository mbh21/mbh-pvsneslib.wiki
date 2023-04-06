# PVSnesLib - Tutorial 2

## The Eight Modes

There are eight modes available to be used for SNES games (Mode 0 - Mode 7). Currently PVSnesLib does not handle Modes 5 or 6. The most common mode is Mode 1.

## Mode 1

The most common mode is Mode 1. Mode 1 allows the following:

1. You can use up to 3 background layers (You do not have to use all 3)
1. Backgrounds 1 and 2 allow you to use up to 16 colors for each tile. It is a common misconception that each background layer only supports up to 16 colors. But, in reality, each tile on that layer supports 16 colors.
1. Background 3 allows you to use up to 4 colors for each tile
1. In general, palettes are broken up into 16 rows of 16 colors.
1. The first 8 rows (0-7) in your palette can be used for tiles in backgrounds 1 and 2.
1. The second 8 rows (8-15) in your palette are used for your sprites.
1. When using background 3, you use palettes of 4 colors. This typically means you are breaking row 0 into 4 parts. Each of which can be used for its own tile.
1. The first color in each palette row is the transparent color.
1. You want to set set the transparent color to a color that you will not use in tiles that use that palette. A common color to use for transparency is magenta (#ff00ff).
1. If the transparent color is used in any upper layer graphics, you will see the lower layer graphics through the transparent areas.
1. If the transparent color is used in the lower layer, and no upper layer graphics hide it, the lowest layer will end up being the color used as the transparency (so in the above example, you would see the magenta color show up).
1. Since you have 8 palette rows for tiles and up to 16 colors per row, you end up with a maximum of 128 colors on the screen to be used by your backgrounds. An additional 128 colors would be available for sprites. If you subtract the transparent color (first color) of each row, you end up with 120 useable colors for your background and 120 colors for sprites.
1. When you use color math you can actually get thousands of colors on the screen by making use of different transparency and combination effects. However, this takes a lot of understanding and is beyond the scope of these tutorials.

## Setting Mode 1 in PVSnesLib

To set Mode 1, you simply invoke the following command in your .c file:

`setMode(BG_MODE1, 0);`

The whole game does not need to use the same mode. If you want to switch to a different mode for a different part of the game you can do that.

When issuing the above command, the priority of layers is as follows:

* Sprites with priority 3
* BG1 tiles with priority 1
* BG2 tiles with priority 1
* Sprites with priority 2
* BG1 tiles with priority 0
* BG2 tiles with priority 0
* Sprites with priority 1
* BG3 tiles with priority 1
* Sprites with priority 0
* BG3 tiles with priority 0

Note, that we can set priority of different sprites and different tiles. When dealing with tiles, the priority bit can either be 0 or 1. This is the `o` (third bit) as specified in `vhopppcc cccccccc`.

The ones higher up in the list are closer to the front of the tv screen, and therefore can block what is behind. You will notice that any tiles on BG1 with a priority bit of 1, will be in front of all other tiles. BG3 tiles without the priority bit set will be behind all the other tiles. In this case BG3 might be used for a distant background layer.

## Setting Mode 1 in PVSnesLib (with BG3 High Priority)

There is a special case where you can set BG3 to have a special high priority. This is achieved by using the following command:

`setMode(BG_MODE1, BG3_MODE1_PRORITY_HIGH);`

When issuing this command, the priority of layers is as follows:

* BG3 tiles with priority 1
* Sprites with priority 3
* BG1 tiles with priority 1
* BG2 tiles with priority 1
* Sprites with priority 2
* BG1 tiles with priority 0
* BG2 tiles with priority 0
* Sprites with priority 1
* Sprites with priority 0
* BG3 tiles with priority 0

You will notice that the only difference between this list and the previous one is where `BG3 tiles with priority 1` appears. In this case it is the highest up. That means that when using the `BG3_MODE1_PRORITY_HIGH` option, any tiles on BG3 3 that have the priority bit set to 1 will appear in front of anything else. This is useful when using an onscreen HUD that needs to always be shown on top of everything else. 

When using this option, you probably also want to use `-mp` option when using gfx2snes to convert your HUD tileset.