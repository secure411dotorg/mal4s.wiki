####This page needs a complete, tested walk-through

Get [brew](http://brew.sh) . Seriously they tell the truth, it was incredibly easy to install:

`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"`

This makes installing everything that is needed quite easy, as proven by the fact that it installs gource cleanly, ie `brew install gource`  (That works perfectly for me but won't have the new features we have added.)

However we are still working on perfecting our mal4s.rb formula for brew. That means we have tried creating one and still trying to understand all the ins and outs. 

Some users (including me!) have successfully installed older versions of gource using macports, however brew seems to be dramatically easier and more dependable for new versions of gource which mal4s is based on.

If you have the required libraries and a c++ compiler:

 - clone our repo

 - sudo ./autogen.sh

 - sudo ./configure

 - make&&make install

The executable for Malicious Host Finder is presently still named gource.