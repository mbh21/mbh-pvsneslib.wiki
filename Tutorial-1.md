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
