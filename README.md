# छविकार (Chhabikar) Editor

A browser-based, Figma-style editor for making Nepali social media posts: news, weddings, Nepali wedding invitations, quotes, birthdays, festival greetings, sales, and event posters.

Everything runs in a single HTML file. There is no build step, server, or account.

## Files

| File | Purpose |
|------|---------|
| `chhabikar-editor-clean.html` | Current editor (use this one) |
| `chhabikar-editor.html` | Earlier version, kept for reference |

## Getting started

1. Download `chhabikar-editor-clean.html`.
2. Open it in a modern browser (Chrome, Edge, Firefox, or Safari).
3. An internet connection is needed the first time, to load the Noto Sans Devanagari font from Google Fonts.

No installation is needed.

## Features

- **Templates:** choose from the template popup (news, single-photo news, quote, birthday, Tihar, sale, event, Nepali wedding, wedding, or blank).
- **Layers panel:** select, show/hide, and lock layers. Layers are listed top-first.
- **Add elements:** text, a red text box, rectangle, ellipse, and photos.
- **Photo layouts:** the photo layout popup adds 1, 2, or 3 photo slots side by side.
- **Photos:** upload with the photo button, drag and drop files onto the canvas, or double-click an empty slot to choose an image.
- **Direct editing:** drag to move, drag the corner handle to resize, and double-click text to edit it on the canvas.
- **Properties panel:** position, size, opacity, text, font size, weight, alignment, colours, stroke, corner radius, and photo shape (box, circle, or arch).
- **Undo / redo** with history.
- **Zoom:** the − and + buttons, the percentage to reset, or Ctrl + mouse wheel.
- **Light and dark themes:** light by default; the toggle is in the toolbar.
- **Export:** PNG download at the artboard's full resolution.
- **Autosave:** your work is saved in the browser (localStorage) and restored on reload.

## Keyboard shortcuts

| Action | Shortcut |
|--------|----------|
| Delete selected layer | `Delete` or `Backspace` |
| Move by 1px / 10px | Arrow keys / `Shift` + Arrow keys |
| Undo | `Ctrl+Z` (`Cmd+Z` on Mac) |
| Redo | `Ctrl+Y` or `Ctrl+Shift+Z` |
| Duplicate layer | `Ctrl+D` |
| Deselect | `Esc` |
| Zoom | `Ctrl` + mouse wheel |
| Finish editing text | Click outside, or `Esc` |

## Quick start

1. Pick a template from **▤ टेम्प्लेट**.
2. Click a text layer on the canvas and edit it (double-click to edit the text).
3. Drop your photos onto the canvas, or use **फोटो लेआउट** to add photo slots and double-click each slot to choose an image.
4. Click **PNG एक्सपोर्ट** to download the post.

## Notes and limitations

- Canvas sizes available: 1080×1350 (Portrait, default), 1080×1080 (Square), 1080×1920 (Story), and 1200×630 (Landscape).
- Autosaved data lives in this browser only. Clearing site data or switching browsers removes it. Export a PNG to keep a finished design.
- Photos are stored inside the saved project as image data, so very large photos can fill browser storage. If saving fails, the editor continues to work but the autosave is skipped.
- Not included yet: rotation, multi-select, gradient fills, and drag-to-reorder in the layers panel (use the ▲ / ▼ buttons instead).
- The PNG export is drawn directly on a canvas. Text wrapping in the export can differ very slightly from the on-screen preview.

## Customising

- **New template:** add a function to the `T` object in the script, following the existing examples, then add a card to the template popup.
- **Colours and theme:** change the CSS variables at the top of the `<style>` block (`:root` for light, `body.dark` for dark).
- **Fonts:** the editor uses Noto Sans Devanagari. Change the `FONT` constant and the Google Fonts link to use another font.

## Browser support

Any recent version of Chrome, Edge, Firefox, or Safari. Ctrl-based shortcuts use `Cmd` on macOS.
