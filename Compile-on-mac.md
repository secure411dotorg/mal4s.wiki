---
[Having trouble compiling on Mac?](https://github.com/secure411dotorg/OpenGL-Malicious-Host-Finder/wiki/Mac-Compile-Troubleshooting)
___

Get [brew](http://brew.sh) . Seriously they tell the truth, it was incredibly easy to install:

`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"`

After brew finishes installing issue `brew doctor` and `brew update`.  Brew is based on git, and update will clone the Formulas.

This build of mal4s uses some C++11 code that requires a newer version of GCC (we used 4.8).  This will install gcc 4.8:

```
brew tap homebrew/versions
brew install gcc48 --enable-all-languages #Should take a while
```
There are a few dependencies for mal4s that do not build well with `--cc=gcc-4.8` so we must build them first.  And boost breaks the build if installed as a bottle, so we will need to build that too before using the Formula for mal4s.

```
brew install sdl
brew install sdl_image
brew install boost --HEAD --cc=gcc-4.8
```

`vi /usr/local/Library/Formula/mal4s.rb` type `i` for insert and paste the contents of box below then `ZZ` save.
```
require 'formula'

class Mal4s < Formula

    url 'https://github.com/secure411dotorg/mal4sCore.git'
    url 'https://github.com/secure411dotorg/OpenGL-Malicious-Host-Finder.git'

    depends_on :automake
    depends_on :libtool

  depends_on :x11 if MacOS::X11.installed?
  depends_on :freetype

  depends_on 'pkg-config' => :build
  depends_on 'glm' => :build

  depends_on 'boost'
  depends_on 'glew'
  depends_on 'jpeg'
  depends_on 'pcre'
  depends_on 'sdl'
  depends_on 'sdl_image'
  depends_on 'sdl_image'

  def install
    # For non-/usr/local installs
    ENV.append "CXXFLAGS", "-I#{HOMEBREW_PREFIX}/include"
    system "autoreconf -f -i"

    system "./configure", "--disable-dependency-tracking",
                          "--prefix=#{prefix}",
                          "--without-x"
    system "make install"
  end
end
```

Now we are ready to install mal4s.

```
brew install --cc=gcc-4.8 mal4s
```

We are working to simplify this install process and work out all the kinks, but those are the steps we took to create our successful compile of mal4s on Mac.