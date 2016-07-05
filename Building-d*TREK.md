# Introduction
The d\*TREK command line programs are built from the command line using make. Depending on the operating system, there are specific makefiles that should be used; generally these are named _Makefile.$os_, where _$os_ is the name of the operating system (_Makefile.linux_ for Linux, etc).

# Dependencies
d\*TREK depends on the open-source packages PTypes and CBFlib.  These can be obtained from
* PTypes - https://sourceforge.net/projects/ptypes
* CBFlib - http://www.bernstein-plus-sons.com/software/CBF/

The last known versions that could be used when building d\*TREK were PTypes 2.1.1 and CBFlib 0.7.9. 

# Linux
Building the command line programs on Linux is a two step process:

In the DTDISPLAY subdirectory, run the command  
>    `make -f Makefile.linux lib`  

In the DTTREK subdirectory, run the command  
>    `make -f Makefile.linux`  