# Setup Instructions

This project is a pure frontend web application built with HTML, CSS, and JavaScript. No complex installation is required to run it.

## Minimum Requirements

- **Web Browser**: Any modern browser (Chrome, Firefox, Safari, Edge)
  - The application uses Web Audio API
  - All modern browsers support this

## Quick Start (Easiest)

1. **Open the project in VS Code**
2. **Install the "Live Server" extension** (optional but recommended):
   - Open Extensions (Ctrl+Shift+X)
   - Search for "Live Server"
   - Click Install
3. **Right-click on `index.html`** → Select "Open with Live Server"
4. Your browser will open automatically and the application will be ready to use

## Alternative: Using Python

If you have Python installed, you can serve the files locally:

```bash
# Python 3.x
python -m http.server 8000

# Then open: http://localhost:8000
```

## Alternative: Using Node.js

If you have Node.js installed:

```bash
# Install a simple HTTP server
npm install -g http-server

# Run the server
http-server

# Then open: http://localhost:8080
```

## Windows Setup (Step by Step)

1. **Install VS Code** (if not already installed)
   - Download from https://code.visualstudio.com/

2. **Open the project folder in VS Code**
   - File → Open Folder → Select the project directory

3. **Install Live Server Extension**
   - Click Extensions icon (left sidebar)
   - Search: "Live Server"
   - Click Install

4. **Launch the application**
   - Right-click `index.html` → "Open with Live Server"
   - Browser opens automatically

## Troubleshooting

- **Audio not working**: Check browser's Web Audio API compatibility
- **Page not loading**: Try a different browser
- **CORS errors**: Use Live Server or Python's http.server instead of opening file directly

## Project Structure

```
.
├── index.html                 # Main application
├── hf.css                    # Styling
├── healing-frequencies-scale.html  # Frequency scale page
├── package.json              # Project metadata
├── README.md                 # Project documentation
└── SETUP.md                  # This file
```

## Features

- 6 categories of natural healing sounds
- Real-time audio synthesis using Web Audio API
- Adjustable duration (5 seconds to continuous)
- No external dependencies or downloads needed
