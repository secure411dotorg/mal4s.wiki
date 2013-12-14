---
[Having trouble compiling on Mac?](https://github.com/secure411dotorg/mal4s/wiki/Mac-Compile-Troubleshooting)
***
######Already have mal4s and want to re-compile latest version?

`brew remove --force mal4s && brew install -v --env=std --fresh mal4s --HEAD`
***

####First time compile on Mac

Be sure xcode is installed and update it.

Install the xcode command line tools. ( Much easier than searching for this option in xcode GUI, just initiate the install from Terminal like this: `xcode-select --install` )

Get [brew](http://brew.sh) . They tell the truth, it was incredibly easy to install:

`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"`

After brew finishes installing issue `brew doctor` and `brew update`.  Brew is based on git, and update will clone the Formulas.

####UPDATE: We have submitted a formula to homebrew.  While we are waiting for them to accept our pull request, we have a tap set up to make it easier.


Try this first (in case they pull in our formula before I can update this wiki).
```
brew install -v --env=std --fresh mal4s
```
Then, if that fails to find the formula:
```
brew tap ZLigtning/mal4s
brew install -v --env=std --fresh mal4s
```
###Get the most recent version instead of version 1.0.0
Instead of the above brew install command substitute this one:
```
brew install -v --env=std --fresh mal4s --HEAD
```
Note that this development version may change often.