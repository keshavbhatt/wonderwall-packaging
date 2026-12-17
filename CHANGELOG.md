# Changelog

What changed in each WonderWall release, newest first. The AppStream metainfo
(`resources/com.ktechpit.wonderwall.metainfo.xml`) carries the same notes for app stores;
`tests/tst_changelog.cpp` checks that both have the project version.

## [9.0.0] - 2026-12-17

WonderWall, rebuilt: faster, lighter, and with its own screens.

### Added
- Discover: top, latest, hot and random wallpapers, and Fits my screen.
- Search with filters for kind, content, colour, size and shape, a history, saved searches,
  and a word on which filter to loosen when nothing is found.
- Favourites and collections, kept on this computer.
- A different wallpaper on each screen, one picture across two screens, and the lock screen,
  where the desktop allows. Undo after each change.
- Auto change at set times of the day or every few minutes, from your library, favourites, a
  collection, a folder or an online search, also while the window is closed.
- A full view with details, colours, similar wallpapers, a slideshow and crop, a strip of
  thumbnails to move through the rest, and a click that hides everything but the picture.
- Select several wallpapers to download them or add them to favourites together.
- Open a wallpaper by dropping or pasting its link.
- Delete from the library puts wallpapers in the trash, with Undo.
- The tray icon keeps auto change at hand: next, previous and pause. WonderWall can start with
  your computer.
- Light and dark looks, an app colour, a larger text size, and keyboard shortcuts for the
  everyday actions.
- An AppImage again, for distributions without the Snap Store or Flathub.

### Changed
- Starts in a moment and uses far less memory.
- Settings in one place, searchable.

### Kept
- Your library, saved searches and settings come along by themselves.

## [8.2.0] - 2026-11-17

WonderWall arrives on the Microsoft Store for Windows, on a faster engine.

### Added
- Windows build on the Microsoft Store.

### Changed
- A faster, up-to-date browser engine (Qt 6.11).

### Fixed
- Smoother, more reliable browsing of the full collection.

## [8.1.0] - 2026-03-14

Enhanced multi download.

### Changed
- Failed tasks are handled and their error is reported correctly.

## [8.0.0] - 2026-03-13

Qt 6 update with improved browsing, library management and UI polish.

### Added
- Search result bookmarking.
- Multi download.
- Download or batch download to a custom folder.
- Better download progress and control.
- Wallpaper preview page, with tag search.
- New context menu with more options, such as Browse similar images and Toggle tags view.
- Crop dialog.
- Library page redesign.
- Sketchy content warning.
- Preferences for the Library view in Settings.
- New status bar with more controls.
- Keyboard shortcuts to toggle full screen.
- New About dialog with debug info.
- Screen picker in Gradient Maker and Contrast Checker.

### Changed
- Preferences.
- Streamlined toolbar without borders.
- Quick access to the source code from the About dialog.
