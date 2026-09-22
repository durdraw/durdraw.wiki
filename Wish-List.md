# Wish List

## Features
#### sam's list
* Background colors in 256 Color Mode (see [issue #47](https://github.com/cmang/durdraw/issues/47))
* Layers
* Bold, underline, blink, inverse
* Monochrome Vt100 editing mode
* 16 background colors instead of 8 + 8 bold, with iCE Color importing/exporting
* DONE! Theme selector in the UI, auto scan ~/.durdraw/themes/ for theme files
* True color/24-bit [RGB Mode](https://en.wikipedia.org/wiki/ANSI_escape_code#24-bit)
* Efficient/Differential undo/redo system (for speed improvements on small/slow hardware)
* DONE! Custom Character Sets
* Custom Palettes
* MIDI sync/integration
* 16-bit and 32-bit packed MS-DOS executable export (for playing animations in MS-DOS)
* More vintage computing code page/character encoding support (eg: [retro computing code pages](https://docs.retrotxt.com/specs/cp/))
* [Teletext](https://en.wikipedia.org/wiki/Teletext) loading/saving
* Importing classic ansimation
* Animation brushes (like DeluxePaint)
* DONE! Copy/pasting multiple frames at a time (animation copying)
* Automatically add file extensions .dur, .ans, .asc etc to save filenames.
* When saving a file that already has a filename, remove extention and add correct one to default filename. Eg: myfile.ans -> myfile.dur
* Import file to frame
* Recover the canvas if durdraw crashes
* DONE! [Endoom](https://doom.fandom.com/wiki/ENDOOM) loading/saving
* Moebius and Pablodraw client/server protocol support
#### hk's list
* Complex select tool
* Inverse playback range when start frame > end frame
* Insert/replace toggle
* fg/bg/both/neither color edit toggle
* Fonts - TheDraw, Figlet, TrueType, etc.

## Plugin system
* Documentation: https://github.com/durdraw/durdraw/blob/dev/plugin-format.md
* Support Lua and Python plugins
* DONE! Scan plugins folder automtically
* DONE! Pass a Dur movie or frame to a plugin, get back a modified version
* Select region in Durdraw, pass it to a plugin for modification
