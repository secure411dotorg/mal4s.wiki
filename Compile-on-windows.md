***
===

[Mal4s Windows Installer - Automatic File Type Association](Current-Windows-Install)

***

####This page needs a complete, tested walk through

FIXME document how we compiled on Windows

If you have the required libraries and compiler and know how to do it on Windows, clone our repo for the additional features.

Contributions to a walk through for Windows compiling would be appreciated.

[Git for Windows](http://git-scm.com/download/win)

[Winzip](http://www.winzip.com/win/en/index.htm)

##Compilers and tools:

[Python](http://www.python.org/downloads/) Get the latest stable version (2.7.6 Presently)

[MINGW/MSYS](http://sourceforge.net/projects/mingw/files/latest/download) It allows the use of unix commands in a Windows shell.  It is not the same as a Linux environment, but takes the Windows command prompt closer to POSIX environment.  From the basic setup, install everything.

The recommended IDE can be downloaded from [Code Blocks project](http://www.codeblocks.org/downloads/26#windows).  [Version 13.12 direct](http://sourceforge.net/projects/codeblocks/files/Binaries/13.12/Windows/codeblocks-13.12-setup.exe/download)  Do not get the version with MinGW bundled.  The IDE only version will be able to search for MinGW after installation.

Add the compiler and tools to the path.  This is done from the system properties->Advanced system settings->Environment Variables in the system variables section.`C:\MinGW\bin;C:\MinGW\msys\1.0\bin`.  Adding those two paths to the end of the PATH variable should make compiling much easier.  Adding msys tools to the path is optional will allow the use of many of the unix tools from the Windows shell as well.  It is my preference to add it to the path, but it is not a must.



###Libraries

[Boost Libraries](http://www.boost.org/users/history/version_1_55_0.html)  Place a copy of the boost directory in C:\Libraries\include and extract the whole archive into C:\Boost.  Build Boost Jam first, then build boost.
```
cd c:\boost
bootstrap.bat gcc
b2 --prefix="C:\Program Files (x86)\CodeBlocks\MinGW" toolset=gcc variant=debug,release link=static,shared threading=multi install

#FIXME Need working instructions for installing boost libraries
```

[SDL2 - Development Library for mingw](http://www.libsdl.org/download-2.0.php) Extract the include, bin, and lib directories from i686-w62-mingw32 to `C:\Program Files (x86)\CodeBlocks\MinGW\`.

[SDL2_image - Development Library for mingw](https://www.libsdl.org/projects/SDL_image/)  Extract the include, bin, and lib directories from i686-w62-mingw32 to `C:\Program Files (x86)\CodeBlocks\MinGW\`.

[SDL2_mixer - Development Library for mingw](https://www.libsdl.org/projects/SDL_mixer/)  Extract the include, bin, and lib directories from i686-w62-mingw32 to `C:\Program Files (x86)\CodeBlocks\MinGW\`.


[PCRE - Developer Files and Binary](http://gnuwin32.sourceforge.net/packages/pcre.htm)  From the developer files archive, extract lib and include directories into `C:\Program Files (x86)\CodeBlocks\MinGW\`.  Only the dll files will be needed from the binary archive, place them in `C:\Program Files (x86)\CodeBlocks\MinGW\bin`.

[Freetype2 Binary](http://sourceforge.net/projects/gnuwin32/files/freetype/2.3.5-1/freetype-2.3.5-1-bin.zip/download)  Place the dll from bin in C:\Libraries\bin, and extract lib and include to `C:\Program Files (x86)\CodeBlocks\MinGW\`.

[GLM header only library](http://sourceforge.net/projects/ogl-math/files/glm-0.9.5.2/glm-0.9.5.2.zip/download) Open the archive and place the whole glm subdirectory (glm under glm) in `C:\Program Files (x86)\CodeBlocks\MinGW\include` 

[GLEW](http://sourceforge.net/projects/glew/files/glew/1.10.0/glew-1.10.0-win32.zip/download)  Extract the bin, include, and lib directories to `C:\Program Files (x86)\CodeBlocks\MinGW\`
