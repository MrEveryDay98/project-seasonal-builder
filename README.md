# Project Seasonal builder

A web page that turns your own copies of two games into one Game Boy Color ROM: the first
Legend of Zelda, rebuilt in the style of Oracle of Seasons.

- **Bring your own games.** You need your own legally owned copies of The Legend of Zelda (NES)
  and Oracle of Seasons (Game Boy Color). Oracle of Ages and Link's Awakening DX are optional.
  The page lists the version and checksum of each.
- **Nothing is uploaded.** The page does all its work in your browser, and your games stay on
  your computer.
- **No ROMs here.** This repository and the page contain no ROMs. Please don't ask for any;
  none can be provided.

To use it, open the page, drop in your games, choose how the game starts, and press Build ROM.
You can also download `index.html` and open it on your computer without the internet.

**The second quest is still being worked on, so start with the first quest.** The page builds a ROM
with only the first quest, or one with both. On a real console with a flash cartridge, the ROM with
both quests has crashed at random, and the cause isn't known yet. The ROM with only the first quest
hasn't crashed so far, but it has only been played there for a short time.

The page has been tested in Chromium. It has a changelog.

This is a fan project. It is not connected with, or endorsed by, Nintendo or Capcom.

## Credits

The page includes [Pyodide](https://github.com/pyodide/pyodide) 0.29.5, a version of Python for
the browser, unmodified. It is under the Mozilla Public License 2.0; the text is in
[LICENSES/pyodide-MPL-2.0.txt](LICENSES/pyodide-MPL-2.0.txt), and the source is at
https://github.com/pyodide/pyodide.

It also includes parts of [Python](https://www.python.org/) itself, under the licence in
[LICENSES/python-PSF.txt](LICENSES/python-PSF.txt).
