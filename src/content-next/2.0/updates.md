---
title: Updates
description: How a FreeSense 2.0 Development appliance updates, which channels exist, and how to import a 1.2 configuration.
---

## Update an appliance

- **WebUI:** System › Update. Update Settings chooses the channel.
- **Console:** option 13, *Update system*.
- **Shell:** `freesense-update check`, then `freesense-update apply`. `freesense-update status` shows the state.

An update is installed into a new boot environment and is used from the next boot. If the new boot environment does
not work, boot the previous one: nothing in it was changed.

## Channels

| Channel | What it carries |
| --- | --- |
| `test` | Every published 2.0 Development build. |
| `devel` | Builds that were tested on lab devices and promoted with the owner's signature. |

Each channel is a signed document on `pkg2.freesense.org`. The appliance checks it against the trust root in
`/usr/share/keys/freesense/` and refuses an unsigned, altered or older channel.

## No upgrade from 1.1 or 1.2

2.0 is installed fresh. 1.1 and 1.2 systems are never offered 2.0 as an update.

## Import a 1.2 configuration

A configuration backup from Development 1.2 can be imported. Anything 2.0 cannot carry over is listed item by item
before you decide; nothing changes silently.

- **WebUI:** Diagnostics › Backup & Restore › *Import 1.2*.
- **Installer:** *Install from settings on a USB key*, or *Recover settings from an old install*.
- **Shell:** `freesense-config import < config.xml`. Add `--without-unsupported` to import while leaving out what 2.0
  cannot carry over.
