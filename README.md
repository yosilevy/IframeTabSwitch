# Iframe Tab Switch

A demonstration of a single iframe that persists its state while visually moving between multiple tabs using DOM positioning.

## Features

- **Single Persistent Iframe**: The iframe stays in the DOM and is never destroyed/recreated
- **State Preservation**: JavaScript state (like the running counter) persists when switching tabs
- **Tab Navigation**: Click tabs to switch views - the iframe visually stays with the active tab
- **Inter-window Communication**: The iframe can communicate with the parent window using `postMessage` API
- **Running Counter**: Displays a live counter proving the iframe maintains state across tab switches

## How It Works

1. **index.html** - Main page with 4 tabs and a single iframe in an absolutely positioned wrapper
2. **iframe-content.html** - Iframe content with navigation buttons and a persistent counter
3. The iframe uses CSS positioning to appear within each tab without ever leaving the DOM tree
4. When you click a tab, only the tab panes change visibility - the iframe stays mounted

## Usage

1. Open `index.html` in a web browser
2. Click the tab buttons to switch between tabs
3. Notice the counter in the iframe keeps running continuously
4. Click the navigation buttons inside the iframe to switch tabs from within the iframe

## Try It Live

Visit: [https://yosilevy.github.io/IframeTabSwitch/](https://yosilevy.github.io/IframeTabSwitch/)

## Technical Details

### Why Not Move the Iframe in the DOM?

Moving an iframe element in the DOM tree causes the browser to unload and reload it, which:
- Destroys the JavaScript context
- Resets all variables and state
- Causes the page to reload

### Solution: Absolute Positioning

By using CSS absolute positioning with the parent `.content` container as the relative reference, the iframe stays in one place in the DOM while appearing to move visually with the active tab.

## Files

- `index.html` - Main HTML file with tabs and styling
- `iframe-content.html` - Content loaded in the iframe
- `README.md` - This file
