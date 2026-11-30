# vis-cursorshape

mode-dependent terminal cursor shapes for [vis](https://github.com/martanne/vis), like neovim: block in normal mode, bar in insert mode, underline in visual, replace and operator-pending mode. formerly vis-cursor, which was one letter from [vis-cursors](https://github.com/erf/vis-cursors)

![the cursor as a block in normal mode, a bar in insert mode and an underline in visual mode](screenshots/shapes.png)

### install

needs a vis build after `0.9` (one with `vis.ui.style_ids` that moves the terminal's own cursor to the primary cursor) and a terminal that understands DECSCUSR (`\e[N q`). on `0.9` it loads as a no-op

```sh
git clone https://github.com/w0x7y/vis-cursorshape ~/.config/vis/plugins/vis-cursorshape
```

then in `visrc.lua`:

```lua
require("plugins/vis-cursorshape")
```

### config

DECSCUSR shape numbers: `2` block, `4` underline, `6` bar (or `1`, `3`, `5` for blinking)

```lua
local cursor = require("plugins/vis-cursorshape")
cursor.shapes[vis.modes.INSERT] = 5 -- blinking bar
```

resets the terminal cursor to its default (`\e[0 q`) on quit

### flicker

vis's curses build writes each frame in many small pieces, and the cursor this plugin shows follows curses as it draws. a terminal that paints between the pieces shows the cursor for a moment in the line numbers or the git signs, most often while moving up and down, when every relative number changes. [`patches/sync_output.patch`](patches/sync_output.patch) makes vis send each frame as one synchronized update (DEC mode 2026), which terminals that support it (ghostty, kitty, wezterm, foot, alacritty) show only once it's whole. [vis-plugins-w0x7y](https://github.com/w0x7y/vis-plugins-w0x7y)'s arch package and gentoo overlay build vis with it

_license: [mit](./LICENSE)_
