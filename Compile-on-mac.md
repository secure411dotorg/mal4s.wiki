---
[Having trouble compiling on Mac?](https://github.com/secure411dotorg/mal4s/wiki/Mac-Compile-Troubleshooting)

####UPDATE: The Formula we submitted to Homebrew was approved.  You can now remove the Tap with `brew untap zlightning/mal4s` if you were using our temporary Tap.

***
######Already have mal4s and want to re-compile latest version?

We are about to get approved into the brew repo so you'll want to remove your existing install, then remove the old Formula:

`brew remove --force mal4s` 

`rm  /usr/local/Library/Formula/mal4s.rb`

`brew update&&brew doctor`

***

####First time compile on Mac

Have your Mac OS at Mavericks or beyond. (For older than Mavericks, see [this](Mac-Compile-Troubleshooting).)

Be sure xcode is installed and update it.

Install the xcode command line tools. ( Much easier than searching for this option in xcode GUI, just initiate the install from Terminal like this: `xcode-select --install` )

Get [brew](http://brew.sh) . We found brew incredibly easy to install:

`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"`

After brew finishes installing issue `brew doctor` and `brew update`.  Brew is based on git, and update will clone the Formulas.

####Everybody:

```
brew install -v --fresh mal4s
```

####Get the HEAD (most recent, frequently changing) version:
Instead of the above brew install command substitute this one:
```
brew install -v --fresh mal4s --HEAD
```
Note that this development version may change often.

***
**NEXT** - [Quick Start](Quick-Start) ( [minimum configuration](Configuration-Hub), [importing data](Import-data-hub), [cheat sheet](mal4s-Cheat-Sheet) )
***