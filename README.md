# Tizen-PStream

TizenBrew **site modification** module for [P-Stream](https://pstream.mov) on Samsung Tizen TVs. Adds TV remote support and D-pad focus navigation, aimed at **older Tizen TVs (pre-2022)** and current models.

## Install

1. Install [TizenBrew](https://github.com/reisxd/TizenBrew) on your Samsung Tizen TV.
2. In TizenBrew’s module manager, add this package (e.g. `tizen-pstream` from npm, or install from source).

## What it does

- **D-pad navigation**: Arrow keys move focus between links, buttons, and the video (spatial-style).
- **Enter on video**: Play/pause when the video has focus.
- **Back key**: Exits fullscreen when in fullscreen.
- **Media keys**: Registers Play/Pause, Stop, FastForward, Rewind, Next/Previous so the TV sends key events to the page.

The script is written in ES5-style JS for compatibility with older Tizen WebKit.

## Module type

This is a **site modification** module (`packageType: "mods"`). It injects `mods/userScript.js` (or `dist/userScript.js`) into `https://pstream.mov` when you open it via TizenBrew.

## Build

```bash
npm run build
```

This copies `mods/userScript.js` to `dist/userScript.js` (used when publishing).

## License

MIT
