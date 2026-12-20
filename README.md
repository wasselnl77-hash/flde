# flde

The FreeLFS desktop: a Wayland compositor, panel, settings, lock screen and the services around them, in C. A traditional layout in the spirit of Cinnamon, made for little memory.

Part of [FreeLFS](https://github.com/wasselnl77-hash/freelfs), an independent Linux distribution that ended in December 2026. This repository holds the code on its own,
with its history, for anyone who wants to use it or carry it on. The copy in the FreeLFS repository stays as it was in the last release.

## What is in here

| Folder | What |
|---|---|
| `flcomp` | Wayland compositor |
| `flpanel` | panel, start menu, tray |
| `flsettings` | settings |
| `fltheme` | themes |
| `fllock` | lock screen |
| `flgreet` | login screen |
| `flsplash` | boot splash |
| `flauth` | password prompt (polkit) |
| `flportal` | desktop portal |
| `fldisplay` | screens |
| `flsnap` | btrfs snapshots of the system |
| `snappel` | screenshots and screen recording |
| `flwelcome` | welcome window |
| `flsound` | sounds |
| `flaudio` | choose the sound output |
| `flsocketd` | starts a service when someone connects to its socket |
| `flmount` | drives |
| `fltime` | time settings |
| `flcrash` | the "Something went wrong" screen |
| `flreport` | collects a report for bug hunting |

## Build

Needs:

- `flui` (our toolkit): build and install [flui](https://github.com/wasselnl77-hash/flui) first.
- wayland, wlroots-free: libseat, libinput, libdrm, gbm, EGL/GLES, xkbcommon, xcb; libjpeg, libpng, PipeWire, PAM, dbus-1
- flsplash: the font IBM Plex Sans

```sh
for d in */; do make -C "$d"; done
```

Builds in a clean Fedora 45 container, except flsplash, which stopped at the missing font. (Tested 2026-12-20.)

Most folders have their own README.

## State

Nobody maintains this full time. Issues and pull requests are welcome; if you want to take it over, open an issue.

## License

Apache License 2.0. Keep the [NOTICE](NOTICE) file if you redistribute it.
