---
### Install a suitable compiler

First you must install a suitable c++ compiler.  Instructions for Ubuntu Linux (tested on 12.04 LTS) are [here.](https://github.com/secure411dotorg/OpenGL-Malicious-Host-Finder/wiki/Cpp-Compiler)

### Clone the repository

There are a few ways to clone the repository.  Here I will be using `git clone`.  The other option is to download the zip archive of the repository.  You must have git installed to use `git clone`.

#####Installing git

```bash
sudo apt-get update   # You can skip this step if you have done it recently
sudo apt-get install git
```

#####Cloning the repository

```bash
sudo -s   # Super user access is needed to create a new directory in /opt
cd /opt
# git clone would make it's own directory, but if you make
# it first and change ownership to yourself you no longer need super user access.
mkdir OpenGL-Malicious-Host-Finder
chown ubuntu OpenGL-Malicious-Host-Finder    # Replace ubuntu with your user name
chgrp ubuntu OpenGL-Malicious-Host-Finder    # Replace ubuntu with your user name again
exit  # exit super user
cd /opt   # If you decided to use the zip archive clone, you would skip everything below,
# and expand the zip file into that directory now.

# This doesn't require ssh keys on your github account
git clone https://github.com/secure411dotorg/OpenGL-Malicious-Host-Finder.git

# Alternative clone URL using SSH instead.  This does not require a passphrase
# if your github ssh key doesn't have one.
git clone git@github.com:secure411dotorg/OpenGL-Malicious-Host-Finder.git
```

###Building from source

```bash
cd /opt/OpenGL-Malicious-Host-Finder
./autogen.sh
./configure
make
make install
```

That should be all you need to produce the executable file.