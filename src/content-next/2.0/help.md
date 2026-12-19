---
title: Report a problem
description: How to report a problem with a FreeSense 2.0 Development build, and where security problems go.
---

2.0 Development builds are experimental and unsupported, and we want to hear what breaks.

## Bugs

Open an issue on [GitHub](https://github.com/FreeSense-org/freesense/issues) and include:

- the **build ID**, for example `2.0.0-dev.20261219.17`. It is in `/etc/version`, on the dashboard's System widget, and
  in the name of the ISO or image you installed;
- whether you installed from the ISO or a cloud image, with UFS or ZFS, and on which hypervisor or hardware;
- what you did, what you expected, and what happened, with the relevant log lines.

## Security problems

Do not open a public issue for a security problem. Report it through the
[security site](https://security.freesense.org).

## Production

For a firewall that protects a real network, use [Stable 1.1](/) instead.
