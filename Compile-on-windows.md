***
===

##Recommended installation instructions
Instructions are written for Mozilla Firefox, other browsers will be slightly different.
###Download Mal4s

[Mal4s Windows Installer - Automatic File Type Association](Current-Windows-Install)

[Mal4s Zip Download - No installer - Follow instructions below](https://service.dissectcyber.com/mal4s/Mal4s-1.2.1.zip)

Save it in Downloads.

###[Verify the md5 checksum](Verify-Windows-zip-file-MD5) (optional)

###Install Mal4s from Zip file

Open the start menu and click Computer.  Double click Downloads.  Double click Mal4s-1.2.1.zip.  Then Drag and drop Mal4s to `Local Drive (C:)`

![](DragNDrop.png)

Double click, Local Drive (C:) and then double click Mal4s.  Then double click mal4s.  It may open a security dialogue.  If so, un-check the box `Always ask before opening file` then click Run.  It should load load the demonstration file automatically.

![](DisableSecurityWarning.png)

![](TestMal4s.png)

####Associate .mal4s files

Open the data folder under `C:\Mal4s\` and double click on `sample--newns.mal4s`, then click Select a program from a list of installed programs and OK.

![](SelectProgram.png)

Click browse.  Double click Local Drive (C:) and Mal4s, then select mal4s.exe and click Open and OK.  It should once again load the demonstration file.

![](Associate.png)

####Open a .mal4s file from Firefox

FIXME Link to file needed here.

It should ask if you want to open the file or save it.  You can check the box `Do this automatically for files like this from now on.` to make Firefox open .mal4s files when you click on their links.

![](FirefoxOpenWith.png)

===
***

####This page needs a complete, tested walk through

FIXME document how we compiled on Windows

If you have the required libraries and compiler and know how to do it on Windows, clone our repo for the additional features.

Contributions to a walk through for Windows compiling would be appreciated.

[Git for Windows](http://git-scm.com/download/win)

[Winzip](http://www.winzip.com/win/en/index.htm)

###Libraries

[Boost Libraries](http://www.boost.org/users/history/version_1_55_0.html)

[SDL2 - Development Library for mingw](http://www.libsdl.org/download-2.0.php)

[SDL2_image - Development Library for mingw](https://www.libsdl.org/projects/SDL_image/)

[SDL2_mixer - Development Library for mingw](https://www.libsdl.org/projects/SDL_mixer/)

[zlib - compiled dll](http://www.zlib.net/) Also contains headers.

[PCRE - Developer Files and Binary](http://gnuwin32.sourceforge.net/packages/pcre.htm)

[Freetype2 Binary](http://sourceforge.net/projects/gnuwin32/files/freetype/2.3.5-1/freetype-2.3.5-1-bin.zip/download)

[GLM header only library](http://sourceforge.net/projects/ogl-math/files/glm-0.9.5.2/glm-0.9.5.2.zip/download)



##Windows C++ compiler

The recommended IDE can be downloaded from [Code Blocks project](http://www.codeblocks.org/downloads/26#windows).