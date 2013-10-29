---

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