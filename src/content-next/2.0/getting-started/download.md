---
title: Download and verify
description: Download the newest FreeSense 2.0 Development installer or cloud image and verify its SHA-256 sum.
---

The newest build is always on [freesense.org/2.0](https://freesense.org/2.0/). The files are on
`downloads.freesense.org/v2/releases/devel/<build ID>/`. Each build keeps its own folder, and a published file never
changes.

## What is published

| File | Use |
| --- | --- |
| `FreeSense-<build>-amd64.iso` | Installer for bare metal and virtual machines (UEFI or BIOS). |
| `FreeSense-<build>-amd64-ufs.raw.xz`, `-zfs.raw.xz` | Preinstalled raw disk, UFS or ZFS root. |
| `FreeSense-<build>-amd64-ufs.qcow2.xz`, `-zfs.qcow2.xz` | The same as QCOW2, for Proxmox, QEMU/KVM and OpenStack. |
| `FreeSense-<build>-amd64-ufs.vmdk.xz`, `-zfs.vmdk.xz` | The same as VMDK, for VMware. |
| `SHA256SUMS` | The SHA-256 sum of every file. |
| `CHANGES.md` | What changed since the build before. |
| `manifest.json` | The exact sources and packages of the build. |

`https://downloads.freesense.org/v2/releases/devel/latest.json` names the newest build, for scripts.

Builds are amd64 only.

## Verify the download

Download `SHA256SUMS` from the same folder and check the file against it.

On FreeBSD or Linux:

```sh
sha256sum --ignore-missing -c SHA256SUMS
```

On macOS, `shasum -a 256 -c SHA256SUMS --ignore-missing`. On Windows PowerShell, compare the output of
`Get-FileHash .\FreeSense-<build>-amd64.iso` with the line for that file in `SHA256SUMS`.

Only use a file whose sum matches.

