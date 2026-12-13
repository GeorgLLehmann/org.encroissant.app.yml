# org.encroissant.app

Unofficial Flatpak packaging for [En Croissant](https://encroissant.org), a chess toolkit and GUI.

This repository only contains the packaging. It is not affiliated with the En Croissant project. The Flatpak repackages the official `amd64` deb release, so no source code of En Croissant is built here. Report problems in the application itself to the [upstream project](https://github.com/franciscoBSalgueiro/en-croissant). En Croissant is licensed under GPL-3.0.

## Install

Pushing a tag that starts with `v` builds the bundle and attaches `en-croissant.flatpak` to a [release](../../releases). This fork has not published a release yet, so build it yourself (see below) or take the bundle from a release once one exists:

```sh
flatpak install --user en-croissant.flatpak
flatpak run org.encroissant.app
```

Only `x86_64` is supported, because upstream publishes no Linux ARM64 build.

## Build

You need `flatpak-builder` and the GNOME 51 runtime and SDK from Flathub:

```sh
flatpak install flathub org.gnome.Platform//51 org.gnome.Sdk//51
flatpak-builder --user --install --force-clean build-dir org.encroissant.app.yml
flatpak run org.encroissant.app
```

## Sandbox

The app can use the network, Wayland and X11, audio, and GPU acceleration. It can create and use the folder `~/Documents/EnCroissant`. It has no other access to your files.

## Update to a new version

Change the `url` and the `sha256` of the deb in `org.encroissant.app.yml`. The build commands use a fixed file name and need no change.

## Sources

- Application: <https://github.com/franciscoBSalgueiro/en-croissant>
- Original packaging this fork started from: <https://github.com/GeorgLLehmann/org.encroissant.app.yml>
