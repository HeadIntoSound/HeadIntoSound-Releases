# HeadIntoSound releases

HeadIntoSound is audio middleware for games: adaptive music, interactive sound, spatial audio and
acoustics, with an authoring tool and a Unity package. This repository holds **only the release
files** of the Unity package. The source is private.

## Install

1. Download `com.headintosound.middleware-<version>.tgz` from the
   [latest release](../../releases/latest) and put it in your Unity project's `Packages/` folder.
2. In `Packages/manifest.json`, add to `"dependencies"`:
   `"com.headintosound.middleware": "file:com.headintosound.middleware-<version>.tgz"`.
3. Put your licence key file, `headintosound.licence`, in the root of the Unity project (next
   to `Assets/`) and commit it. Without a key, Rebuild Banks refuses to write banks.

Commit the tarball, `manifest.json` and `packages-lock.json` so your whole team gets the same version.
The package's documentation opens from **Help > HeadIntoSound** in the Unity Editor.

## Updates

From 0.21.0 the Unity Editor updates the package itself: once a day it reads this repository's
`latest.json` (one HTTPS GET, nothing sent about you or your project), checks its signature,
installs the new tarball and rebuilds your banks. **Project Settings > HeadIntoSound > Updates**
chooses Automatic, Notify or Off. Projects on 0.19.0 or 0.20.0 update by hand once, as above.

Each release lists its tarball, the tarball's `.sha256` and `latest.json`, the signed feed the
Editor reads. Its release notes are the changelog of that version.

## Terms

Using HeadIntoSound needs a licence: see [LICENSE.md](LICENSE.md). Downloading a release does not
grant one. To ask for a licence, contact HeadIntoSound.
