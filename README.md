# Save On Highlighted

Save words and phrases from web pages in Chrome or Comet, then export them as a plain-text list for Anki.

## Features

- Save selected text with `Control+D` (`⌃D`) on macOS or `Ctrl+S` on other platforms.
- Review and edit saved entries in the extension popup.
- Export the session as a `.txt` file with one entry per line.
- Switch between light and dark themes.

## Installation (Developer Mode)

1. Download or clone this repository.
2. Open `chrome://extensions` in Chrome (or the extensions page in Comet).
3. Enable **Developer mode**.
4. Click **Load unpacked**.
5. Select the project folder.

After updating the extension, reload it in `chrome://extensions`.

## Usage

1. Highlight a word or phrase on a web page.
2. Press **Control+D** on macOS or **Ctrl+S** on other platforms.
3. Open the extension popup to review or edit the saved entries.
4. Click **Finish Session** to export the list.

Chrome keeps manually assigned shortcuts across updates. The popup shows the active shortcut. To change it, open `chrome://extensions/shortcuts` and edit **Save currently selected text**.

If the shortcut does not respond, try it on a regular `https://` page and check the extension’s site access. Chrome restricts access to its settings pages, the Chrome Web Store, and the built-in PDF viewer.

## Anki Import

- The exported file is plain text.
- Each line is one entry, which can be used as a field value during import.

## Permissions

- `storage` - keep the current session entries
- `downloads` - export files
- `tabs`, `scripting` - read selected text from the active tab
- `host_permissions: <all_urls>` - allow operation on pages where text is selected

## Privacy

- Data is stored locally in extension storage.
- Exported files are created locally via browser download.
- No external server is required for normal operation.

