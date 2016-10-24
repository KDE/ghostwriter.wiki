# Text is Huge and Pixelated

If you are seeing overly large and pixelated text in Qt5 applications under GTK+ desktop environment, such as Gnome 3, then you may be experiencing issue [#137](https://github.com/wereturtle/ghostwriter/issues/137).

The solution for this problem is to add the following line to your ~/.profile file.

    export QT_AUTO_SCREEN_SCALE_FACTOR=0.8

If ~/.profile does not exist, then create it.  Reboot after saving your changes.

# The Native File Dialog Is Not Used

Under a GTK+ desktop environment such as Gnome or Cinnamon, sometimes the Qt file dialog is displayed when browsing for a file to open, instead of the native file dialog.  This is particularly happening under the Ubuntu 16.04 / Linux Mint 18, due to a missing package called libqt5libqgtk2 not having been included as a dependency for Qt5.  To force Qt5 applications to use the native file dialog in Ubuntu and other Ubuntu-based distros, simply open a terminal and install the libqt5libqgtk2 package as follows:

    sudo apt-get install libqt5libqgtk2


