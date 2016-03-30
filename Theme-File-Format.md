# Introduction

Sometimes there are themes from another application that you might want to convert to ghostwriter's theme format.  In such a case a script to convert between formats is ideal.  This page is meant to facilitate such a use case by documenting the ghostwriter theme file format.  ghostwriter themes are stored as simple .cfg files, in the same format as a Windows .ini file.

# File Location

Theme files must be kept in a folder of their own inside the themes folder.  The themes folder is located in one of the following locations, based on your OS:

* Windows: C:\Users\<your_user_name>\AppData\Roaming\ghostwriter\themes
* Windows portable mode: <your_ghostwriter_portable_folder>\data\themes
* Linux: /home/<your_user_name>/.config/ghostwriter/themes
* Mac OS X: ~/Library/Application Support/ghostwriter/themes

# Naming

A theme is named by ghostwriter as the directory its configuration is in. So, if your create a directory called "Foo" and put a valid `theme.cfg` file inside it, ghostwriter will add a "Foo" theme to its theme menu.  Any associated background image is also included in this folder.

# Theme Contents

Each theme comprises the following sections:

## [Background]

Sets the basic window area. Valid settings are:

* `color` - the background color
* `imageAspect` - the method of handling the image
* `imageUrl` - the image file name (if any).

Note that the `imageUrl` should point to a file located within the theme's folder, alongside the `theme.cfg` file.

Valid `imageAspect` integer values are as follows:

* 0 - None (specifies not to use a background image;  use when there is no imageUrl)
* 1 - Tile (tiles the image)
* 2 - Center (centers the image)
* 3 - Stretch (stretches the image)
* 4 - Scale (scales the image)
* 5 - Zoom (zooms in on the image)

Example with tiled image:
~~~~~~~~~~
  [Background]  
  color=#cccccc  
  imageAspect=1  
  imageUrl=file.jpg  
~~~~~~~~~

Example with no background image:
~~~~~~~~~~
  [Background]  
  color=#cccccc  
  imageAspect=0  
~~~~~~~~~

## [Editor]

Sets the text editing area. Valid settings are:

* `aspect` - whether the editor is stretched to fill the window or centered
* `corners` - whether the editor has rounded or square corners (relevant only when aspect is centered)
* `backgroundColor` - editor background color
* `backgroundOpacity` - opacity of the editor (0-255)
* `spellingErrorColor` - spelling error color

Valid `aspect` integer values are as follows:

* 0 - Stretch (stretch the editor to fill the window)
* 1 - Center (center the editor)

Valid `corners` integer values are as follows:

* 0 - Rounded (make the editor corners rounded)
* 1 - Square (make the editor corners square)

Example:
~~~~~~~~~~~
  aspect=0
  backgroundColor=#ccc2af
  backgroundOpacity=0
  corners=0
  spellingErrorColor=#ff1000
~~~~~~~~~~~
  
## [HUD]

Sets the appearance for the floating Heads Up Display (HUD) sub-windows (for example, the Outline and Cheat-Sheet).  Valid settings are:

* `backgroundColor` - HUD background color
* `foregroundColor` - HUD foreground color

Example:
~~~~~~~~~
  backgroundColor=#ccc2af
  foregroundColor=#311c1c
~~~~~~~~~~  

## [Markdown]

Sets the appearance of the text itself, within the editor area. The three obvious values are the main text color, the link color and the markup color (which is used to indicate spans recognized by ghostwriter as markdown codes).  Valid settings are:

* `defaultTextColor` - main editor text color
* `linkColor` - link (URL) color; also affects cursor color
* `markupColor` - general markup color for Markdown

Example:
~~~~~~~~~~
defaultTextColor=#4b2d19
linkColor=#221093
markupColor=#cd142b
~~~~~~~~~

----

Written by [José Geraldo Gouvêa (jggouvea)](https://github.com/jggouvea) with editing by [wereturtle](https://github.com/wereturtle).