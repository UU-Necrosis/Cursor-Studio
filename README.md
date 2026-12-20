# Cursor Studio

## **Important**

**Official source:** This GitHub repository is the only official source for Cursor Studio. Files downloaded from other sources may have been modified, and you use them at your own risk.

> **Beta:** This version is a beta release. Features and file compatibility may change.

## What is Cursor Studio?

Cursor Studio is a browser-based editor for creating and animating Windows cursor files. Draw directly on the canvas, organize artwork into layers, and export a static cursor or an animated cursor.

The app is a standalone HTML file. It requires no installation, build tools, or server, and processes files locally in your browser.

## Features

- Drawing tools for freehand strokes, shapes, text, gradients, and fills.
- Brush presets, configurable size and opacity, and undo/redo.
- Layers with visibility and opacity controls, rename, and reorder.
- Multiple animation frames with adjustable duration and playback preview.
- Adjustable canvas/export dimensions and cursor hotspot.
- Import CUR and ANI files; export CUR and ANI files.

## Getting started

1. Open [`cursor-studio.html`](./cursor-studio.html) in a current desktop browser.
2. Start drawing, or select **Open CUR / ANI** to import a cursor file.
3. Use the layer and frame panels to organize and animate your cursor.
4. Set the canvas/export size and hotspot, then choose **Export CUR** or **Export animated ANI**.

No dependencies need to be installed.

## Working with layers and frames

- Add a layer for separate artwork. The layer list is shown top-first; use the arrow buttons to change stacking order.
- Click a layer name to make it active. Use the rename button to edit its name.
- Add frames to create an animation. Select a frame to edit it, adjust its duration, and use **Preview animation** to play the sequence.
- To set the click point for the cursor, enable **Click canvas to set cursor hotspot**, then click the canvas.

## Import and export

- **CUR import:** PNG-backed cursor images and uncompressed 24-bit or 32-bit bitmap images are supported. Other CUR bitmap encodings may not load.
- **ANI import:** The animation must contain cursor frames supported by the CUR importer.
- **CUR export:** Exports the current frame as a static cursor.
- **ANI export:** Exports all frames with their configured timing.
- Available export dimensions are 32, 48, 64, 128, and 256 pixels. The default is 128 pixels.

## Privacy

Cursor Studio has no upload or account flow. Imported artwork is read by the browser, and export files are generated on your device.

## License

This project is available under the [BSD 2-Clause License](./LICENSE).
