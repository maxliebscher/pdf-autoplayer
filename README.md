# PDF Autoplayer

A lightweight fullscreen-friendly PDF viewer with autoplay, loop mode, drag-and-drop loading, keyboard shortcuts, and simple presentation controls.

## Preview

Add your screenshot here after the first release:

```text
assets/screenshot.png
```

Example markdown once your screenshot is ready:

```md
![PDF Autoplayer screenshot](assets/screenshot.png)
```

## Features

- Load a local PDF by file picker or drag and drop
- Autoplay pages with adjustable seconds per page
- Optional loop mode
- Optional autostart after loading a PDF
- Manual page navigation
- Fit-to-width mode
- Zoom slider
- Clean fullscreen presentation mode that only shows the PDF
- Keyboard shortcuts for presentation use
- URL parameters for quick setup presets

## How to use

### Option 1: Open locally

Just open `index.html` in your browser.

### Option 2: Publish with GitHub Pages

1. Push the repository to GitHub.
2. Open the repository settings.
3. Go to **Pages**.
4. Set the source to deploy from the main branch.
5. Open the generated GitHub Pages URL.

## Controls

- **Play / Stop**: Start or stop autoplay
- **Prev / Next**: Move one page backward or forward
- **Page**: Jump to a specific page number
- **Sec./page**: Set autoplay speed
- **Loop**: Restart from page 1 after the last page
- **Autostart after load**: Start autoplay automatically after loading a PDF
- **Fit Width**: Scale the page to the available viewer width
- **Zoom**: Manual zoom control
- **Fullscreen**: Show only the PDF in fullscreen mode
- **First Page**: Jump back to page 1

## Keyboard shortcuts

- **Space** — Play / Stop
- **Left Arrow** — Previous page
- **Right Arrow** — Next page
- **Home** — First page
- **F** — Fullscreen
- **Esc** — Exit fullscreen

## URL parameters

You can preconfigure the app through query parameters:

- `seconds=3`
- `loop=1` or `loop=0`
- `autostart=1` or `autostart=0`
- `zoom=1.3`

Example:

```text
index.html?seconds=2.5&loop=1&autostart=1&zoom=1.2
```

## Tech notes

This project uses the PDF.js distribution from jsDelivr.

## Version

Current release: **v0.1.0**

## License

MIT License. See `LICENSE`.
