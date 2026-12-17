<p align="center"><img src="icon.png" alt="WonderWall" width="128"></p>

# WonderWall: 4K wallpapers for Linux and Windows, set and changed by themselves

WonderWall is a wallpaper app that finds HD, 4K, ultra HD and 8K wallpapers, sets them as your
desktop background and lock screen, and changes them by itself. A wallpaper downloader, a
wallpaper changer and a wallpaper manager in one window: browse, search by color, size or shape,
keep what you like, and let a new wallpaper arrive every few minutes or at set times of the day.

<p align="center">
  <a href="https://snapcraft.io/wonderwall"><img src="screenshots/badges/snap-store.png" alt="Get it from the Snap Store" height="56"></a>
  <a href="https://flathub.org/apps/com.ktechpit.wonderwall"><img src="screenshots/badges/flathub.png" alt="Get it on Flathub" height="56"></a>
  <a href="https://apps.microsoft.com/detail/9NGNL36NR0FT"><img src="screenshots/badges/microsoft-store.png" alt="Get it from Microsoft" height="56"></a>
  <a href="https://aur.archlinux.org/packages/wonderwall"><img src="screenshots/badges/aur.png" alt="Get it from the AUR" height="56"></a>
  <a href="https://github.com/keshavbhatt/wonderwall-packaging/releases/latest"><img src="screenshots/badges/appimage.png" alt="Download as an AppImage" height="56"></a>
</p>

<!-- screenshots:lead:begin -->
![Thousands of 4K wallpapers](screenshots/store/01-discover.png)

<p align="center">Discover the top, the latest and the trending 4K wallpapers of the day, the week or the month, with the size on every one.</p>
<!-- screenshots:lead:end -->

## Install

### Snap Store

On Ubuntu and on any distribution with [snap](https://snapcraft.io/docs/installing-snapd):

```sh
sudo snap install wonderwall
```

### Flathub

On any distribution with [Flatpak](https://flathub.org/setup):

```sh
flatpak install flathub com.ktechpit.wonderwall
```

### Microsoft Store

On Windows 10 and 11, from the [Microsoft Store](https://apps.microsoft.com/detail/9NGNL36NR0FT).

### Arch Linux

From the [AUR](https://aur.archlinux.org/packages/wonderwall), with your AUR helper:

```sh
yay -S wonderwall
```

### AppImage

Without any of these, download the AppImage, `wonderwall-<version>-x86_64.AppImage`, from the
[latest release](https://github.com/keshavbhatt/wonderwall-packaging/releases/latest), then:

```sh
chmod +x wonderwall-*-x86_64.AppImage
./wonderwall-*-x86_64.AppImage
```

It runs on distributions from 2022 on (x86_64) and needs nothing installed. It does not update
itself: download the new file when a release appears.

Then start WonderWall from the applications menu, or run `wonderwall`. The Snap Store, Flathub
and the Microsoft Store keep it up to date by themselves.

## Features

- **Find wallpapers:** the top, latest, hot and random wallpapers, and only those that fit your
  screen. Search by words and tags, by color, by resolution from HD and Full HD to QHD, 4K and
  8K, and by aspect ratio for wide, ultrawide, dual monitor and phone screens. General, anime
  and people wallpapers, a search history and saved searches.
- **Similar wallpapers** from any picture; a click on one of its colors or tags searches for more.
- **See every wallpaper whole:** a full screen viewer with a thumbnail strip, zoom up to 800%,
  details, colors and tags, and a slideshow at the speed you pick. A click hides the controls
  and leaves only the picture.
- **Set it the way your desktop allows:** fill, fit, stretch, center, tile or span, on the
  desktop, the lock screen or both. A different wallpaper on each screen, or one picture across
  two. Crop to the shape of your screen first, and Undo brings back the wallpaper you had.
- **Auto change:** a new wallpaper every minute, every few hours, once a day or at up to four
  set times of the day, from your library, your favorites, a collection, a folder, or an online
  search that downloads new wallpapers as it goes. It runs from the tray while the window is
  closed and starts at login.
- **Your collection:** downloads in full resolution to a library that works offline, favorites
  and collections, saved searches and the wallpapers you opened lately, all on your computer.
- **Light and dark**, twelve app colors and a larger text size; keyboard shortcuts throughout.
- **Every desktop:** KDE Plasma, GNOME, Xfce, Cinnamon, MATE, LXQt, Budgie, COSMIC, Deepin,
  Pantheon, Unity, Hyprland and Sway, with feh and pywal, on X11 and Wayland, and Windows.

Coming from WonderWall 8? Your settings, saved searches and library come along by themselves.

## Screenshots

<!-- screenshots:begin -->
| | |
|---|---|
| ![See every detail before you set it](screenshots/store/02-viewer.png)<br>Open any wallpaper full size with its colours and tags, browse the rest from the strip below, and find similar ones. | ![Find wallpapers by colour](screenshots/store/03-colour.png)<br>Search wallpapers by colour, size and shape, only those that fit your screen, and save a search to come back to. |
| ![Set it on every screen](screenshots/store/04-set.png)<br>Set a wallpaper on every screen, on one screen, or as one picture across all of them, in the fit you choose, and undo it in one click. | ![A new wallpaper by itself](screenshots/store/05-auto-change.png)<br>Auto change: a new wallpaper every so often or at set times, from your library, your favourites, a folder or a search. |
| ![Your wallpapers, offline](screenshots/store/06-library.png)<br>Every wallpaper you downloaded in one offline library, newest first. Light and dark follow your desktop. | |
<!-- screenshots:end -->

## Help

- [What is new](CHANGELOG.md)
- Found a bug or miss something? [Open an issue](https://github.com/keshavbhatt/wonderwall-packaging/issues),
  or use Report a problem in the app's menu.
