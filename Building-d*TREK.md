# Introduction
The d\*TREK suite of programs are built from the command line using make. Depending on the operating system, there are specific makefiles that should be used; generally these are named _Makefile.$os_, where _$os_ is the name of the operating system (_Makefile.linux_ for Linux, etc).

# Dependencies
d\*TREK depends on the open-source packages PTypes and CBFlib.  These can be obtained from
* PTypes - https://sourceforge.net/projects/ptypes
* CBFlib - http://www.bernstein-plus-sons.com/software/CBF/

The last known versions that could be used when building d\*TREK were PTypes 2.1.1 and CBFlib 0.7.9. 

Additionally, the programs that provide a graphical user interface (dtdisplay and dtprocess) also depend on OpenMotif. This can be obtained from
* OpenMotif - http://www.opengroup.org/openmotif/

The last known version that could be used when building d\*TREK was OpenMotif 2.1.

# Building the suite of programs

## Automated build

For your convenience when building on Linux or OS X, a shell script (_makeall.sh_) and master makefile (_Makefile_) are available in the top-level directory. These will make a clean build of all of the command line programs and user interface programs (dtdisplay and dtprocess). Before using these scripts, you will need to edit the master makefile and specify the location of main directory for OpenMotif, PTypes and CBFlib by editing the values of the **MOTIFHOME**, **PTYPESHOME** and **CBFHOME** variables, respectively (immediately following the copyright notice).  The programs will be placed in either the _bin_linux_ (Linux) or _bin_darwin11_ (OS X) directories.  Note that the X resource files for dtdisplay and dtprocess will not be copied into the bin directory, but will remain in the _DTDISPLAY_ and _DTPROCESS_ subdirectories.

To run the script, use the command
>   `sh makeall.sh 2>&1 | tee makeall.log`

This will run the build, placing the diagnostic output in the file _makeall.log_.

## Manual build

If you want to manually build the suite, you should reconsider using the automated build script. If you really insist on manually building the suite using the individual makefiles, you will need to first edit them to define the **MOTIFHOME**, **PTYPESHOME** and **CBFHOME** variables as described above. You will also need to define the **OSTYPE** variable, and the **CC** variable so that it points to the g++ compiler. You will need to build the libraries first, and then build the command line programs and user interface programs.

### Linux
Building the programs on Linux is a multi-step process:

In the DTDISPLAY subdirectory, run the command  
>    `make -f Makefile.linux lib`  

In the DTDEV subdirectory, run the command  
>    `make -f Makefile.linux lib`  

In the DTTREK subdirectory, run the command
>    `make -f Makefile.linux lib`  

To build the command line programs, in the DTTREK subdirectory, run the command 
>   `make -f Makefile.linux`

To build dtdisplay, in the DTDISPLAY subdirectory, run the command 
>   `make -f Makefile.linux`

To build dtprocess, in the DTPROCESS subdirectory, run the command
>   `make -f Makefile.linux`

### OS X
Building the programs on OS X is a multi-step process:

In the DTDISPLAY subdirectory, run the command  
>    `make -f Makefile.osx lib`  

In the DTDEV subdirectory, run the command  
>    `make -f Makefile.osx lib`  

In the DTTREK subdirectory, run the command
>    `make -f Makefile.osx lib`  

To build the command line programs, in the DTTREK subdirectory, run the command 
>   `make -f Makefile.osx`

To build dtdisplay, in the DTDISPLAY subdirectory, run the command 
>   `make -f Makefile.osx`

To build dtprocess, in the DTPROCESS subdirectory, run the command
>   `make -f Makefile.osx`

Note that on OS X, the dtdisplay and dtprocess executables will be named _dtdisplay.exe_ and _dtprocess.exe_. This is done to avoid overwriting the X resource files (_Dtdisplay_ and _Dtprocess_, respectively).
