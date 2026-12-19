---
title: How builds are made
description: How a FreeSense 2.0 Development build is made, signed, tested and published.
---

Every 2.0 build comes out of the same signed pipeline. Nothing is uploaded by hand.

## From a change to a download

1. A change is merged on the `2.0` branches of the FreeSense repositories on GitHub.
2. The builder builds the System, the Optional Packages, the installer ISO and the cloud images.
3. Each image is booted in a test VM. A build that fails its tests is not published.
4. The package repositories and the update channel are signed. The images are published with their SHA-256 sums on
   [freesense.org/2.0](https://freesense.org/2.0/), which always offers the newest build.

Each build is published once under its own build ID, `2.0.0-dev.YYYYMMDD.N`, and is never changed afterwards.

## A pinned base

2.0 is built on a pinned set of FreeBSD 16 base packages, kept in our own mirror, with our own kernel configuration. A
build never depends on what FreeBSD publishes that day. Every build records the exact sources it was made from in its
`manifest.json`, and lists what changed since the build before in its `CHANGES.md`.

The pin lasts 30 days. Then the builder takes FreeBSD's newest base set, builds the packages for it and proposes the new
pin, which is reviewed like any other change. A pin can also be renewed earlier by hand, for example for a security fix.

## Our own package farm

Every third-party package a build installs (PHP 8.6 and its extensions, Kea, strongSwan and the rest) is built by us,
with poudriere, from a pinned ports tree on exactly the pinned base. The farm signs its repository with its own key, and
a build installs a package only when its checksum matches that signed catalogue. A security release such as a new PHP
version reaches 2.0 as soon as the farm has built it, without waiting for FreeBSD's package builders.

## Signing

- The farm key signs the third-party packages the build takes in.
- The 2.0 package key signs the System and Optional Packages repositories that devices install from.
- Update channels and release manifests are signed and checked against a trust root that ships in the image.
