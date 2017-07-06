You may have noticed that *ghostwriter* and other Qt applications do not render fonts consistently across different platforms.  This is especially apparent under Windows, where font rendering is done using the native GDI engine.  If your eyes prefer Linux's FreeType engine, you can launch *ghostwriter* from the Command Prompt as follows:

    > cd <location of your ghostwriter.exe installation>
    > ./ghostwriter.exe -platform windows:fontengine=freetype

You an also make it a permanent shortcut for the launcher shortcut by adding this parameter at the end of the shortcut path.
To do so under Windows 7, right click on the launcher icon while holding the `Shift` key, select Properties from the popup menu, and add `-platform windows:fontengine=freetype` at the end of the Target text field.

Note that with FreeType rendering, bold text may render as regular text, depending on the Font.  You may have to change fonts until you find one for which FreeType will render bold text correctly.