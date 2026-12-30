# Quilt Block Composer

Compose quilt patterns by rotating half-square triangle blocks in a grid and trying coordinated fabric palettes.

![Quilt Block Composer running in Electron](docs/demo.webp)

## Run locally

Install Node.js 24 and npm. From the repository directory, run:

```sh
npm ci
npm start
```

The first command installs the locked dependencies. The second opens the desktop window and may download the pinned Electron runtime on first launch. All artwork is processed locally. The app requires no account or API key.

## Use the app

Click any cell to rotate its triangle. Choose a fabric palette and a grid from four to ten blocks per side. Changing grid size creates a new starting layout. Toggle Seam guides to include or hide cell borders in the preview and PNG. Export the 600 × 600 image as a design reference.

The export is a visual plan and does not calculate fabric quantities or seam allowances.

## Project layout

- `main.cjs` creates the Electron window and handles native export dialogs.
- `preload.cjs` exposes the small set of desktop operations available to the renderer.
- `app.js` manages shared controls, canvas input, and export encoding.
- `tool.js` contains this app's drawing and editing logic.

## Verify

```sh
npm test
```

The test starts an offscreen Electron window, changes a real editor control, verifies the resulting artwork, and checks the encoded export. On a headless Linux host with Xvfb, use `xvfb-run -a npm test`.

## Row and column rotations

Choose one block, a whole row, or a column before rotating. Undo up to 50 turns, including grouped rotations. Reset and size changes start a new history.

![Web preview of the new controls](docs/study.webp)
