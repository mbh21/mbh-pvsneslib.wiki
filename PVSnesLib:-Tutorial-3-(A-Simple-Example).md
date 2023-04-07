
***
# PVSnesLib - Tutorial 3

## The Examples

When you install PVSnesLib on your system, a snes-examples folder is included. You should go through all these examples to get a good idea of how they work. When you look at the examples, be to sure to:

* Understand the purpose of each file in the project
* Understand how the resources are being included in the `data.asm` file
* Understand how the Makefile is compiling the resources and .c files
* Understand how the resources defined in the data.asm file are linked in your .c files
* Understand how the C code works in the .c file

If you go through each of the examples with these 5 things in mind, you will be able to grasp the concepts a lot easier as we move along. You may not grasp everything right away, but do your best. The more you learn the more will sink in. These tutorials will also help you to gain better understanding of how the entire system works.

## A simple example

We will be looking at the `Mode1` tutorial located in `snes-examples\graphics\Backgrounds\Mode1`.

## The data.asm file

This file is written in assembly language. It loads resources into memory and assigns labels to those memory locations. The resources are usually graphics or audio files.

Most of the snes-examples use `data.asm` as the file name. However, you can use any file name as long as it has a .asm extension. When you run the make command, it actually looks through your project and compiles all .c and all .asm files together regardless of their file name. This means that if you have a larger project, you may want to use multiple .asm files in order to make it easier for you to keep track of things in your project. This is known as modularization. You may also want one .asm file for graphics and another .asm file for audio. The choice is yours.

In the data.asm file, our code looks like this:

```
.include "hdr.asm"

.section ".rodata1" superfree

patterns:
.incbin "pvsneslib.pic"
patterns_end:

.ends

.section ".rodata2" superfree
map:
.incbin "pvsneslib.map"
map_end:

palette:
.incbin "pvsneslib.pal"
palette_end:

.ends
```
In this code, the first line includes the hdr.asm file which is header information for how the ROM file is created. Unless you are doing something advanced, you will typically not need to change anything in the hdr.asm file.

Then you have two sections defined. Each section begins with a `.section` and ends with a `.ends` (ends = end section). The sections are chunks of memory locations. Each memory chunk can only hold a certain amount of data, so we cannot put too much into each section. You may give each section any name you want. Here we call the two sections `.rodata1` and `.rodata2`. 

We then load three resources into the memory: `pvsneslib.pic`, `pvsneslib.map`, and `pvsneslib.pal`. The `.incbin` command (as it's name suggests) includes (loads into memory) a binary file.

These are the names of the files that will be generated when running gfx2snes tool (as specified in the Makefile). So, they are first generated with gfx2snes, and then loaded in memory with the data.asm file.

Lines that end with a colon (:) are labels. We are referencing the current memory location. We usually want a label that marks the beginning of our resources. This label points to the first byte of our resource. Labels marking the beginning of a memory location in the code above include: `patterns`, `map`, and `palette`. Like section names, label names can be whatever you want them to be.

Sometimes, we may also want a label marking the memory location at the end of our resource. Depending on what you are doing, you do not always need to access the last byte, so may choose not to define a label at the end. Again, you can name labels whatever you want them to be called, but placing a `_end` as part of the name will help you identify them easier. In the above example, labels marking the end of your data include: `patterns_end`, `map_end`, and `palette_end`.


<!--
## Your tileset

Your tileset is an image of the tiles that you use
-->