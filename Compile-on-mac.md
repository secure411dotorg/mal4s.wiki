---

####Prepare your Mac

Have your [Mac OS at Mavericks](http://www.apple.com/osx/) or beyond. (For older than Mavericks, see [this](Mac-Compile-Troubleshooting).)

Be sure [xcode is installed and update it](https://developer.apple.com/xcode/).

Start Xcode and agree to all the agreements.

Install the xcode command line tools. ( Much easier than searching for this option in xcode GUI, just initiate the install from Terminal like this: `xcode-select --install` ) If you get an error [try the Separate Download method explained here](http://stackoverflow.com/questions/9329243/xcode-4-4-and-later-install-command-line-tools/9329325#9329325).

####Get [brew](http://brew.sh):

`ruby -e "$(curl -fsSL https://raw.github.com/Homebrew/homebrew/go/install)"`

After brew finishes installing issue `brew doctor` and `brew update`.

```
brew update

brew doctor
```

####Verify that you can successfully build sdl2:

`brew -v install sdl2`

If successful, continue, otherwise [go here](https://github.com/secure411dotorg/mal4s/wiki/Mac-Compile-Troubleshooting#error-about-sdl2) and get sdl2 installed from a bottle first.

####Install Mal4s:

```
brew install -v mal4s
```

####To get the latest development version:

Instead of the above brew install command substitute this one:

```
brew install -v --fresh mal4s --HEAD
```

####To remove and reinstall mal4s:

```
brew remove --force mal4s;brew install -v --fresh mal4s --HEAD
```

***
**NEXT** - [Quick Start](Quick-Start) ( [minimum configuration](Configuration-Hub), [importing data](Import-data-hub), [cheat sheet](mal4s-Cheat-Sheet) )
***

[Having trouble compiling on Mac?](https://github.com/secure411dotorg/mal4s/wiki/Mac-Compile-Troubleshooting)

Early beta users [click here for how to remove early beta versions](Mac-remove-early-beta)

***