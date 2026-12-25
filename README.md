# Cursor Studio

Cursor Studio is a browser-based editor for drawing and animating Windows cursor files. It is a standalone HTML application that runs entirely on your device.

> **Fully Release:** Features and file compatibility no longer update but I still accept patch bugs.

## Features

- Pixel-accurate drawing with brush, eraser, line, rectangle, ellipse, and bucket-fill tools
- Configurable brush size from 1 to 48 pixels and opacity from 5% to 100%
- Primary and secondary colors, color swatches, a color picker, and color swapping
- Rectangle, ellipse, and lasso selections
- Copy, cut, paste, delete, select-all, rotate, and flip selection actions
- Selection movement with an optional one-pixel off-canvas keep-in-view setting
- Undo and redo history
- Multiple animation frames with per-frame duration and playback preview
- Adjustable cursor hotspot and independently sized width and height
- Canvas zoom, pan, pixel grid, preview backgrounds, and an on-screen cursor preview
- Local folder browsing for reference images
- CUR and ANI file import and export
- 32 px, 64 px, or 128 px on-screen cursor previews

## Getting started

1. Open [`cursor-studio.html`](./cursor-studio.html) in a current desktop browser such as Chrome or Edge.
2. Start from the default 32 x 32 canvas, or use **Open CUR / ANI** to import a file.
3. Draw on the canvas and use the selection tools to edit artwork.
4. Use the animation frame controls to add, duplicate, or remove frames.
5. Set the hotspot and frame duration, then use **Save CUR** or **Save ANI**.

No installation, build step, package, or server is required.

## Requirements

- A current desktop browser with JavaScript, HTML canvas, pointer events, downloads, `createImageBitmap`, and `ResizeObserver`
- Chrome or Edge is recommended for the best folder-browsing support
- The **Choose folder** control relies on folder directory input support, primarily available in Chromium-based browsers
- A regular mouse or pen is recommended; keyboard shortcuts are available for desktop use
- Internet access is not required

## Keyboard shortcuts

| Shortcut | Action |
| --- | --- |
| `B` | Brush |
| `E` | Eraser |
| `L` | Line |
| `R` | Rectangle |
| `O` | Ellipse |
| `I` | Bucket fill |
| `P` | Color picker |
| `H` | Move the canvas |
| `M` | Rectangle selection |
| `Shift + M` | Ellipse selection |
| `Alt + M` | Lasso selection |
| `F` | Add a frame |
| `Space` | Preview animation |
| `0` | Fit the canvas |
| `Ctrl/Cmd + Z` | Undo |
| `Ctrl/Cmd + Shift + Z` | Redo |
| `Ctrl/Cmd + Y` | Redo |
| `Ctrl/Cmd + A/C/X/V` | Select all, copy, cut, or paste |
| `X` | Swap primary and secondary colors |
| `Right-click` | Draw or fill with the secondary color |
| Mouse wheel / `+` / `-` | Zoom the canvas |
| Middle mouse / `H` | Pan the canvas |
| `Esc` | Deselect, close the preview dialog, or stop animation preview |

## Working with frames

- Add a frame to create a blank frame, or duplicate a frame to copy its artwork.
- Select a frame in the timeline to edit it.
- Frame duration is configurable from 1 to 5,000 milliseconds.
- CUR export saves only the current frame.
- ANI export includes every frame and its configured timing.
- The hotspot can be entered numerically or set by enabling **Set hotspot** and clicking the canvas.

## Import and export

**CUR**

- Imports PNG-backed cursors and uncompressed 24-bit or 32-bit CUR bitmaps.
- Other CUR bitmap encodings may not be supported.
- Exports the current frame as a transparent PNG-backed cursor.

**ANI**

- Imports cursor frames whose CUR data is supported by the importer.
- Exports every frame with its individual timing.

- Canvas dimensions can be set independently to 16, 24, 32, 48, 64, 96, 128, or 256 pixels. 64 x 64 is recommended for general Windows use; 32 x 32 remains useful for legacy or small cursors.
- Resizing the canvas scales all frames and limits each dimension to 256 pixels.
- Canvas zoom ranges from 25% to 1,600%.

## Reference images

Use **Choose folder** to browse images from a local folder. Reference images are shown only inside the app and can be opened in a preview dialog. Nothing is uploaded.

## Privacy

Cursor Studio has no account or upload flow. Imported files are read by the browser, and exports are generated locally.

## Official source

This GitHub repository is the only official source for Cursor Studio. Files downloaded from elsewhere may have been modified.

## License

Cursor Studio is available under the [BSD 2-Clause License](./LICENSE).

## Contract

Discord: [ixh1bit._.necro](https://discord.com/users/1456589550058213442)