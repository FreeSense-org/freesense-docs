---
title: Installation
description: Install FreeSense 2.0 Development from the installer ISO on UFS or ZFS.
---

The installer ISO installs FreeSense on bare metal or in a virtual machine. For a preinstalled disk, see
[Cloud images](/getting-started/cloud-images/).

## Requirements

- An amd64 machine or virtual machine, UEFI or BIOS.
- A disk of at least 8 GiB.
- One network interface for a single-interface appliance, or two for WAN and LAN.
- 2.0 is tested in virtual machines with 3 to 4 GB of memory.

Installing erases the disks you choose.

## The installer menu

Boot the ISO. The installer shows *Welcome to FreeSense* with these choices:

1. **Install FreeSense:** the guided installation below.
2. **Install from settings on a USB key:** install and take the configuration from a backup on a USB key.
3. **Recover settings from an old install:** look for a FreeSense, pfSense or OPNsense configuration on the disks and
   take it over.
4. **Rescue Shell**
5. **Reboot**
6. **Power off**

## Guided installation

The installer asks one step at a time. Each step has a default.

1. **Disks:** the disk or disks to install on.
2. **File system:** ZFS (the default with one disk) or UFS. With more disks: UFS gmirror, or ZFS mirror, RAID10 or
   RAID-Z1 to Z3.
3. **Swap:** the size in MiB, 1024 by default.
4. **Storage options:** keep the defaults, or choose disk encryption (GELI), encrypted or mirrored swap, the boot scheme,
   the ZFS pool name, 4K sectors and the size of the EFI partition.
5. **System:** host name (`FreeSense`), domain (`home.arpa`), time zone (`Etc/UTC`) and DNS servers.
6. **WAN:** the interface, DHCP or a static address, and DHCPv6 or no IPv6.
7. **LAN:** the interface, or *No LAN*. The LAN address (`192.168.1.1/24` by default), and whether to run a DHCP server
   with its range. With a single interface, the installer offers a single-interface appliance.
8. **WebUI:** on the LAN over HTTPS (port 443 by default), or disabled.
9. **Console:** screen and serial port (the default), screen only, or serial port only.
10. **Administrator password:** the password of the user `admin`, 8 to 72 characters.
11. **Review:** check the summary and type `INSTALL` to start.

When it is done, remove the installation medium and reboot. Continue with [First boot](/getting-started/first-boot/).

## Unattended installation

`freesense-install install --config FILE --yes` installs from a JSON file without questions, for example from the
Rescue Shell. `freesense-install plan --config FILE` shows what it would do. A minimal file:

```json
{
  "storage": {"disks": ["da0"], "filesystem": "zfs", "swap": 1024},
  "settings": {
    "version": 1,
    "hostname": "fs2-lab",
    "wan": {"device": "vtnet0"},
    "lan": {"device": "vtnet1", "address": "192.168.1.1", "prefix": 24, "dhcp": true}
  },
  "repository": "file:///media/repo",
  "console": "both",
  "admin_password": "choose-a-password"
}
```

The LAN address has no default in a file: give it, or `"lan": null` for no LAN. Remove the file after the installation:
it holds the password in plain text. `admin_password_hash` takes a password hash instead.
