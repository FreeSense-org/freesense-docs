---
title: What works today
description: What FreeSense 2.0 Development does on an installed appliance today, and what is still missing.
---

FreeSense 2.0 aims to do what FreeSense 1.2 does, with the same settings and pages, on our own code. Until it gets there,
this page says where it stands. "Verified" means tested on an installed amd64 appliance.

## Verified on an installed appliance

- Routing and NAT to the internet after a cold boot, with a static or DHCP WAN.
- DHCP on the LAN (Kea) and the DNS resolver.
- Firewall rules: ordered, floating and IPv6 rules, aliases, port forwards and 1:1 NAT, with the firewall logs.
- Every rule set is checked by pf before it is applied, and the previous policy can be restored.
- Static IPv6 and WireGuard.
- UFS and ZFS installs, including boot environments and rolling back to the previous one.

## Built, not yet tested on an appliance

Many newer pages are implemented but have not been through an appliance test yet, among them IPsec, OpenVPN, PPP and most
Optional Packages. Expect problems there, and [tell us](/help/) what you find.

## Not there yet

- Multi-WAN and policy routing.
- Bogon network filtering.
- A DHCPv6 server and prefix delegation (not tested in the lab).
- CARP and high availability.
- arm64: builds are amd64 only.
- An in-place upgrade from 1.1 or 1.2. 2.0 is installed fresh; a 1.2 configuration can be [imported](/updates/#import-a-12-configuration).
