####Needs further testing.  This did not work from a clean install.  Something is missing.
---

Get [brew](http://brew.sh) . Seriously they tell the truth, it was incredibly easy to install:

`ruby -e "$(curl -fsSL https://raw.github.com/mxcl/homebrew/go)"`

After brew finishes installing issue `brew doctor` and `brew update`.  Brew is based on git, and update will clone the Formulas.

This build of mal4s uses some C++11 code that requires a newer version of GCC (we used 4.8).  This will install gcc 4.8:

```
brew tap homebrew/versions
brew install gcc48  #Should take a while
```

It is very likely that gcc exists in /usr/bin already, and will be the older version, so the next step is moving that file and linking in the new one.

```
cd /usr/bin

sudo -s # Enter super user
mv gcc gcc-old
ln -s /usr/local/Cellar/gcc48/4.8.2/bin/gcc-4.8 gcc

cp /etc/paths /etc/paths.bak

vi /etc/paths # we need to move /usr/local/bin to the first line
# move down to the line /usr/local/bin and type dd (delete line)
# Then move to the top, and type uppercase P (the capital P is paste before)
# Uppercase ZZ saves the file

exit # exit super user
exit # exit terminal
```

The next time you open your terminal, the paths will be in the new order.  Now we need the brew formula.  We are working on getting the formula up to par to include in with the rest of the brew formulas, but for now we have to create our own.

`vi /usr/local/Library/Formula/mal4s.rb` type `i` for insert and paste the contents of box below then `ZZ` save.
```
require 'formula'

class Mal4s < Formula

    url 'https://github.com/acaudwell/Core.git'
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

  def install
    # For non-/usr/local installs
    ENV.append "CXXFLAGS", "-I#{HOMEBREW_PREFIX}/include"
    ENV['HOMEBREW_CC'] = 'gcc'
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