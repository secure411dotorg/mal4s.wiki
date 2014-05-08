***
UPDATE: SDL2 bug in Ubuntu 14.04 LTS causes build failure.  Use SDL1.2 while the bug is being fixed.

***
Tested with Ubuntu 12.04
***

sudo may be required for the `sudo make install` step

```
sudo apt-get update # Update package lists

sudo apt-get install git build-essential libtool libsdl1.2-dev libsdl-image1.2-dev libpcre3-dev \
libfreetype6-dev libglew-dev libglm-dev libboost-filesystem-dev libtinyxml-dev libsdl-mixer1.2-dev

sudo mkdir -p /opt/mal4s; sudo chown `whoami` /opt/mal4s

cd /opt

git clone https://github.com/secure411dotorg/mal4s.git

cd /opt/mal4s
./autogen.sh
./configure
make
make install
```

####Test that it works:

To check that the program is installed, type in your terminal window:

`mal4s`

and press the enter key. You should see a black window with colored moving objects. 


***
**NEXT** - [Quick Start](Quick-Start) ( [minimum configuration](Configuration-Hub), [importing data](Import-data-hub), [cheat sheet](mal4s-Cheat-Sheet) )
***


####How to Update

```
git pull
make&&make install
```

sudo may be required for the `sudo make install` step

***

The above guide was simplified from:

https://github.com/secure411dotorg/OpenGL-Malicious-Host-Finder/wiki/How-to-Install

https://github.com/secure411dotorg/OpenGL-Malicious-Host-Finder/wiki/Cpp-Compiler

The above URLs contain more detail in case you need it.