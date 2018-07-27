The following checklist is to be used to briefly regression test the GUI before releasing with a new Qt version or Markdown processor version.  Performance testing with Flatpak should also be done with the indicated portions of this checklist.

# Theme Checklist

When: New Qt version

Do with at least one HUD open.

- [ ] Change to built-in theme.
- [ ] Change to custom theme.
- [ ] Create new theme.
	- [ ] With background image.
	- [ ] No background image + editor stretched
- [ ] Modify existing theme with background image:
	- [ ] Set Stretch + editor stretched
	- [ ] Set Center + editor stretched
	- [ ] Set Zoom + editor centered
	- [ ] Set Tile + editor stretched
- [ ] Rename theme.
- [ ] Delete theme.
- [ ] Verify text cursor is still present and blinking.

# Auto Save

When: New Qt version

- [ ] Check Auto save in Preferences
- [ ] Create new test file (save with name)
- [ ] Type something in editor, wait 30 seconds. **DO NOT** press `Ctrl+S` to manually save.
- [ ] Run `cat` on file contents from terminal
- [ ] Verify `cat` output matches what is shown in editor.

# Manual Save + Backup

When: New Qt version

- [ ] Disable Auto save in Preferences
- [ ] Enable "Backup file on save"
- [ ] Create new test file (save with name), or use one from auto save test
- [ ] In terminal window, remove with `rm` command any preexisting .backup file for current file.
- [ ] Type something in editor.
- [ ] Click on File->Save
- [ ] Run `cat` on file contents from terminal
- [ ] Verify `cat` output matches what is shown in editor.
- [ ] Run `ls` in terminal.
- [ ] Verify `ls` command lists .backup file.
- [ ] Run `cat` on .backup file from terminal window
- [ ] Verify `cat` output shows contents from before last save.

# File History

When: New Qt version

- [ ] Check "Remember file history" in Preferences.
- [ ] Open a file.
- [ ] Close the file (File->New)
- [ ] In File menu -> open recent, verify last open file is listed.
- [ ] Select File -> Open Recent -> Reopen Closed file.
- [ ] Verify file is reopened.
- [ ] Close it again.
- [ ] Select File -> Open Recent -> \<file name\>
- [ ] Verify file is reopened.

# Interface Style

When: New Qt version

From Preferences dialog:

- [ ] Open at least one HUD.
- [ ] Change Interface style to square.
- [ ] Verify HUDs have square corners.  Verify all scroll bars in editors and HUDs are square.
- [ ] Change Interface style to round.
- [ ] Verify HUDs have rounded corners.  Verify all scroll bars in editors and HUDs are round.

# Focus mode

When: New Qt version

- [ ] Enter three paragraphs of text in editor, with three sentences in second paragraph.
- [ ] Place text cursor in middle of second sentence of middle (second) paragraph.
- [ ] Click on focus mode toggle button and enable it.
- [ ] In Preferences, change focus mode:
	- [ ] Sentence - only current sentence is focused
	- [ ] Current line - only current line in paragraph is focused
	- [ ] Three lines - only three lines in paragraph are focused
	- [ ] Paragraph - only current paragraph is focused
	- [ ] Typewriter - everything is focused (normal)
- [ ] With focus mode set to Typewriter, type some data at bottom of editor, and verify that editor scrolls to center current line.

# HUD Effects

When: New Qt version

From Preferences dialog:

- [ ] Open at least one HUD
- [ ] Enable/Disable "Alternate row colors"
- [ ] Slide Opacity slider.
- [ ] Enable/Disable "Enable desktop compositing effects".
- [ ] Change button layout left and right.

# Editor Styling

When: New Qt version

From Preferences dialog:

- [ ] Enter a blockquote and some emphasized (italic) text into editor.
- [ ] Set Editor width:
	- [ ] Medium
	- [ ] Wide
	- [ ] Full
	- [ ] Narrow
- [ ] Set Blockquote style
	- [ ] Plain
	- [ ] Italic
	- [ ] Fancy
- [ ] Emphasis style
	- [ ] Italic
	- [ ] Underline

# Print

When: New Qt version

- [ ] Print preview editor contents.
- [ ] Print a page for editor contents.
- [ ] If applicable (QtWebEngine port), print preview live preview.
- [ ] If applicable (QtWebEngine port), print a page for live preview.

# Live Preview

When: New Qt version, new Flatpak bundling

- [ ] Enable live preview
- [ ] Change style sheet
- [ ] Add new style sheet
- [ ] Remove style sheet
- [ ] Type at end of document
- [ ] Type at beginning of document
- [ ] Type in middle of document.
- [ ] Change Markdown processors to each available one.
	- [ ] Sundown
	- [ ] Pandoc
	- [ ] MultiMarkdown
	- [ ] Discount
	- [ ] cmark
	- [ ] cmark-gfm
- [ ] Test large document update speed
- [ ] Test navigation to headings (include large document)
	- [ ] Update existing heading
	- [ ] Remove heading
		- [ ] First heading
		- [ ] Last heading
		- [ ] Middle heading
	- [ ] Add new heading
		- [ ] At beginning
		- [ ] At end
		- [ ] In middle
		- [ ] At beginning but after paragraph of text.

# Full Screen

- [ ] In Preferences, enable hide menu bar in full screen.
- [ ] Enter full screen mode.
- [ ] Verify menu bar hides.
- [ ] Mouse over menu bar area.
- [ ] Verify menu bar visible.
- [ ] Mouse exit menu bar.
- [ ] Verify menu bar is hidden.
- [ ] Hold Alt key.
- [ ] Verify menu bar is hidden.
- [ ] Release Alt key.
- [ ] Verify menu bar hides.
- [ ] Open another application.
- [ ] Press Alt+Tab to switch applications.
- [ ] Press Alt+Tab again to return to *ghostwriter*.
- [ ] Verify menu bar is hidden.
- [ ] In Preferences, disable hiding of menu bar in full screen.
- [ ] Verify menu bar is now always visible.

# Export

## Pandoc Export

When: New version of Pandoc

- [ ] Export to HTML
	- [ ] With smart typography
	- [ ] Without smart typography
- [ ] Export to ODT
- [ ] Export to EPUB (verify Table of Contents)
- [ ] Export to PDF

## MultiMarkdown Export

When: New version of MultiMarkdown

- [ ] Export to HTML
	- [ ] With smart typography
	- [ ] Without smart typography
- [ ] Export to ODT

# cmark Export

When: New version of cmark

- [ ] Export to HTML

# cmark-gfm Export

When: New version of cmark-gfm

- [ ] Export to HTML

# Discount Export

When: New version of Discount

- [ ] Export to HTML