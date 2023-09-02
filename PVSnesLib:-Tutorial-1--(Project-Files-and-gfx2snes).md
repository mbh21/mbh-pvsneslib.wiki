# PVSnesLib - Tutorial 1
## Before Beginning
Before beginning it is assumed you already have installed PVSnesLib and know how to compile and use the sample games in snes-examples.

## The files
The following files will be typically found in your project:

* Makefile - this is the file that determines how the various components of your project get compiled
* main.c - this is your main c file
* other.c - other c files that your project will link to
* other.h - header files. Each function should be declared in your .h file. If you do not declare the functions in your .h files, unexpected glitches may pop up. 

    For example: assume you have a function in other.c to `void myfunc(u8 mynum, char *mystring){ .... }` and call it from main.c like this: `myfunc(1, "Hello World!");`. You will encounter a problem if you do not have this function defined in your .h file. This is because by default C numbers are ints of 16bits. Passing the value 1 into your function will cause mystring to get overwritten by this extra data because a 16 bit number will not fit into an 8bit u8 int.

* data.asm - The data file that contains your resources. This includes graphics, palettes, and maps. Labels should be added to this file so that you can properly make reference to these entities.
* header.asm - The header file
* myfile.pic - This is your optimized tileset
* myfile.pal - This is your palette data
* myfile.map - This is your map data. It is in `vhopppcc cccccccc` format where `ppp` represents the palette number and `cc cccccccc` represents the tile index.
* mygame.sym - This is the symbol table. It helps to convert human readable labels to their proper address in memory.
* mygame.sfc - This is the ROM of your game. After you compile your project this is what you get. This is the only file you need to be able to use your finished game. The other files are not important. Of course, you still need to keep your .c, .h, data.asm, and Makefile files to make changes to your game. Having a good backup strategy in place is important.

## Gfx2Snes

gfx2snes is a tool that is used to handle the graphics in your game. This tool can be used to create the .pic, .pal, and .map files as shown above. Depending on the options you use, not all of these files will be created.

gfx2snes is located in the tools directory. You can run the command manually with different options at the command prompt. However, usually, you want to place the commands in your Makefile to simplify your build routine.

### Options

To see what all the different options are you can open a command prompt to the `tools\gfx2snes` directory and run the `gfx2snes` command. You will notice that most of the options are divided into three groups:

* Options that start with a `g` relate to the .pic graphics file that contains your tileset.
* Options that start with an `m` relate to the .map file that contains your map tile references
* Options that start with a `p` relate to the .pal file that contains your palette information for your tiles

Let's look at a few of the more useful options:

* -glz - compresses your tileset using the lz77 compression algorithm. This helps to reduce the size of your ROM. Later on, when you want to copy your tileset to VRAM you will want to use `LzssDecodeVram` instead of `dmaCopyVram`. Of course, you'll still use `dmaCopyVram` for storing your map data in VRAM.
* -gs# - indicates the size of the tiles. Map tiles can be either 8px or 16px in size. Sprites can be 8px, 16px, 32px, or 64px in size.
* -m - indicates that a .map file will be created
* -m! - means that you do not want to create a .map file
* -mp - sets the high priority bit for every tile referenced in the .map file. In other words, it sets third bit in `vhopppcc cccccccc` to a 1.
* -mn - sets an offset for the image. If you have multiple tilesets that you are using on the same background, then you need to set an offset on some of them. Without an offset, your .map file will start the index of each tileset at 0. So, if you have 32 tiles in your first tileset, you may want to set the offset of your second tileset to 32 by specifying `-mn32`.
* -mR! - No tile reduction. By default, if there are duplicate tiles, the duplicates will be removed to save space in memory. However, there are times that you may want to keep the duplicate tiles. For example, if you have the letter "O" and the number "0", they might both look the same. To be able to properly convert text to tiles based on the ASCII value of the text, it is much easier to keep the whole alphabet of tiles, even if there are a few duplicates.
* -pc# - The number of colors to use for each tile. Can be either 4, 16, 128, 256. This number will depend on both the Mode and the background that you are using.
* -po# - The number of colors to output in the file.
* -pe# - The palette entry to add to the map tiles. This actually puts the palette number in the .map file. So if you specify `-pe3`, it will specify `011` in the `ppp` bits of `vhopppcc cccccccc`. Remember, that the palette number starts at 0. So specifying a palette value of 3 actually is the 4th palette entry.
* -fpng - specifies that you are using a .png file rather than a .bmp file for your original source image.

### Gfx2Snes at the command prompt
To run gfx2snes at the command prompt you might use a command like this (depending on your directory structure):

`C:\snesdev\tools\gfx2snes\gfx2snes.exe -gs8 -pc16 -po16 -pe4 -fpng -n mytiles.png

### Gfx2Snes in your Makefile
A similar command as above specified in your Makefile might look something like this:

mytiles.pic: mytiles.png<br />
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;$(GFXCONV) -gs8 -pc16 -po16 -pe4 -fpng -n $&lt;

## More about the Makefile

