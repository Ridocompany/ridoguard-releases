![RidoGuard](banner.png)

# RidoGuard downloads

Public download host for [RidoGuard](https://ridoco.com/ridoit/ridoguard), a Windows
privacy and security tool by [Ridoco](https://ridoco.com).

## Install

    winget install RidoIT.RidoGuard

Or [download the latest release](https://github.com/Ridocompany/ridoguard-releases/releases/latest) directly. That link always resolves to the newest version. What changed in each version is in the [changelog](CHANGELOG.md).

RidoGuard turns off telemetry, blocks the Windows telemetry service and its helper programs in
the firewall, hardens DNS and trims background services. Applying a profile, removing preinstalled apps and changing service presets
are written to an audit log and can be undone with the command line rollback.

## Why this repository exists

It holds published builds only. The source is private. Downloads live here, fetchable
without an account, and the winget package manifest points at this repository.

Every release ships a `SHA256SUMS` file. Verify before running, substituting the version you
downloaded:

    certutil -hashfile RidoGuard-Setup-<version>.exe SHA256

## Signing

Builds are not code-signed yet, so Windows SmartScreen warns on first run. Check the file against
the published SHA256 before you run it.

Updates are signed since 1.3.9. From that version on, RidoGuard installs an update only when its signature is valid.

## Issues and support

Report problems through [ridoco.com](https://ridoco.com). This repository carries no source and
does not track issues.

---

Copyright Ridoco. KVK 95439609. All rights reserved.
