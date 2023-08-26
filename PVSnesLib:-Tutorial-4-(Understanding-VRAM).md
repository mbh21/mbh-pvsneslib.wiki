# PVSnesLib - Tutorial 4

In this tutorial, we'll look more in-depth at both tileset data and map data and how they are loaded and modified in VRAM.

### An image asset

To understand how VRAM is working, we'll look at another example using the following image. This image is an indexed image with 256 colors.

![tileset01](https://user-images.githubusercontent.com/107952500/231293115-12262eef-f7b2-4074-86e8-cd3849bff3a5.png)

This image is 256px wide by 16px tall. If we are using 8px x 8px tiles, this means our graphic is 32 tiles wide by 2 tiles tall. It is also important to note, that there are only 5 unique tiles in this image. We have the four colored tiles at the beginning of our tileset. The rest of the tiles are all repeats of a plain black tile. 

This is important to know, because when we generate our map file with gfx2snes.exe, by default, it will reduce our tileset to 5 tiles in size. This of course helps save a lot of space in memory. If for some reason, we wanted to include our duplicates, we could use the `-mR!` option when using gfx2snes to generate our tiles.