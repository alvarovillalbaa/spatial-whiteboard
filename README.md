# Spatial Whiteboard

<!-- project-family:start -->
> **Project family:** [OS Apps](https://github.com/alvarovillalbaa#os-apps) · **Area:** visionOS
<!-- project-family:end -->

A native visionOS whiteboard for drawing and diagrams in a spatial window.
The source has passed 85 core/app-less editor checks and an unsigned generic
visionOS Simulator build. App launch and device execution remain unverified;
this is not an installed or distributed application.

**Try multi-selection and undo before opening the visionOS project.**

[Download the native source ZIP](https://github.com/alvarovillalbaa/spatial-whiteboard/archive/refs/heads/main.zip) · [Offline exercise](docs/launch/index.html) · [Watch the 30-second walkthrough](docs/launch/demo.mp4) · [Five workflows](docs/launch/use-cases.md) · [Contribute](CONTRIBUTING.md) · [MIT](LICENSE)

[![Spatial Whiteboard offline exercise showing how to select objects, move them together and undo the whole change in one step.](docs/launch/preview.png)](docs/launch/demo.mp4)

**Try the example.** Download [index.html](docs/launch/index.html) using **Download raw file** and open it locally without an account or API key. Both the video and the interactive example show a browser exercise. It starts with three example shapes on a bounded demonstration canvas. Native boards start empty. The exercise does not open or save `.spatialboard` documents.

**Source only.** With Xcode 16+, a visionOS SDK and the storage checks satisfied, run `./script/check_native.sh visionos-simulator` from the extracted source. This builds an unsigned generic target without installing or launching the app. See [Source and checks](#source-and-checks).

## Workflow

Create or open a `.spatialboard` document through the native document browser.
Use Pen, Rectangle, Ellipse, Arrow or Text to add content. Use Select to move an
object, or choose it from the object list. Turn on **Select multiple** to add or
remove members by tapping them on the canvas or in the list; Selection also
offers Select All and Clear. Drag any selected member to move the selection.
The inspector provides a native Move Selection form and duplicate, delete,
bring-to-front and send-to-back actions for the complete selection. Select one
object to edit its dimensions, text and style.

Undo/redo applies to committed board edits. Pan, zoom and fit controls change
the view. Batch edits commit once and undo together. Selection stays transient;
it is not a saved group or a document-format change. Native document saving is
coordinated by the system. Native JSON
preserves editable objects and can reopen as this app's own-format JSON; SVG is
a standalone visual export. Other JSON formats, including Excalidraw/tldraw
documents, are not compatible.

The app opens empty, works without an account, and has no server dependency or
model call. It uses ordinary visionOS window input. It does not require ARKit
hand tracking or access to the room.

## Source and checks

Open `SpatialWhiteboard.xcodeproj` in Xcode 16 or newer with a visionOS SDK.
Choose the shared SpatialWhiteboard scheme and an appropriate simulator/device.
Physical device signing and distribution need an owner-selected Apple team;
none is configured. Original layered icon artwork and catalog wiring are prepared;
asset compilation, system appearance and store screenshots remain unverified.

The icon has three editable SVG masters in `artwork/app-icon/`. Its exporter
uses Python's standard library to produce a full-square opaque background and
two transparent 1024-square foreground layers. Xcode receives the layered
`AppIcon.solidimagestack`; `artwork/app-icon/Preview.png` is an unmasked flat
artwork reference, not a visionOS screenshot or depth preview.

```sh
python3 script/render_app_icon.py --check
```

Omit `--check` to export SVG edits. The check compares PNG format and decoded
pixels, allowing platform zlib compression bytes to differ. See the
[icon-source receipt](docs/results/2026/10-28/app-icon.md) for exact proof limits.

The local environment action performs an unsigned generic simulator build; it
does not launch the app. It respects the workspace Storage Guard when present.
Only run native checks after meeting the workspace execution/approval gates:

```sh
./script/check_native.sh core-tests
./script/check_native.sh visionos-simulator
```

BoardCore is a Foundation-only Swift package. Its authored tests are in-memory;
UI, document-provider save/conflict handling, visionOS eye/pinch input and
accessibility need actual platform checks. Syntax parsing alone proves none of
those behaviors. The older [native CI proposal](docs/proposals/native-checks.md)
is historical; the accepted expanded scope follows below.

The [multi-selection source receipt](docs/results/2026/10-29/multi-selection.md)
records the current batch editing and native control changes. The
[85-case/build receipt](docs/results/2026/10-31/multi-selection-checks.md) accepts
69 core cases and sixteen app-less actual editor-state cases plus an unsigned
generic visionOS Simulator build. App launch, native input, rendered appearance,
native undo and document saving/reopening/conflicts remain unverified; physical
device and distribution gates remain open. [Apple's UI automation framework](https://developer.apple.com/documentation/xcuiautomation)
does not support UI testing for apps built with the visionOS SDK.

The [12 November launch attempts](docs/results/2026/11-12/simulator-launch.md)
retain a fresh unchanged-app build followed by simulator-inventory failures.
No app install/launch or screenshot was reached. The first simulator teardown
is unproved; the changed continuation created no device and cleaned its owned
scratch. Both QA refs and the temporary workflow are retired. Native acceptance
remains open; no unchanged automatic retry is scheduled.

## Format and limits

Native documents permit up to 500 objects, 10000 points per stroke and 50000
points overall, with a 4 MiB (4,194,304-byte) encoded JSON limit. Unsupported fields/versions,
duplicate JSON keys/IDs, invalid coordinates and oversized content reject the
whole board. A failed load throws through FileDocument; it does not silently
become an empty replacement. The system may materialize file contents before
the codec can enforce its size limit, so this is not a hard pre-read memory cap
for arbitrary external files. Undo/redo retains at most 20 prior states.

See [product scope](docs/specs/product.md), [core contract](docs/specs/core-contract.md),
[architecture](docs/architecture.md), and the [source receipt](docs/results/2026/10-27/initial-source.md).
