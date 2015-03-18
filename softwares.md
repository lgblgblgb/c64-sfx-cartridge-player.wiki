# Softwares #

The programs/tools you can find here. Visit [this page](download) for instructions how you can download, compile and use these softwares.


## c64\_play.asm ##

This is the actual player for C64.

## imf2dro.c ##

PC (UNIX) tool: convert [IMF](IMF) file to [DRO](DRO). Purpose: test IMF parsing in C. Later, the C64 player will play [IMF](IMF) files directly without this converter.

## s3m2dro.c ##

PC (UNIX) tool: convert (AdLib) [S3M](S3M) file to [DRO](DRO). Purpose: test S3M parsing in C. Later, the C64 player will play (AdLib) [S3M](S3M) files directly without this converter.

## droplayer.c ##

PC (UNIX) tool using libasound (ALSA): plays [DRO](DRO) files on PC, using the software OPL2 emulation. Used to test quickly the generated [DRO](DRO) files (produced by the converters above) on the PC.