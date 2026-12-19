---
title: First boot
description: The FreeSense 2.0 console menu, the WebUI on the LAN, and signing in.
---

## The console

After boot, the console shows **FreeSense / Appliance overview**: the assigned interfaces, their addresses and the
routes. Below it is the menu. Entries that do not apply on that appliance are marked `*`.

| | | | |
| --- | --- | --- | --- |
| 0 | Logout | 10 | Filter logs |
| 1 | Assign interfaces | 11 | Restart WebUI |
| 2 | Set interface IP address | 12 | Administration tools |
| 3 | WebUI and pairing | 13 | Update system |
| 4 | Factory reset | 14 | Manage SSH |
| 5 | Reboot | 15 | Restore configuration |
| 6 | Power off | 16 | Restart PHP-FPM |
| 7 | Ping host | 17 | Fleet management |
| 8 | Maintenance shell | 18 | Administrator password |
| 9 | Packet filter states | | |

## The WebUI

From a computer on the LAN, open `https://<LAN address>/` (with the installer defaults,
`https://192.168.1.1/`). The certificate is self-signed at first: check it before you accept it. Option 3 of the
console, *WebUI and pairing*, helps to verify it.

Sign in as `admin` with the password chosen during the installation. When two-factor authentication is set up, the
WebUI then asks for the 6-digit code from your authenticator app, or a recovery code.

## Next steps

- Check the version on the dashboard's System widget: it shows the build ID.
- Read [What works today](/status/) before you rely on a feature.
- Keep the appliance updated: see [Updates](/updates/).
