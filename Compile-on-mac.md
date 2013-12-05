---
[Having trouble compiling on Mac?](https://github.com/secure411dotorg/mal4s/wiki/Mac-Compile-Troubleshooting)
***
######Already have mal4s and want to re-compile latest version?

`brew remove --force mal4s && brew install -v --env=std --fresh mal4s`
***

####First time compile on Mac

Be sure xcode is installed and update it.

Install the xcode command line tools. ( Much easier than searching for this option in xcode GUI, just initiate the install from Terminal like this: `xcode-select --install` )

Get [brew](http://brew.sh) . They tell the truth, it was incredibly easy to install:

`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"`

After brew finishes installing issue `brew doctor` and `brew update`.  Brew is based on git, and update will clone the Formulas.

```
brew install sdl
brew install sdl_image
brew install boost
```

`vi /usr/local/Library/Formula/mal4s.rb` type `i` for insert and paste the contents of box below then `ZZ` save.
```
require 'formula'

class Mal4s < Formula

    version '0.1'

    url 'https://github.com/secure411dotorg/mal4sCore.git'
    url 'https://github.com/secure411dotorg/mal4s.git'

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
  depends_on 'sdl_mixer'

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
brew install -v --env=std --fresh mal4s
```

We are working to simplify this install process and work out all the kinks, but those are the steps we took to create our successful compile of mal4s on Mac.