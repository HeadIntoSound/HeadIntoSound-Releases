# HeadIntoSound releases

HeadIntoSound is audio middleware for games: adaptive music, interactive sound, spatial audio and
acoustics, with an authoring tool. It works in Unity, Godot, LÖVE and, through a C/C++ SDK, in your
own engine. This repository holds **only the release files**.

| Your engine | File in the [latest release](../../releases/latest) | Works on |
|---|---|---|
| [Unity](#install-unity) 6 or later | `com.headintosound.middleware-<version>.tgz` | Editor on Windows x64 and macOS; games for Windows, macOS, Android and iOS |
| [Godot](#install-godot) 4.4 or later | `HeadIntoSound-Godot-<version>.zip` | Windows x64 (first version) |
| [LÖVE](#install-löve) 11.5 | `HeadIntoSound-LOVE-<version>.zip` | Windows x64 (first version) |
| [Any other engine](#install-cc-sdk), C or C++ | `HeadIntoSound-SDK-<version>.zip` | Windows x64; Android, macOS and Linux libraries are included but no game has used them yet |

All of them need a **licence key** (`headintosound.licence`, one per game) to build sound banks.
Playing banks that are already built needs no key. The authoring tool needs
[Node.js](https://nodejs.org) 20 or later.

## Install (Unity)

1. Download `com.headintosound.middleware-<version>.tgz` from the
   [latest release](../../releases/latest) and put it in your Unity project's `Packages/` folder.
2. In `Packages/manifest.json`, add to `"dependencies"`:
   `"com.headintosound.middleware": "file:com.headintosound.middleware-<version>.tgz"`.
3. Put your licence key file, `headintosound.licence`, in the root of the Unity project (next
   to `Assets/`) and commit it. Without a key, Rebuild Banks refuses to write banks.

Commit the tarball, `manifest.json` and `packages-lock.json` so your whole team gets the same version.
The package's documentation opens from **Help > HeadIntoSound** in the Unity Editor.

## Install (Godot)

A first version: Godot 4.4 or later, Windows x64 only for now.

1. Download `HeadIntoSound-Godot-<version>.zip` from the [latest release](../../releases/latest)
   and unzip it. It is a small demo project with the addon in `addons/headintosound`.
2. Put your licence key file, `headintosound.licence`, in the Godot project folder (next to
   `project.godot`). Without a key, Build Banks refuses to write banks.
3. To try the demo: import the unzipped folder in Godot, run **Project > Tools > HeadIntoSound:
   Create Sound Project** once, and press Play. To use it in your own project: copy
   `addons/headintosound` into your project's `addons/` folder, enable **HeadIntoSound** in
   **Project Settings > Plugins**, and run **Create Sound Project**.

The zip's `README.md` is the full guide.

## Install (LÖVE)

1. Download `HeadIntoSound-LOVE-<version>.zip` from the [latest release](../../releases/latest)
   and unzip it. It is a small demo with the module in the `headintosound` folder.
2. Put your licence key file, `headintosound.licence`, in the unzipped folder (next to `main.lua`).
3. To try the demo: double-click `headintosound\Build Banks.cmd` once, then drag the folder onto
   `love.exe`. To use it in your own game: copy the `headintosound` folder next to your `main.lua`,
   **without** `headintosound\project` (the demo's sounds), and run
   `headintosound\Create Sound Project.cmd`.

The zip's `README.md` is the full guide, with the first sound and how to ship the game.

## Install (C/C++ SDK)

1. Download `HeadIntoSound-SDK-<version>.zip` from the [latest release](../../releases/latest) and
   unzip it. It holds the C API (`his.h`), the libraries, the command-line tools and an example.
2. Put your licence key file, `headintosound.licence`, in your sound project's folder or any folder
   above it.
3. With CMake: `find_package(HeadIntoSound REQUIRED)` and link `HeadIntoSound::his`.

`docs/engine-integration.md` in the zip is the full guide, and also covers building without CMake.

## Updates (Unity)

From 0.21.0 the Unity Editor updates the package itself. When it opens, and at most once every 24
hours, it reads this repository's `latest.json` (one HTTPS GET, nothing sent about you or your project), checks its signature,
installs the new tarball and rebuilds your banks. **Project Settings > HeadIntoSound > Updates**
chooses Automatic, Notify or Off, and its **Check Now** button checks right away. Projects on 0.19.0 or 0.20.0 update by hand once, as above.

The Godot, LÖVE and SDK zips do not update themselves: a new version is a new zip.

Each release lists the Unity tarball, the Godot zip (from 0.24.1), the LÖVE and SDK zips (from
0.25.0), their `.sha256` files and `latest.json`, the signed feed the Unity Editor reads. Its
release notes are the changelog of that version.

## Terms

Using HeadIntoSound needs a licence: see [LICENSE.md](LICENSE.md). Downloading a release does not
grant one. To ask for a licence, send an email to contact@lucasrodas.com.
