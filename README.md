# PPM Viewer

Web-based PPM (P3 format) image viewer using Rust and WebAssembly. All image processing and rendering take place client-side, without uploading files to a server.

**[Live Demo](https://marufhossain14.github.io/ppm-viewer/)**

![PPM Viewer Preview](assets/ppm-preview.png)

## Why WebAssembly?

WebAssembly enables efficient image parsing using Rust directly in the browser, while keeping all processing client-side.

## Tech Stack

- **Rust** - Image parsing and validation
- **WebAssembly (WASM)** - Executes compiled Rust code in the browser
- **wasm-bindgen** - Bridge between Rust and JavaScript
- **HTML5 Canvas** - Image rendering

## Features

- Parse and render PPM P3 format images
- Header comment filtering
- Dimension and pixel validation
- Client-side processing (no uploads)

## Quick Start

### Local Development

1. Build the WASM package:

   ```bash
   wasm-pack build --target web
   ```

2. Start a local server:

   ```bash
   python serve.py
   ```

3. Open `http://localhost:8000/static/` and upload a PPM file.

## Requirements

- [Rust](https://www.rust-lang.org/tools/install)
- [wasm-pack](https://drager.github.io/wasm-pack/)
- Python 3
