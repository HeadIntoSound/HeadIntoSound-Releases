# HeadIntoSound releases

HeadIntoSound is audio middleware for games: adaptive music, interactive sound, spatial audio and
acoustics, with an authoring tool, a Unity package and a Godot addon. This repository holds **only
the release files** of the Unity package and the Godot addon.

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

The zip's `README.md` is the full guide. The Godot addon does not update itself: a new version is
a new zip.

## Updates (Unity)

From 0.21.0 the Unity Editor updates the package itself: once a day it reads this repository's
`latest.json` (one HTTPS GET, nothing sent about you or your project), checks its signature,
installs the new tarball and rebuilds your banks. **Project Settings > HeadIntoSound > Updates**
chooses Automatic, Notify or Off. Projects on 0.19.0 or 0.20.0 update by hand once, as above.

Each release lists the Unity tarball, the Godot zip (from 0.24.1), their `.sha256` files and
`latest.json`, the signed feed the Unity Editor reads. Its release notes are the changelog of that
version.

## Terms

Using HeadIntoSound needs a licence: see [LICENSE.md](LICENSE.md). Downloading a release does not
grant one. To ask for a licence, send an email to contact@lucasrodas.com.
