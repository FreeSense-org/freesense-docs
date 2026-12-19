---
title: Cloud images
description: Run a preinstalled FreeSense 2.0 Development disk image, provisioned with cloud-init.
---

Cloud images are preinstalled FreeSense disks: import one into your hypervisor instead of running the installer. Each
build publishes a UFS and a ZFS image as raw, QCOW2 and VMDK, compressed with xz (see
[Download and verify](/getting-started/download/)). The disks are 16 GiB (UFS) and 32 GiB (ZFS); the root file system
grows to the size of a larger disk on the first boot.

The images are tested with QEMU/KVM, including Proxmox-style network configuration and a VMware-like SATA disk. The QEMU
guest agent and open-vm-tools are included.

## Import

Decompress the image first, for example `xz -dk FreeSense-<build>-amd64-zfs.qcow2.xz`. Then import it:

- **Proxmox:** `qm importdisk <vmid> FreeSense-<build>-amd64-zfs.qcow2 <storage>`, attach it, and add a cloud-init
  drive with your SSH key.
- **QEMU/KVM, OpenStack:** use the QCOW2 or raw disk with a cloud-init NoCloud or config drive.
- **VMware:** use the VMDK.

## Provisioning with cloud-init

There is no default password. On the first boot cloud-init applies:

- `hostname` or `fqdn`, and `timezone`;
- `ssh_authorized_keys`: the keys of the user `admin`.

Sign in over SSH as `admin` with your key. This opens the console menu: set a password there (option 18) before you use
the WebUI.

A `freesense` section in the user data sets FreeSense specifics:

```yaml
#cloud-config
hostname: fs2-lab
ssh_authorized_keys:
  - ssh-ed25519 AAAA... you@example
freesense:
  interfaces:
    wan: vtnet0
    lan: vtnet1
  management_cidrs:
    - 192.0.2.0/24
```

## Interfaces

Without a `freesense.interfaces` map, the interface with the default route becomes WAN, the next one LAN, then OPT1 and
so on. Without a gateway, the first interface that gets an address by DHCP or SLAAC is WAN.

With a single interface, the image is reachable only over SSH, from `management_cidrs` or else from private networks,
and the WebUI is off.
