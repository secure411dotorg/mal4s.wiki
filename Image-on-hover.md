####Quick Start:

Add to your main config file such as mal4s-local.conf:

```
host-image-dir=/path/example/your.png
host-image-position=upper-right
host-image-max-size=250px
```

Add to your text config file such as newns.conf:

```
host-image-field=b8
```
where b8 is the field could be n3 or any other field name for which a matching image file exists in the host-image-dir location. If the field contains "mx-flag" then the image name could be mx-flag.png, mx-flag.jpg, or mx-flag.jpeg.

---

####Details about Image on Hover

There is a new feature available in version 1.2.5 allowing the user to display an image in addition to the hover text when hovering over a host.

The images will not be displayed unless the directory is specified with `--host-image-dir DIR` or in the main config file `host-image-dir=DIR`

The field the name of the image is selected from is configurable.  The field may be specified at the command line with `--host-image-field FIELD` or in the text config file with `host-image-field=FIELD`.  The command line argument will override the config file.

```
[text]
host-image-field=plotter-image
#host-image-field=plotter
#host-image-field=host
#host-image-field=n1
#host-image-field=b4
#host-image-field=tld
```
The position and max size are also configurable at the command line or in the main config file.  The hover text position is also adjustable, and will automatically change the default position of the image.

The image name in the mals file must be the file name without the extension.  Supported extensions are .png, .jpg, and .jpeg.
```
hover-position=mouse
#hover-position=upper-right
#hover-position=lower-left
#hover-position=upper-left
#hover-position=lower-right
host-image-position=upper-right
#host-image-position=lower-left
#host-image-position=upper-left
#host-image-position=lower-right
```

Size may be specified in pixels or in percent of width or height (idependently).  When one value is specified, the value applies to both widht and height.  x or X are used to separate width and height.  Values may be specified in the main config file or on the command line.
```
#Percent of display width and height
host-image-max-size=25%
#100x100 pixels
#host-image-max-size=100
#120 pixels wide by 15% height
#host-image-max-size=120x15%
```

####Tips on combining text hover and image hover settings:

If you specify the hover-position (text that shows when hovering over an orb) to the same position as the host-image-position, Mal4s will shift the host-image-position to a non-conflicting location.

If you set a position in the text config and override it at the command line, then the hover-position will again do automatic positioning.  To avoid that, you would also want to specify host-image-position at the command line.
