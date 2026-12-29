 # AZ Problem Tracker

A Manifest V3 Chrome extension for bookmarking and revisiting coding problems on AlgoZenith (MAANG).

## Features
- Save problems directly from the problem toolbar.
- Prevent duplicate bookmarks using problem IDs.
- Sync bookmarks using Chrome Storage.
- Open and delete saved problems from the extension popup.
- Support dynamic page navigation using MutationObserver.
- Search bookmarks in real time with case-insensitive name matching.

## Recent Improvements (v0.2.0)
- Added live bookmark search without modifying stored records.
- Normalized problem IDs by removing query strings, fragments and trailing slashes to prevent duplicate IDs.
- Added URL-based title extraction as a fallback when the problem heading is unavailable.
- Fixed the blank popup after deleting the last bookmark by rendering the updated list after a successful storage operation.

## Recent Improvements (v0.1.1)
- Restored compatibility with the updated MAANG interface.
- Separated the bookmark button from the layout control.
- Added a transparent icon and hover tooltip.
- Restricted web-accessible assets to maang.in.

## Author
Venkata Sai Teja Jakka — Maintainer
- [GitHub](https://github.com/Venkatasaiteja659)
- [Project Repository](https://github.com/Venkatasaiteja659/Chrome-Extension-for-bookmarking)

## Requirements
### Knowledge
- HTML, CSS and JavaScript
- DOM manipulation
- Chrome Extension APIs

### Tools
- Google Chrome
- Git
- VS Code or any text editor

## Setup Instructions
### For Developers
1. Clone this repository.
2. Open `chrome://extensions/` in Chrome.
3. Enable Developer mode.
4. Click Load unpacked and select the repository folder.
5. Reload the extension and refresh the page after modifying its files.

### For End Users
1. Download this repository as a ZIP and extract it.
2. Load the extracted folder using Chrome's Developer mode.
3. Open any coding problem on maang.in.
4. Click the bookmark icon beside the layout button.
5. Open the extension popup to revisit or remove saved problems.

## License
MIT License. See [LICENSE](LICENSE).