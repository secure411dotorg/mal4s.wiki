---

There is a new feature available in version 1.2.5 allowing the user to display an image in addition to the hover text when hovering over a host.

The images will not be displayed unless the directory is specified with `--host-image-dir DIR` or in the main config `host-image-dir=DIR`

The field the name of the image is selected from is configurable.  The field may be specified at the command line with `--host-image-field FIELD` or in the text config with `host-image-field=FIELD`.  The command line argument will override the config file.

```
[text]
host-image-field=plotter-image
#host-image-field=plotter
#host-image-field=host
#host-image-field=n1
#host-image-field=b4
#host-image-field=tld
```
The position and max size are also configurable at the command line or in the main config.  The hover text position is also adjustable, and will automatically change the default position of the image.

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

Size may be specified in pixels or in percent of width or height (idependently).  When one value is specified, the value applies to both widht and height.  x or X are used to separate width and height.  Values may be specified in the config or on the command line.
```
#Percent of display width and height
host-image-max-size=25%
#100x100 pixels
#host-image-max-size=100
#120 pixels wide by 15% height
#host-image-max-size=120x15%
```