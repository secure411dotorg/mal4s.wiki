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

##Compilers:

[Python](http://www.python.org/downloads/) Get the latest stable version (2.7.6 Presently)

The recommended IDE can be downloaded from [Code Blocks project](http://www.codeblocks.org/downloads/26#windows).  Optionally you can install the IDE with mingw32 or you can get mingw32 here FIXME

Add the compiler tools to the path.  This is done from the system properties->Advanced system settings->Environment Variables in the system variables section.  If you downloaded Code::Blocks with MinGW then the path is likely: `C:\Program Files (x86)\CodeBlocks\MinGW\bin` if not, it is more likely `C:\MinGW\bin`.


###Libraries

[Boost Jam](http://sourceforge.net/projects/boost/files/boost-jam/3.1.18/boost-jam-3.1.18.zip/download)  This is required to build boost.  Open a command prompt in the directory you extract it to, and type `build.bat gcc`  Note that the compiler must be in the path.  It will create an executable in bin.ntx86.  Move it to the MinGW\bin directory or use the full path when executing bjam.exe.

[Boost Libraries](http://www.boost.org/users/history/version_1_55_0.html)  Place a copy of the boost directory in C:\Libraries\include and extract the whole archive into C:\Boost.  Build Boost Jam first, then build boost.
```
cd c:\boost
bootstrap.bat gcc
b2 --prefix="C:\Program Files (x86)\CodeBlocks\MinGW" toolset=gcc variant=debug,release link=static,shared threading=multi install
```

[SDL2 - Development Library for mingw](http://www.libsdl.org/download-2.0.php) Extract the include, bin, and lib directories from i686-w62-mingw32 to `C:\Program Files (x86)\CodeBlocks\MinGW\`.

[SDL2_image - Development Library for mingw](https://www.libsdl.org/projects/SDL_image/)  Extract the include, bin, and lib directories from i686-w62-mingw32 to `C:\Program Files (x86)\CodeBlocks\MinGW\`.

[SDL2_mixer - Development Library for mingw](https://www.libsdl.org/projects/SDL_mixer/)  Extract the include, bin, and lib directories from i686-w62-mingw32 to `C:\Program Files (x86)\CodeBlocks\MinGW\`.


[PCRE - Developer Files and Binary](http://gnuwin32.sourceforge.net/packages/pcre.htm)  From the developer files archive, extract lib and include directories into `C:\Program Files (x86)\CodeBlocks\MinGW\`.  Only the dll files will be needed from the binary archive, place them in `C:\Program Files (x86)\CodeBlocks\MinGW\bin`.

[Freetype2 Binary](http://sourceforge.net/projects/gnuwin32/files/freetype/2.3.5-1/freetype-2.3.5-1-bin.zip/download)  Place the dll from bin in C:\Libraries\bin, and extract lib and include to `C:\Program Files (x86)\CodeBlocks\MinGW\`.

[GLM header only library](http://sourceforge.net/projects/ogl-math/files/glm-0.9.5.2/glm-0.9.5.2.zip/download) Open the archive and place the whole glm subdirectory (glm under glm) in `C:\Program Files (x86)\CodeBlocks\MinGW\include` 

[GLEW](http://sourceforge.net/projects/glew/files/glew/1.10.0/glew-1.10.0-win32.zip/download)  Extract the bin, include, and lib directories to `C:\Program Files (x86)\CodeBlocks\MinGW\`
