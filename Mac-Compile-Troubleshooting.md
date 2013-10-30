---
####OSX Maverick
After installing Maverick, you need to update xcode via the app store.  After updating xcode, the command line tools need to be installed again, which currently is missing from the GUI, so you can install them by typing `xcode-select --install` at the terminal.

Any dependency for the build that was compiled before the update to Maverick may need to be rebuilt.  This can be done by typing `brew remove --force FORMULA` and then `brew install --fresh FORMULA`, such as `brew remove --force gmp4` and `brew install --fresh gmp4`.  Then you can try again on the formula that failed to brew, in our case gcc48.  Note, you are trying to fix an incompatibility between libc++ and libstdc++.  Maverick uses libc++ as the default while Moutain Lion uses libstdc++.  Read the failure carefully as you will need to determine which dependency is using libstdc++ and recompile that.  Note that libc++/libstdc++ are so similar to a human reading it that we can get it backwards very easily.

####Removing all dependencies and starting over
If there were old versions of the dependencies for Mal4s still hanging around, it could cause the build to fail.  So this is how we can remove all the dependencies and start over.

```
#brew remove to remove the installed packages.  Brew will not remove anything that is not in the Cellar
brew remove --force autoconf automake boost cloog018 ecj freetype gcc48 glew glm gmp4 isl011 jpeg \
libmpc08 libpng libtool mpfr2 pcre pkg-config sdl sdl_image sdl_mixer mal4s

#The packages are also in the cache
cd /Library/Caches/Homebrew/
rm -rf autoconf* automake* boost* cloog018* ecj* freetype* gcc48* glew* glm* gmp4* isl011* jpeg* \
libmpc08* libpng* libtool* mpfr2* pcre* pkg-config* sdl* mal4s*
```

You should now be able to try again with the compiling [instructions for Mac](https://github.com/secure411dotorg/OpenGL-Malicious-Host-Finder/wiki/Compile-on-Mac).