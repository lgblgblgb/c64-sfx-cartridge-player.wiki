# Download - Compilation - Usage #

Currently you must download the source and compile it yourself.

# Details #

## Getting the source ##

You can check out [the SVN repository](http://code.google.com/p/c64-sfx-cartridge-player/source/checkout), or you can try to [browse it](http://code.google.com/p/c64-sfx-cartridge-player/source/browse/#svn%2Ftrunk), if using SVN is "alien" for you (only the source of the player: http://c64-sfx-cartridge-player.googlecode.com/svn/trunk/c64_play.asm).

## Softwares for the compilation ##

Note: I use Linux (but I guess, any UNIX like system is OK). If you have Windows, I can't help you, as I never had any Windows, I can't tell you how to install/compile things using Windows.

You must have [CA65](cc65.md) installed, I use that as the assembler.
Also you need to have installed [VICE](VICE.md) emulator to test the result but also to build disk image, since [VICE](VICE.md)'s c1541 tool is used. In addition you need GNU make and gcc (with the basic libc6 development libraries). Gcc is needed as imf2dro.c is a command line based tool to convert [IMF](IMF.md) files into [DRO](DRO.md) format. GNU make is needed as even the C64 source compilation is expressed by Makefile (however you can compile the source without it too, see the comments in the source of the player).

## Compilation and usage ##

You should read the assembly source file [c64\_play.asm](http://code.google.com/p/c64-sfx-cartridge-player/source/browse/trunk/c64_play.asm), it contains tons of comments at the beginning including these information.

Note: you need a [DRO](DRO.md) file to use the player, it's not the part of the source repository!

If everything works, you should see/hear something [like this](demo.md).