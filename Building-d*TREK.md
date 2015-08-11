# Introduction
The d\*TREK command line programs are built from the command line using make. Depending on the operating system, there are specific makefiles that should be used; generally these are named _Makefile.$os_, where _$os_ is the name of the operating system (_Makefile.linux_ for Linux, etc).

# Linux
Building the command line programs on Linux is a two step process:

In the DTDISPLAY subdirectory, run the command  
>    `make -f Makefile.linux lib`  

In the DTTREK subdirectory, run the command  
>    `make -f Makefile.linux`  