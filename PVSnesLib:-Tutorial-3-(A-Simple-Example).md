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


<!--
## Your tileset

Your tileset is an image of the tiles that you use
-->