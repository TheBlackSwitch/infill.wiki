# Infill v0.2.5 (13/12/2026)
### Bugs fixed
- Line breaks weren't handeled propperly causing some weird behaviour

<br><br>

# Infill v0.2.4 (12/12/2026)
### Bugs fixed
- The editor fully captured CTRL Z, Y shortcuts even when not focussed

<br><br>

# Infill v0.2.3 (11/12/2026)
### Bugs fixed
-  You couldn't focus on the empty editor clicking at some specific positions

<br><br>

# Infill v0.2.2 (12/10/2026)

### Changes
-  Removed the auto height resizing when the editor is too narrow

<br><br>

# Infill v0.2.1 (8/10/2026)

### New features
- Added a new destroy() method which should be called before removing the editor. This will clear any event listeners

### Changes
- The on_input() method now accepts an (event: InputEvent) => void as a callback instead of a normal Function
- Some tweaks to mobile selections to make them slightly more user friendly

### Bugs fixed
- Clicking on the button tooltip also counted as clicking on the corresponding button
- Fixed a z-index issue with the button tooltips
- The editor didn't re-parse it's contents when it got loaded from cache
- When moving the cursor it sometimes randomly blinks at the old location
- The editor sometimes scrolled weirdly when placing the cursor
- Selecting backwards across newlines shifted the selection anchor by one character
- Selecting backwards across newlines moved the cursor to the end of the file when stopping the selection
- List items didn't do their text wrap thingy
- Couldn't propperly scroll inside code blocks
- Moving the cursor sometimes caused some weird flicker
- Double clicking on the same line sometimes put the cursor at the end of the file
- The cursor blinked at the end of the file, each time a button was pressed

<br><br>

# Infill v0.2.0 (5/09/2026)
### New features
- Added a resize() method which allows you to resize the editor
- Added a on_input() method which allows you to hook into the input event of the editor

> [!TIP]
> v0.1.0 got skipped due to npm issues, just don't worry about it :P

<br><br>

# Infill v0.0.2 (5/09/2026)
Bug fixes

<br><br>

# Infill v0.0.1 (5/09/2026)
Initial release