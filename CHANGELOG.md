# Live Log Reader changelog

## 2.3.3 — December 12, 2026

- Keeps the reader window reachable on a connected screen and validates saved tray positions before restoring them.
- Includes tray restoration and responsiveness improvements.

## 2.3.0 — December 12, 2026

- Searches more Windows app folders for actively written logs. Adds a longer scan, cancellation, and detection of rotated logs and sampled same-size rewrites.
- Adds resizable live-log results with adjustable App name and Folder path columns.

## 2.2.0 — December 9, 2026

- Adds regular-expression search and replace, whole-word and case filters, match results, folder search, and replace across open editable documents.
- Adds Save All, recent files, printing, document-format conversion, and common selection and line operations.
- Adds named sessions, periodic recovery for unsaved drafts, a folder workspace browser, pinned tabs, bookmarks, and line numbers.

## 2.1.0 — December 9, 2026

- Adds writable document tabs with Save, Save As, undo, redo, clipboard commands, replace-all, and go to line.
- Opens logs in read-only live mode. The pencil button switches to yellow Editing mode. Saves check whether another program changed the original file.
- Adds Settings → Live logs → Search for running logs, with a custom folder option.
- Shows cumulative and current-session totals for all logs, with individual log statistics available after their tabs close.

## 2.0.1 — December 9, 2026

- Checks for updates every hour while the Windows reader is open, including in the tray. A verified release enables the green update button.
- Automatically recognizes more common log-level abbreviations with the default rules, accepts timestamps with time-zone offsets, and prioritizes recent log lines when applying colors.

## 2.0.0 — December 9, 2026

- Adds customizable log colors, timestamp highlighting, smart highlighting for selected text, and three independent mark colors per tab.
- Resumes live follow when scrolling back to the bottom after a scroll pause. Manual pauses and history pages remain under user control.
- Adds word wrap, reverse search, and a tab command to open a second view of the same file in a new window.

## 1.7.4 — December 9, 2026

- A green **↓ Update** button appears beside the tabs when a verified Windows update is available. One click verifies the download, replaces the current executable in place, and restarts the reader. Settings and overall statistics carry over.
- Fixes HTTPS update checks for standalone Windows builds.

## 1.7.3 — December 9, 2026

- Shows a warning beside the Windows tabs when an older reader is running, with its version in the tooltip.
- Shows the running build number in the bottom-right of every Windows reader window.
- Applies dark Windows styling to the horizontal and vertical log scrollbars where supported.

## 1.7.2 — December 9, 2026

- Enables dragging an open log tab into a reader window running a different app version. The original tab closes after the destination acknowledges the transfer.

## 1.7.1 — December 7, 2026

- Split Windows Statistics into **Overall** and **Current Session**. Overall saves totals across restarts and Current Session starts fresh each run.

## 1.7.0 — December 7, 2026

- Added a Windows Statistics window with app uptime, watch time, detected updates, view refreshes, estimated character changes, rotations, truncations, scroll events, and file size.

## 1.6.0 — December 5, 2026

### Added

- Font size in Settings, plus zoom in, zoom out, and reset in View. The chosen size is saved between launches.

### Fixed

- Live updates preserve horizontal scrolling while continuing to follow the bottom vertically.
- Left-button tab dragging can tear a tab out into a separate window or move it into another reader window.

## Linux edition for 1.5.0

- Added a portable Linux desktop package with live tabs, separate windows, history, and search. Requires Python 3.8+ with Tkinter.

## 1.5.0 — December 4, 2026

### Added

- Checks for new stable releases before the viewer opens. Settings also has **Check for updates** and **Update source**.
- A separate update window shows the installed and available versions and offers a verified download.
- Update downloads are checked against the release asset's SHA-256 and saved as portable executables.

### Changed

- This is the first public GitHub release. The portable executable includes the official update source.

## 1.4.0

### Added

- One persistent tray icon for all reader windows, with a dark, rounded menu listing tucked windows and showing **Show all** and **Hide all** when they apply.
- Tab right-click actions for closing tabs, moving a tab to a new window, and copying a file path.
- A hover close button with reserved space next to each tab title.

### Changed

- A tray click restores tucked windows first and preserves their original positions. When all windows are showing, a tray click tucks them all.

## 1.3.0

### Added

- Tabs, File/Edit/View menus, a Settings button, and multi-file opening.
- Drag a tab out to create a new window or drop it on another reader window to move it. An empty source window closes after its last tab is moved.
- Opening a file from Explorer can reuse the running reader.

### Changed

- Each open window follows its selected file independently, including in the background. Inactive tabs use no file reads and catch up when selected.
- Windows stop file reads while tucked into the system tray and catch up when restored.

## 1.2.0

### Added

- Native per-monitor DPI scaling for sharper text and appropriately sized windows and controls.
- Windows **Open with** and **Default apps** registration for common text formats, including .txt, .log, and .md.
- Automatic recognition of additional common text encodings, including legacy Windows text and recognizable UTF-16 without a byte-order mark.

### Changed

- The file picker makes it easy to open plain text with any extension or no extension. Markdown is shown as source text.

## 1.1.0

### Added

- The Windows Command Prompt icon for the executable, taskbar, and notification area.
- Tray restore and persistent settings for starting in the tray and choosing what the window close button does.

## 1.0.0

### Added

- Portable Windows log reader with a black, Command Prompt-style view and automatic read-only refresh.
- Support for appends, rewrites, truncation, and files replaced during log rotation.
- Pause on scroll or selection, live-end navigation, history pages, find, and copy.
