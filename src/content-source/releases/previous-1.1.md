---
title: Previous 1.1 releases
description: Release notes for FreeSense 1.1.0 to 1.1.21, the earlier releases of the 1.1 Stable line, and the release numbers 1.1.6 to 1.1.8 and 1.1.13 to 1.1.20 that were withdrawn before release.
---

These are the release notes of the earlier 1.1 Stable releases, newest first. The current release
is [FreeSense 1.1.22](/releases/1.1.22/); it contains every change listed here.

| Release | Date | Summary |
| --- | --- | --- |
| [1.1.21](#freesense-1121) | 2026-12-18 | **Security release**: fixes from the security review of 2026-12-16, PHP 8.5.14 and a newer FreeBSD snapshot; check RADIUS VPN rules, OCSP, SNMP, ACME and the Web Gateway after updating |
| 1.1.13 to 1.1.20 | 2026-11-17 to 2026-12-18 | **Withdrawn before release**, never published; included in 1.1.21 · see [below](#withdrawn-before-release) |
| [1.1.12](#freesense-1112) | 2026-11-01 | Two-row top bar and 1200 px default page width, notifications panel, WebUI hardening; Telegraf, ThreatShield, CrowdSec and package Configure link fixes |
| [1.1.11](#freesense-1111) | 2026-10-23 | Supersedes 1.1.10 (same PHP 8.5.12 fix); cloud images are back, with the VMware tools |
| [1.1.10](#freesense-1110) | 2026-10-22 | **Security patch**: PHP 8.5.12 fixes two critical remote code execution flaws (CVE-2026-109618, CVE-2026-109619); WebUI hardening; HAProxy 3.4.7; VXLAN and cloud image fixes |
| [1.1.9](#freesense-119) | 2026-10-17 | RADIUS works on PHP 8.5; boot environments of older releases locked in the WebUI; PHP 8 fixes across the WebUI and Optional Packages; serial-console installs |
| 1.1.6 to 1.1.8 | 2026-10-15 to 2026-10-17 | **Withdrawn before release**, never published · see [below](#withdrawn-before-release) |
| [1.1.5](#freesense-115) | 2026-10-14 | Updates and package changes work again on 1.1.1 and later (one console command first); the update window opens at once; Threat Shield save and map fixes |
| [1.1.4](#freesense-114) | 2026-10-14 | **Withdrawn**, superseded by 1.1.5 · Threat Shield 1.1.0: GeoIP and DNS redirection work, IP threat lists, inbound protection, threat map |
| [1.1.3](#freesense-113) | 2026-10-14 | Multi-line settings keep their line breaks; Threat Shield settings and query log; no stray VLAN interfaces |
| [1.1.2](#freesense-112) | 2026-10-14 | Tailscale and WireGuard keys kept out of logs and process lists |
| [1.1.1](#freesense-111) | October 2026 | Adds arm64 (generic UEFI installer); amd64 code unchanged from 1.1.0 |
| [1.1.0](#freesense-110) | 2026-10-13 | First 1.1 Stable release · [What's new in 1.1](/releases/whats-new-1.1/) |

Release notes for the 1.0.x line are in the [frozen 1.0 documentation](/1.0/).

## Withdrawn before release

The numbers **1.1.13 to 1.1.20** were used by release candidates of the patch after 1.1.12. None of
them reached the Stable channel, so no system ever installed them. Their changes ship in
[1.1.21](#freesense-1121), and a system on 1.1.12 updates straight to 1.1.21. The
[1.1.21 release notes](#why-there-was-no-1113-to-1120) explain why the numbers were
skipped: FreeBSD changed how it ships its base system, PHP and other projects published security
releases in quick succession, and a security review added fixes.

The numbers **1.1.6, 1.1.7 and 1.1.8** were test builds of the next patch. Each was withdrawn
before it was published, so no system ever installed them, and its changes ship in
[1.1.9](#freesense-119). A version number is never reused.

- **1.1.6** was replaced so that security fixes merged after it was locked could ship in the same
  release.
- **1.1.7** passed its upgrade test but was replaced so that the PHP 8 fixes merged afterwards could
  ship with it.
- **1.1.8** failed its upgrade test: the changed Optional Packages and Status Monitoring kept their
  old version numbers, so updated systems would not have received the fixes.

## FreeSense 1.1.21

| | |
| --- | --- |
| **Released** | 2026-12-18 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.21-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `29168dee`, `osversion` 1600033 |
| **FreeSense source** | `a3d5397` |
| **System ports** | `7cc4631` |
| **Optional packages** | `e471cb0` |
| **Previous release** | [1.1.12](#freesense-1112) |

The release lock is `config/releases/1.1.21.json` in the `freesense-os-base` repository. It moves the
FreeBSD platform to the snapshot of 2026-12-14 and all three FreeSense repositories to their
`RELENG_1_1` heads. Every published 1.1 release is tagged `v1.1.N` in those repositories.

1.1.21 is a **security release**. It supersedes 1.1.12. **1.1.12 is not withdrawn**, but every 1.1
system should update. Older release notes follow on this page.

### Why there was no 1.1.13 to 1.1.20

Those numbers were used by builds that were never released, so no system runs them, and a
system on 1.1.12 updates straight to 1.1.21. A version number is never used twice, so every build
that did not ship used up its number. Between 1.1.12 and 1.1.21 the ground moved several times:

- **FreeBSD changed how it ships its base system.** In November 2026 FreeBSD stopped publishing the
  `base.txz` snapshot archives and now delivers the base system only as packages (pkgbase). The
  FreeSense build now makes its FreeBSD platform from those packages.
- **The FreeBSD snapshot moved on.** A release builds from one FreeBSD snapshot and its package
  mirrors, and a snapshot is used for about two weeks. A candidate still building when its
  snapshot expired, or that needed new mirrors, was built again under a new number.
- **PHP released two security updates in four weeks:** 8.5.13 on 2026-11-19 and 8.5.14 on
  2026-12-17. 1.1.20 had passed its upgrade test with 8.5.13 and was replaced the next day so that
  this release carries 8.5.14.
- **Other security releases in the same weeks:** strongSwan, OpenVPN, syslog-ng, FreeRADIUS, nginx
  and Unbound. Each one FreeSense took in meant new package mirrors and a new candidate.
- **The security review of 2026-12-16** added fixes that had to be in the release before it was
  published.
- **Build problems** on the way (a source patch that no longer applied, an arm64 upload that took
  longer than its credential lasted, a tool missing from the build environment) were fixed, and
  the candidate was built again.

### Before you update in 1.1.21

- Export a configuration backup (**Diagnostics → Backup & Restore**) and keep console access, as
  for every release.
- Read [What to check after updating](#what-to-check-after-updating-in-1121). Several security fixes make
  FreeSense stricter: a VPN login, an SNMP request or a proxy request that worked before can now be
  refused on purpose.
- If you use the ACME package and send the system log to another server, plan to replace your DNS
  provider credentials (see [ACME](#optional-packages)).
- **1.1 firewalls that show Development builds.** A firewall on which no update channel was ever
  saved (for example one installed from a cloud image) followed the Development channel. If
  **System → Update** on a 1.1 firewall offers a `1.2.0-DEVELOPMENT` version although you never
  chose Development, open **System → Update → Update Settings**, select **Stable**, save, and then
  update to 1.1.21. From 1.1.21 such a firewall stays on Stable by itself. A firewall that already
  installed a Development build stays on 1.2; the update does not move it back.

### What changed in 1.1.21

#### Security review of 2026-12-16

Several reviewers checked FreeSense 1.1 and 1.2 against the issues announced for pfSense, the known
CVEs of the software FreeSense ships, and the code itself. No way was found for someone without a
login to take over the firewall. These issues were fixed:

- **VPN rules from a RADIUS server are applied again.** Sites that give VPN users their own
  firewall rules from RADIUS (Cisco-AVPair ACLs, for OpenVPN and IPsec) did not get those rules:
  they were silently left out. They are applied again, and a login whose rules cannot be read is
  refused.
- **OpenVPN checks OCSP answers strictly.** OpenVPN accepted a certificate status (OCSP) answer that
  was not verified or no longer current. Only a verified, current "good" answer is accepted now;
  otherwise the login is refused.
- **Captive portal.** One voucher could be counted again and again for unlimited time; it now counts
  once per login. The default logout page and the redirect address are escaped.
- **Firewall logging.** `filterlog` could read past the end of a malformed packet. It now checks
  every length (tested with 3 million random packets).
- **Host name aliases keep their addresses.** `filterdns` emptied a host name alias when a DNS lookup
  failed. The alias now keeps its addresses unless the name really does not exist.
- **Local accounts and limited WebUI users.** Several ways for them to gain root were closed: system
  files are no longer written through names that other users control (user SSH keys and home files,
  the wireless setup script, gateway monitor files, configuration restore temporary files, the
  Unbound Python module), `mpd.conf` has private permissions, and only root can send events to the
  reload service. The setup and OpenVPN wizards and the PPP settings check every value. The status
  page no longer shows the backup and notification passwords.
- **REST API.** Per-log privileges apply, and deleting notices or changing port forwards needs the
  same privileges as in the WebUI. LDAP group filters are escaped.

#### Security fixes prepared since 1.1.12

These were made for the cancelled candidates 1.1.13 to 1.1.20 and ship for the first time in 1.1.21.

- **WebUI, REST API and XML-RPC privilege checks** (pfSense-SA-26_22, CVE-2026-111215,
  CVE-2026-111234). XML-RPC accepts only root or a user with the HA sync privilege. Users with
  **Deny Config Write** can no longer install, remove or update packages or the system. Changing the
  HA sync peer or user name asks for the sync password again. One request guard (lockout, DNS
  rebinding and Referer checks) runs for every WebUI page.
- **Directory accounts never get local administrator rights.** An LDAP or RADIUS login that uses the
  name of a privileged local account is refused for the WebUI and XML-RPC. The local password still
  works, and directory accounts with other names work as before.
- **Account changes end older sessions.** Disabling an account, letting it expire, changing its
  expiry date or changing its password ends that account's earlier WebUI, widget and REST API
  sessions. Enabling the account again does not bring them back. API keys keep their own lifecycle.
- **Values are checked where they are used** (CVE-2026-111216 to CVE-2026-111232): PPP, IPsec,
  CARP, cron, Dynamic DNS, DHCP client and restore values, also when they come from a restored or
  synchronised configuration. Every signed-in request passes one input check first, which logs odd
  input by default.
- **Private system state.** Lock files, the configuration cache and WebUI recovery state are kept in
  a root-only directory. `config.xml` is readable by root only. Emergency WebUI recovery access
  lasts at most 15 minutes and ends at a reboot.
- **Unused entry points removed:** `uploadconfig.php`, the XML-RPC methods `exec_shell` and
  `merge_config_section`, and the NTP leap seconds file upload (the text box on the page does the
  same job).
- **HTTPS alias feeds verify certificates** by default, and a failed download keeps the last
  complete list.
- **DNS custom configuration needs its own privilege:** **WebCfg - Services: DNS Resolver: Custom
  Configuration** and **WebCfg - Services: DNS Forwarder: Custom Configuration**. A user with only
  the ordinary DNS privilege can still save the other DNS settings.
- **Pending route deletions** use protected state instead of a temporary file.
- **Captive portal and HA session updates** are escaped in SQL.

#### Platform and System software

- **FreeBSD:** the snapshot of 2026-12-14 (source `29168dee`). All FreeBSD security advisories up to
  FreeBSD-SA-26:104 are fixed in it. 1.1.12 used the snapshot of 2026-10-26. The status of each
  advisory is on the [security site](https://security.freesense.org/all/?version=1.1); see
  [Security advisories](/guides/security/).
- **PHP 8.5.14**, the PHP security release of 2026-12-17, which also contains the fixes of 8.5.13
  (2026-11-19). 8.5.13 fixes about 18 CVEs, among them remote code execution (CVE-2026-129474,
  CVE-2026-129496, CVE-2026-126714, CVE-2026-115560) and PHP-FPM issues (CVE-2026-129289,
  CVE-2026-129291). 8.5.14 fixes 15 more, among them a shell escaping bypass with legacy charsets
  (CVE-2026-128988) and OPcache and JIT memory corruption (CVE-2026-150690, CVE-2026-150691).
- **nginx 1.30.9** and **Unbound 1.26.3**, both with security fixes.
- **On arm64 also strongSwan 6.2.0, OpenVPN 2.7.10 and syslog-ng 4.13.0**, which amd64 already
  had from the newer FreeBSD ports. strongSwan 6.2.0 fixes ten CVEs, among them CVE-2026-132811
  (a password could be disclosed to an unauthenticated server) and CVE-2026-132812 (revoked
  certificates were accepted).
- **Expat 2.10 or later** and **phpseclib 2.0.57**, used by the captive portal voucher key
  generator.
- **Symfony 8.2.2** (CVE-2026-149635, CVE-2026-149637; FreeSense does not use the affected Redis
  code).
- **Open-VM-Tools 13.1.10.**

#### Optional packages

Update them in **System → Package Manager → Installed Packages**.

- **SNMP (NET-SNMP):** the default `manager` user had write access and needed no password, so anyone
  who could reach SNMP (normally the LAN) could change values. New installations create it
  read-only and with a password. An existing `manager` user without authentication now needs its
  password, and it also becomes read-only if its password was never changed. See
  [SNMP agent](/packages/net-snmp/).
- **Web Gateway:** proxy users could reach services on the firewall itself (loopback, link-local,
  the cache manager) and the firewall's own LAN-side pages. That is blocked now. On WAN and virtual
  addresses only the WebGUI port is blocked, so sites published there (for example with HAProxy)
  keep working. See [Web Gateway](/packages/web-gateway/).
- **ACME:** the package wrote DNS provider credentials and private keys to the system log. It no
  longer does, and its work files are private (`/var/db/acme_work/`). **If you send the system log to
  another server, replace your DNS provider credentials.** See [ACME](/packages/acme/).
- **HAProxy:** the statistics page escapes values sent by visitors, and the dashboard widget checks
  its refresh time. HAProxy 3.4.9.
- **Suricata:** the alert and file pages escape values from network traffic; rule URLs are checked,
  command files are private, and HA sync works. Suricata 8.0.8.
- **OpenVPN Client Export:** the Windows installers are OpenVPN 2.7.10, signed by OpenVPN Inc. The
  2.4.12 installers for Windows 7 and 8 are removed: the installers need Windows 10 or later.
  Configuration files for older clients can still be exported. Certificate names are made safe for
  file names. See [OpenVPN Client Export](/packages/openvpn-client-export/).
- **FreeRADIUS 3.2.11** fixes a critical use-after-free in EAP-TTLS that needed no login. FreeRADIUS
  3.2.11 no longer has Microsoft Statement of Health (SoH), so that EAP setting is removed. See
  [FreeRADIUS](/packages/freeradius/).
- **Input checks:** BIND (IP version), UPS/NUT (values from the UPS server), Multicast Bridge
  (querier modes), syslog-ng (listener protocol and port), TFTP (file actions stay in the server
  directory and need POST), Tailscale (login server and keys) and Web Gateway (helper program
  directives).
- **Updates:** AdGuard Home 1.0.2 in Threat Shield, softflowd 2.0.0, lldpd 1.0.23.

#### Other fixes

- **Updates follow the installed release line.** A firewall on which no update channel was saved
  followed the channel the update server marks as default, which is Development. It now follows
  its own line: a 1.1 firewall uses Stable, never Testing or Development. A channel chosen under
  **Update Settings** still wins. See [Before you update](#before-you-update-in-1121).
- **Shell logins of other users.** Users other than root no longer see `Config file not found`
  when they open a shell; their shell skips the settings that only root can read.
- PPPoE uses the RADIUS NAS IP address and accounting interval saved on the form.
- The kernel memory panel works on FreeBSD 16.

### What to check after updating in 1.1.21

- **Version**: **Diagnostics → Command Prompt**, or a shell, `cat /etc/version` shows
  `1.1.21-RELEASE`, and `php -v` shows 8.5.14.
- **Optional Packages**: update the packages the Package Manager offers.
- **RADIUS VPN rules**: if a RADIUS server sends firewall rules for VPN users, check that they do
  what you expect. They are enforced again, and a login with rules that cannot be read is refused.
- **OpenVPN user names**: an OpenVPN login whose user name has characters other than letters,
  digits and `. _ @ + -` (for example a space or a backslash) is refused.
- **OpenVPN with OCSP**: a login is refused when the OCSP answer cannot be verified or is out of
  date. Check that the OCSP responder is reachable and current.
- **SNMP monitoring**: the default `manager` user is read-only and needs its password. Check that
  your monitoring still polls, and give a user write access on purpose if you need SET.
- **ACME**: replace the DNS provider credentials if the system log went to a remote server.
- **Web Gateway**: proxy clients can no longer reach the firewall's own addresses. To allow it, add
  the firewall's name or address under **Always allowed** on the **Policies** tab.
- **OpenVPN Client Export**: Windows installers need Windows 10 or later. The FreeRADIUS SoH setting
  is gone.
- **Alias feeds**: an HTTPS feed whose certificate cannot be verified (for example from a private
  CA) is no longer downloaded. The alias keeps its last list; check **Status → System Logs**.
- **Delegated administrators**: give the new DNS custom configuration privileges only to users who
  need them, and expect users with **Deny Config Write** to be refused package and system updates.
- **Scripts**: anything that used `uploadconfig.php`, the XML-RPC `exec_shell` method or the NTP
  leap seconds upload stops working. Local accounts other than root can no longer read `config.xml`.
- **Logs**: saved settings that do not fit their format (DHCP client options, cron items, IPsec
  options, an IPsec login banner with braces, quotes or backslashes) are skipped with a log line
  that names them. Look for these lines under **Status → System Logs** after the reboot.

### Upgrade notes in 1.1.21

- **From 1.1.0, 1.1.5, 1.1.9, 1.1.10, 1.1.11 or 1.1.12:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/).
- **From 1.1.1 to 1.1.4:** run the
  [console command](#before-you-update-from-111-to-114-in-119) first.
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first. 1.0 is frozen and gets none of these
  fixes.
- **Development 1.2:** build `1.2.0-dev.20261216.1797490240` has the security review fixes; PHP
  8.5.14, the update channel fix and the shell fix follow in the nightly build of 2026-12-19, and
  syslog-ng 4.13.0 on arm64 in a later nightly build. See
  [Development release line](/releases/development/).
- **Tested path:** a 1.1.12 ZFS cloud image with five Optional Packages updated to the 1.1.21
  candidate, rebooted twice: WebUI, services, packages, the RADIUS, OCSP and SSH key fixes, the
  update channel choice and a non-root shell login were checked.

## FreeSense 1.1.12

| | |
| --- | --- |
| **Released** | 2026-11-01 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.12-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `61c70dc1`, `osversion` 1600029 |
| **FreeSense source** | `287db33` |
| **System ports** | `f1e8704` |
| **Optional packages** | `0df8b8e` |
| **Previous release** | [1.1.11](#freesense-1111) |

The release lock is `config/releases/1.1.12.json` in the `freesense-os-base` repository. It moves the
FreeBSD platform to a newer snapshot and all three FreeSense repositories to their `RELENG_1_1`
heads. Every published 1.1 release is tagged `v1.1.N` in those repositories.

1.1.12 supersedes 1.1.11. **1.1.11 is not withdrawn**, and there is nothing to do before updating. A
version number is never reused. Older release notes follow on this page.

### What changed in 1.1.12

#### WebUI

- **A two-row top bar.** The menu has its own row under the header, within the page width, so a long
  menu fits at every width. The line under the menu spans the full window width.
- **Page width is 1200 px by default.** The new default, **Classic**, keeps pages compact. **Wide** and
  **Full window width** are options in **System → General Setup**, and so is an **icons-only** menu for
  a narrower bar. The top bar shows icons and text by default and fits every page width
  automatically. The first menu entry is now called **Dashboard** instead of Home.
- **A notifications panel under the bell.** The bell opens a panel with the current notices, also when
  there are none, instead of only acting when something is waiting. Dialogs open with a short zoom.
- **One current item per menu.** Grouped menus no longer show a second title and mark a single item as
  current.

#### Security

- **WebUI hardening from the security audit.** Deleting a traffic shaper queue, a gateway or a package
  needs a POST request. Serialized data, redirects and shell arguments are handled safely.
- **Platform.** The FreeBSD snapshot is newer. PHP is unchanged at 8.5.12. Which FreeBSD security
  advisories apply to 1.1.12 is listed on the
  [security site](https://security.freesense.org/all/?version=1.1). See
  [Security advisories](/guides/security/).

#### Optional packages

Update them in **System → Package Manager → Installed Packages**.

- **Telegraf starts again.** The configuration FreeSense generated used two options that the
  installed Telegraf no longer accepts (`fielddrop` and `ssl_ca`), so the service never started. It
  now writes `fieldexclude` and `tls_ca`.
- **ThreatShield keeps local DNS names working.** In the primary DNS mode, names from the DNS
  Resolver host and domain overrides, DHCP domains and aliases in domains other than the system domain
  stopped resolving. ThreatShield now hands every local domain to Unbound.
- **ThreatShield loads its lists in the background.** **Save** returns at once and a progress bar
  shows the download of the DNS and IP lists, the country lists and the firewall tables, with a
  message if a step stalls. Before, the page waited for the downloads and could look hung.
- **No settings lost during a ThreatShield apply.** A long apply used to write back an old copy of the
  configuration, which could undo a setting saved in the meantime, for example the mDNS Bridge. It
  now reads the current configuration first, and the downloads no longer hold anything while they run.
- **CrowdSec starts after a reboot,** and stops when you disable it. It had to be saved again after
  every reboot.
- **Open-VM-Tools** no longer lists the VMware Kernel Modules service. Those modules are not part of
  the build for this FreeBSD, so the service always showed as stopped and logged a notice on every
  status refresh.
- **Correct Configure links.** The **Configure** link in the package catalog opened an error or an
  empty page for Avahi, lldpd, net-snmp, syslog-ng and UDP Broadcast Relay. Open-VM-Tools has no
  settings page and no longer shows the link.

#### Images

- **Cloud images start the right guest tool.** `FreeSense-cloud-init` started the QEMU guest agent on
  every host and the VMware tools only after a probe. It now starts the tool that matches the
  hypervisor.
- **The domain of a NoCloud `local-hostname` is kept.** A `local-hostname` such as
  `edge-1.example.test` used to set the host name `edge-1` with the image's default domain. An
  explicit cloud-config `fqdn` or `hostname` still wins.

### What to check after updating in 1.1.12

- **Version**: **Diagnostics → Command Prompt**, or a shell, `cat /etc/version` shows
  `1.1.12-RELEASE`.
- **Top bar**: the menu is on a second row and **System → General Setup** has the page width options.
- **Optional Packages**: update the packages the Package Manager offers (Telegraf, ThreatShield,
  CrowdSec, Open-VM-Tools and the catalog).

### Upgrade notes in 1.1.12

- **From 1.1.0, 1.1.5, 1.1.9, 1.1.10 or 1.1.11:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/).
- **From 1.1.1 to 1.1.4:** run the
  [console command](#before-you-update-from-111-to-114-in-119) first.
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.
- **Tested path:** a 1.1.11 amd64 system upgraded to the 1.1.12 release candidate with the FreeSense
  upgrader: it boots, reports 1.1.12 and PHP 8.5.12, the WebUI answers and the fixes above were
  checked on it, including after a reboot. Optional Packages were installed from the candidate
  repository; arm64 was built but not installed in that test.

## FreeSense 1.1.11

| | |
| --- | --- |
| **Released** | 2026-10-23 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.11-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 (unchanged) |
| **FreeSense source** | `d3ec33c` |
| **System ports** | `e1c2449` (unchanged) |
| **Optional packages** | `d3309a8` (unchanged) |
| **Previous release** | [1.1.10](#freesense-1110) |

The release lock is `config/releases/1.1.11.json` in the `freesense-os-base` repository. It keeps
the FreeBSD platform, System ports and Optional packages of 1.1.10 and moves the FreeSense source by
one commit. Every published 1.1 release is tagged `v1.1.N` in those repositories.

1.1.11 supersedes 1.1.10. **1.1.10 is not withdrawn**: it already ships PHP 8.5.12 with the fixes for
CVE-2026-109618 and CVE-2026-109619, and a system on 1.1.10 is not exposed to them. There is nothing to
do before updating. A version number is never reused. Older release notes follow on this page.

:::note[Still on 1.1.9 or earlier?]
Update promptly. PHP 8.5.11, which 1.1.9 and earlier use, is affected by two critical remote code
execution vulnerabilities; see the [1.1.10 release notes](#what-changed-in-1110). 1.1.11
carries the same fixed PHP 8.5.12.
:::

### What changed in 1.1.11

#### Images

- **Cloud images are back, with the VMware tools.** 1.1.10 shipped without cloud images: the image
  assembly requires `open-vm-tools-nox11` in the System repository, and on the 1.1 line that package
  was not a System build root. It is now (the same as on 1.2), so the ZFS and UFS cloud images are
  published again and carry the VMware guest tools, next to `qemu-guest-agent` and the FreeSense
  cloud-init.

#### Build

- PHP 8.5.12 is now compiled by FreeSense on amd64, as it already was on arm64, instead of being taken
  prebuilt from the FreeBSD package mirror. The installed version and configuration are the same;
  the change is in how the release is produced.

### What to check after updating in 1.1.11

- **PHP version**: **Diagnostics → Command Prompt**, or a shell, `php -v` shows 8.5.12.
- **Optional Packages**: unchanged since 1.1.10. If you skipped 1.1.10, open
  **System → Package Manager → Installed Packages** and update the packages it offers (HAProxy 3.4.7).

### Upgrade notes in 1.1.11

- **From 1.1.0, 1.1.5, 1.1.9 or 1.1.10:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/).
- **From 1.1.1 to 1.1.4:** run the
  [console command](#before-you-update-from-111-to-114-in-119) first.
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.
- **Tested path:** a 1.1.9 amd64 system upgraded to 1.1.11 with the FreeSense upgrader: it boots,
  reports PHP 8.5.12 (CLI and FPM), the WebUI answers, `pkg check` is clean and PHP-FPM restarts.
  Optional Packages and arm64 were built but not installed in that test.

## FreeSense 1.1.10

| | |
| --- | --- |
| **Released** | 2026-10-22 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.10-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 (unchanged) |
| **FreeSense source** | `192abeb` |
| **System ports** | `e1c2449` |
| **Optional packages** | `d3309a8` |
| **Previous release** | [1.1.9](#freesense-119) |

The release lock is `config/releases/1.1.10.json` in the `freesense-os-base` repository. It keeps
the FreeBSD platform of 1.1.9 and moves all three FreeSense repositories. Every published 1.1
release is tagged `v1.1.N` in those repositories.

1.1.10 supersedes 1.1.9. **1.1.9 is not withdrawn**: it works, but it carries a PHP version with the
two vulnerabilities below, so update to 1.1.10 promptly. A version number is never reused.

:::caution[Update promptly: two critical PHP vulnerabilities]
PHP 8.5.11, which 1.1.9 and earlier use, is affected by CVE-2026-109618 and CVE-2026-109619. Both are
rated critical (CVSS 4.0 score 9.2) by the PHP project and can allow remote code execution without
logging in. 1.1.10 ships PHP 8.5.12, which fixes both.
:::

### What changed in 1.1.10

#### Security

- **PHP 8.5.12.** It fixes two critical flaws in PHP itself, both caused by PHP's handling of a
  request that runs out of memory:
  - **CVE-2026-109618** ([GHSA-w8hw-w9fx-j79w](https://github.com/php/php-src/security/advisories/GHSA-w8hw-w9fx-j79w)):
    memory left in an invalid state when a request, for example a crafted multipart upload, runs out
    of memory early, which request shutdown then uses.
  - **CVE-2026-109619** ([GHSA-6wmf-4rv5-p3rp](https://github.com/php/php-src/security/advisories/GHSA-6wmf-4rv5-p3rp)):
    state left over from a finished request that a later request on the same worker can reach.

  The PHP project says updating is the only complete mitigation. The WebUI runs PHP-FPM behind
  nginx. The PHP advisories describe a demonstrated exploit only for Apache's `mod_php`, and say that
  PHP-FPM is affected under some conditions; do not rely on that. Update.
- **WebUI hardening from the security audit.**
  - XML-RPC `exec_php` and `exec_shell` no longer accept the high availability sync privilege; only
    the admin user (uid 0) may call them.
  - Captive portal element names must be plain file names, and the CSRF check is skipped only for
    requests that signed in themselves.
  - Disconnecting a client from the Captive Portal status widget is a CSRF-checked POST.
  - `unserialize()` no longer creates objects from stored data.
  - A login that matches a legacy `crypt()` or unsalted MD5 password hash re-stores the password
    with the current algorithm (bcrypt by default) and drops the legacy hash.
  - Captive portal session IDs and voucher values come from a secure random source, and redirect and
    shell escaping were fixed.
- **HAProxy 3.4.7 (Optional package).** HAProxy 3.4.2 becomes 3.4.7. Releases 3.4.6 and 3.4.7 fix
  buffer overflows in JWT/JWE handling, HTTP/2 and HTTP/3 framing problems that could be used for
  request smuggling, and a number of crashes. The full list is in the
  [HAProxy changelog](https://www.haproxy.org/download/3.4/src/CHANGELOG).
- **Development 1.2** ships the same PHP 8.5.12 since build `1.2.0-dev.20261020.1792754032`, published
  on 2026-10-23. See [Development channel](/releases/development/#21-october). FreeSense 1.0 is frozen
  and receives no fix; upgrade to the current 1.1 release (the upgrade is one-way, read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first).
- Which FreeBSD security advisories apply to 1.1.10, and which are fixed or not relevant, is listed
  on the [security site](https://security.freesense.org/all/?version=1.1). See
  [Security advisories](/guides/security/).

#### Base system

- **VXLAN multicast tunnels with a non-default local port work.** The group port stayed 4789, so
  nothing arrived. A multicast tunnel now defaults the remote port to the local port, and an explicit
  value is kept.
- **Cloud images keep an administrator's password.** Re-applying the cloud configuration, which
  happens when SSH keys or management networks arrive after the first boot, locked the admin
  password again. It is now locked only on the first boot of an instance, or after a boot
  environment rollback to the image's own configuration.

### What to check after updating in 1.1.10

- **Optional Packages**: open **System → Package Manager → Installed Packages** and update the
  packages it offers. HAProxy gets its new version this way.
- **PHP version**: **Diagnostics → Command Prompt**, or a shell, `php -v` shows 8.5.12.

### Upgrade notes in 1.1.10

- **From 1.1.0, 1.1.5 or 1.1.9:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/).
- **From 1.1.1 to 1.1.4:** run the
  [console command](#before-you-update-from-111-to-114-in-119) first.
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.
- **Tested path:** a 1.1.9 amd64 system upgraded to 1.1.10 with the FreeSense upgrader: it boots, reports PHP 8.5.12 (CLI and FPM), the WebUI answers, `pkg check` is clean and PHP-FPM restarts. Optional Packages (including HAProxy 3.4.7) and arm64 were built but not installed in that test.

## FreeSense 1.1.9

| | |
| --- | --- |
| **Released** | 2026-10-17 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.9-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 (unchanged) |
| **FreeSense source** | `093c199` |
| **System ports** | `3d1157e` |
| **Optional packages** | `9b9d848` |
| **Previous release** | [1.1.5](#freesense-115) |

The release lock is `config/releases/1.1.9.json` in the `freesense-os-base` repository. It keeps
the FreeBSD platform of 1.1.0 to 1.1.5 and moves all three FreeSense repositories. Every published
1.1 release is tagged `v1.1.N` in those repositories.

1.1.9 supersedes 1.1.5. The numbers **1.1.6, 1.1.7 and 1.1.8 were withdrawn before release**: they
were test builds that were never published, and everything they contained is in 1.1.9. A version
number is never reused. Older release notes follow [below](#freesense-115).

:::caution[Systems on 1.1.1 to 1.1.4: one console command first]
On 1.1.1, 1.1.2, 1.1.3 and 1.1.4 the updater itself is broken, so **System → Update** and the
Package Manager cannot install 1.1.9 on their own. Run the command in
[Before you update](#before-you-update-from-111-to-114-in-119) once, then update as usual.
Systems on 1.1.0 and 1.1.5 update normally.
:::

### What changed in 1.1.9

#### Base system

- **RADIUS authentication works again.** Every login through a RADIUS authentication server failed
  on 1.1.0 to 1.1.5: the WebUI, VPN users and Captive Portal. The RADIUS client was rewritten for
  PHP 8.5 and supports PAP, CHAP-MD5, MS-CHAPv1 and MS-CHAPv2, with group and session attributes.
  It no longer needs the old `Crypt_CHAP` and `mcrypt` libraries, and its CHAP code is tested
  against the RFC test vectors.
- **Older boot environments are locked in the WebUI.** **System → Boot Environments** refuses to
  activate a boot environment that holds an older release (such as 1.0), as the REST API already
  did. The page marks it **Older release** and disables its activate buttons.
- **Serial-console installs work.** Installing over a serial console stopped at the ZFS step with
  "ZFS setup failed", because the console reported no screen size. A console without a size now
  gets the standard 24×80.
- **PHP 8 fixes across the WebUI.** Undefined variables, array keys and null arguments are fixed on
  every page. A full crawl of the WebUI with every PHP warning turned on went from about 1,000
  warnings to a few dozen harmless notices, with no errors. Code whose behaviour changed in PHP 8
  was corrected as well.
- **Virtual IP subnets in firewall aliases and rules.** Proxy ARP and other virtual IP subnets that
  contain a `1` are listed again, and IPv6 virtual IP networks are skipped as intended. Both broke
  on PHP 8.
- **Diagnostics → GEOM Mirrors** no longer stops with a fatal error when a form field is invalid.
- **System → Update → Update Settings** explains the new **Testing** branch, which installs nightly
  builds of the next Stable patch. See [Updates and release channels](/guides/updates-and-channels/).

#### Security

- The firewall rule editor escapes the gateway name in JavaScript, and the LDAP container lookup
  accepts only CSRF-checked POST requests.
- The unused jquery.cookie 1.3.1 library (CVE-2022-23395) is removed. It was never loaded by the
  WebUI.
- Which FreeBSD security advisories apply to 1.1.9, and which are fixed or not relevant, is listed on the
  [security site](https://security.freesense.org/all/?version=1.1). See
  [Security advisories](/guides/security/).

#### Optional packages

PHP 8.5 deprecation fixes, released as new package versions so updated systems actually receive
them:

- **WireGuard, Tailscale, ACME and OpenVPN Client Export**: no null array keys.
- **BIND, ntopng, Suricata and Threat Shield**: the obsolete `curl_close()` calls are gone.
- **HAProxy**: no shell backtick operator or `$http_response_header`.
- **UDP Broadcast Relay**: explicit nullable parameter types.
- **OpenVPN Client Export**: no optional parameters before required ones.
- **Status Monitoring** (part of the system): no undefined-key warnings.

### Before you update from 1.1.1 to 1.1.4 in 1.1.9

Open a shell (console option **8**, or SSH) and run this once. It points the update channel
tool at the channel you chose and installs the fixed updater:

```sh
cd /usr/local/etc/FreeSense/pkg/repos && rm -f FreeSense-repo-*.default && touch FreeSense-repo-stable.default && env -u REPOS_DIR -u FETCH_TIMEOUT /usr/local/sbin/FreeSense-repo-setup && pkg-static update -f -r FreeSense && pkg-static upgrade -y -r FreeSense FreeSense-upgrade FreeSense-repoc
```

The command only reads the FreeSense repository, so an unreachable custom repository can't stop
it. Then open **System → Update** (or console option **13**) and install 1.1.9. If you use the
Development channel instead of Stable, write `devel` instead of `stable` in
`FreeSense-repo-stable.default`.

### What to check after updating in 1.1.9

- **Optional Packages**: open **System → Package Manager → Installed Packages** and update the
  packages it offers, so the fixes above reach them.
- **RADIUS**: if you switched logins to local users while RADIUS was broken, you can switch back.
  **Diagnostics → Authentication** tests a RADIUS server without logging out.

### Known issues in 1.1.9

- **Older boot environments are not locked everywhere.** The WebUI and the REST API refuse to
  activate a boot environment of an older release, but `freesense-be` and the loader menu don't
  yet. Activating a 1.0 boot environment is not a supported downgrade; see
  [Upgrading from 1.0](/guides/upgrading-from-1.0/#if-the-upgrade-fails).
- **Tailscale can take over DNS.** Tailscale's MagicDNS replaces `/etc/resolv.conf` with
  `100.100.100.100`. When that address doesn't answer, the firewall loses DNS after a reboot and
  updates fail with "Unable to read the package catalogue". Turn it off with
  `tailscale set --accept-dns=false` in a shell.
- **Secure Web Gateway stopped after an upgrade reboot.** In one 1.1.0 upgrade test the service was
  stopped after the reboot; starting it from **Status → Services** works. The cause is not known
  and it has not been seen again.

### Upgrade notes in 1.1.9

- **From 1.1.0 or 1.1.5:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/).
- **From 1.1.1 to 1.1.4:** run the [console command](#before-you-update-from-111-to-114-in-119) first.
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.
- **Tested path:** a 1.1.5 system with WireGuard, Threat Shield and FreeRADIUS installed was
  updated to the 1.1.9 test build. The system, Status Monitoring and the changed Optional Packages
  moved to their new versions, and every WebUI page loaded.

## FreeSense 1.1.5

| | |
| --- | --- |
| **Released** | 2026-10-14 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.5-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 (unchanged) |
| **FreeSense source** | `dd73c46` |
| **System ports** | `489b477` |
| **Optional packages** | `2990b33` |
| **Previous release** | [1.1.4](#freesense-114) |

The release lock is `config/releases/1.1.5.json` in the `freesense-os-base` repository. It keeps
the FreeBSD platform of 1.1.0 to 1.1.4 and moves all three FreeSense repositories.

:::caution[Systems on 1.1.1 to 1.1.4: one console command first]
On 1.1.1, 1.1.2, 1.1.3 and 1.1.4 the updater itself is broken, so **System → Update** and the
Package Manager cannot install 1.1.5 on their own. Run the command in
[Before you update](#before-you-update-from-111-to-114-in-119) once, then update as usual.
Systems on 1.1.0 update normally.
:::

### What changed in 1.1.5

#### Base system

- **Updates and package changes work again.** On 1.1.1 and later, every system update and every
  package install, update, reinstall and removal stopped with "Another instance of
  FreeSense-upgrade is running. Try again later", and the update check could not find new
  versions. The updater handed a setting meant for `pkg` to the tool that picks the update
  channel, which then lost the selected channel. The channel chosen under **System → Update →
  Update Settings** now always wins.
- **The update and package window opens at once.** Confirming a system update or a package
  install, update, reinstall or removal no longer waits, sometimes minutes, for the updater to
  start. The progress window appears immediately and shows what the updater is doing
  ("Fetching FreeSense-base", "Extracting new base tarball", ...), a progress bar and the elapsed
  time. When another update or package operation is already running, it says so instead of
  retrying for minutes.
- **Clear results.** An updater that stops early now reports its own error, and a run that
  succeeds quickly (for example a package that is already up to date) is shown as a success.
- **Package versions without the build number.** Package lists and the install review show
  package versions as `1.1` instead of `1.1_8`; the full version is in the tooltip. An update that
  only changes the build number shows as `1.0.0 (build 7)`.
- **The login page shows the firewall version**, for example "FreeSense 1.1.5". To hide it, check
  **System → General Setup → Login version**.
- The WebUI's copyright line reads "© 2025-2026".
- The install review no longer shows "Tested on: Development" on Stable systems.

#### Optional packages

- **Threat Shield** (`FreeSense-pkg-ThreatShield` 1.1.0_1):
  - **Saving no longer fails at random** with "Activation failed; the previous Threat Shield
    settings were restored. AdGuard Home did not start." A save that coincided with Threat
    Shield's 5-minute self-repair was rolled back.
  - **No CSRF warning page** from the threat map's **Turn on map locations** button or from the
    one-click fixes in the health panel.
  - The open threat map no longer writes a session warning to the system log every two seconds.
- Threat Shield 1.1.0 from [1.1.4](#freesense-114) is part of 1.1.5: GeoIP and DNS
  redirection work, IP threat lists, inbound protection and the live threat map.

### Before you update from 1.1.1 to 1.1.4 in 1.1.5

Open a shell (console option **8**, or SSH) and run this once. It points the update channel
tool at the channel you chose and installs the fixed updater from 1.1.5:

```sh
cd /usr/local/etc/FreeSense/pkg/repos && rm -f FreeSense-repo-*.default && touch FreeSense-repo-stable.default && env -u REPOS_DIR -u FETCH_TIMEOUT /usr/local/sbin/FreeSense-repo-setup && pkg-static update -f -r FreeSense && pkg-static upgrade -y -r FreeSense FreeSense-upgrade FreeSense-repoc
```

The command only reads the FreeSense repository, so an unreachable custom repository can't stop
it. Then open **System → Update** (or console option **13**) and install 1.1.5. If you use the
Development channel instead of Stable, write `devel` instead of `stable` in `FreeSense-repo-stable.default`.

### What to check after updating in 1.1.5

- **Threat Shield**: open **Status → Threat Shield Status**; the health pill should read **All
  checks passed**. Settings from 1.1.0 to 1.1.3 are converted once, as described in the
  [1.1.4 notes](#what-to-check-after-updating-in-114). GeoIP policies and DNS
  redirection are enforced from now on.

### Known issues in 1.1.5

These are open in 1.1.5. Everything else on the
[1.1.0 list](#known-issues-in-110) is fixed.

- **RADIUS logins fail.** Any login that goes through a RADIUS authentication server fails: the
  WebUI, VPN users and Captive Portal. The RADIUS code needs PHP 8 changes that the system ports
  don't provide. Until a fix, use local users or another authentication server. Found by testing
  1.1.5 against a FreeRADIUS server; 1.1.0 to 1.1.4 are very likely affected as well.
- **Older boot environments are not locked everywhere.** The REST API refuses to activate a boot
  environment that holds an older release (HTTP 409, `locked`), but **System → Boot Environments**,
  `freesense-be` and the loader menu don't yet. Activating a 1.0 boot environment is not a
  supported downgrade; see
  [Upgrading from 1.0](/guides/upgrading-from-1.0/#if-the-upgrade-fails). The WebUI check is
  planned for 1.1.6.
- **Tailscale can take over DNS.** Tailscale's MagicDNS replaces `/etc/resolv.conf` with
  `100.100.100.100`. When that address doesn't answer, the firewall loses DNS after a reboot and
  updates fail with "Unable to read the package catalogue". Turn it off with
  `tailscale set --accept-dns=false` in a shell.
- **Secure Web Gateway stopped after an upgrade reboot.** In one 1.1.0 upgrade test the service was
  stopped after the reboot; starting it from **Status → Services** works. The cause is not known
  and it has not been seen again.
- **Installing over a serial console fails at the ZFS step** with "ZFS setup failed". The installer
  media gives a serial console no screen size. Choose **Exit** to get a shell, run
  `stty rows 24 cols 80`, type `exit` and install again. Installing on a video console is not
  affected.

### Upgrade notes in 1.1.5

- **From 1.1.0:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/).
- **From 1.1.1 to 1.1.4:** run the [console command](#before-you-update-from-111-to-114-in-119) first.
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.

## FreeSense 1.1.4

:::caution[Withdrawn]
1.1.4 is withdrawn and superseded by [1.1.5](#freesense-115). It reached the Stable update
channel, but its publication was cancelled before the installer images were published, and like
1.1.1 to 1.1.3 it cannot update further without the one-time console command in the 1.1.5 notes.
Its version number is not reused.
:::

| | |
| --- | --- |
| **Released** | 2026-10-14 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.4-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 (unchanged) |
| **FreeSense source** | `75c28d9` (unchanged) |
| **System ports** | `5e9287a` (unchanged) |
| **Optional packages** | `b11b6e6` |
| **Previous release** | [1.1.3](#freesense-113) |

The release lock is `config/releases/1.1.4.json` in the `freesense-os-base` repository. It is an
Optional Packages release: the FreeBSD platform, the FreeSense source and the system ports are
those of 1.1.3. Only the Optional Packages move, and the only package that changed is Threat
Shield.

### What changed in 1.1.4

#### Base system

No changes. The version reads `1.1.4`.

#### Optional packages

- **Threat Shield** (`FreeSense-pkg-ThreatShield` 1.1.0):
  - **GeoIP country blocking and DNS redirection now work.** Package 1.0.0 generated these
    firewall rules but never loaded them (a known issue of 1.1.0). The DNS redirect is only loaded
    while Threat Shield answers, so a stopped filter never takes DNS down, and it no longer
    catches queries to the firewall itself.
  - **Better ad blocking**: three protection levels (Light, Normal, Aggressive) with curated
    lists, an **Allowlist** tab with one-click **Unblock** from the query log and the Overview, and
    blocking of DNS-over-TLS, known DNS-over-HTTPS servers and plain IPv6 DNS to outside servers,
    so devices cannot bypass the filter.
  - **IP threat lists** such as Spamhaus DROP, FireHOL level 1 and abuse.ch Feodo Tracker, loaded
    into firewall tables.
  - **Inbound protection**: reputation (DNSBL) checks and flood limits for services you expose to
    the internet. See [Threat Shield inbound protection](/packages/threat-shield-inbound/).
  - **Threat map**: a live world map of blocked and allowed connections under
    **Status → Threat Map**, with a full-screen view in three styles and a dashboard widget. See
    [Threat Shield threat map](/packages/threat-shield-map/).
  - **Pause** (5 minutes to "until I resume"), **schedules** for blocked services, **health
    checks** with one-click fixes, and a one-switch **Enable DNS blocking** setup.
  - High availability: settings can be synchronized to the HA peer, and the package no longer
    breaks configuration sync for other packages.

See [Threat Shield](/packages/threat-shield/) for the full guide.

### What to check after updating in 1.1.4

- **Threat Shield settings are converted once.** Your lists keep their downloads and the
  protection level shows as **Custom**. Simple `@@||domain^` allow rules move from custom rules to
  the **Allowlist** tab. New firewall features (anti-bypass, IP lists, inbound protection) stay off
  until you turn them on.
- **GeoIP now blocks.** If you had a GeoIP policy enabled on 1.1.0 to 1.1.3, it had no effect
  there; after the update it is enforced. Check **Services → Threat Shield → GeoIP** before
  updating if you are unsure what it blocks.
- **DNS redirection now redirects.** If **DNS redirection** was on, clients that use their own DNS
  server are now answered by Threat Shield.
- Open **Status → Threat Shield Status** after the update: the health pill should read
  **All checks passed**.

## FreeSense 1.1.3

| | |
| --- | --- |
| **Released** | 2026-10-14 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.3-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 (unchanged) |
| **FreeSense source** | `75c28d9` |
| **System ports** | `5e9287a` |
| **Optional packages** | `6beb4bf` |
| **Previous release** | [1.1.2](#freesense-112) |

The release lock is `config/releases/1.1.3.json` in the `freesense-os-base` repository. It keeps
the FreeBSD platform of 1.1.0 to 1.1.2 and moves all three FreeSense repositories.

### What changed in 1.1.3

#### Base system

- **Multi-line settings keep their line breaks.** Browsers send text areas with Windows line breaks
  (CRLF). The configuration file dropped those line breaks when it was read back, so a list
  entered one per line could turn into a single line, for example two DNS upstream servers merged
  into one invalid address. `config.xml` now stores the carriage return as `&#13;` and reads it
  back unchanged.
- **Creating a VLAN no longer leaves an empty interface behind.** Saving a new VLAN could leave a
  stray `vlanN` interface, shown as an unassigned VLAN on **Interfaces → NIC Settings**.
- **Versions without the build number.** **System → Update** and the dashboard show versions as
  `1.1.3` instead of the package version `1.1.3_N`. The full package version is in the tooltip.
  When two builds of the same release differ only in their build number, as Development builds do,
  the WebUI shows `1.2.0 (build N)`.
- **Change list on System → Update.** The **What is new** panel now also lists changes to Optional
  Packages and build changes that the release names itself. When a release has no base-system
  changes, the panel says so and links to these release notes instead of showing
  "No FreeSense changes in this firmware."
- **Help links.** The help link of each Optional Package page opens that package's guide, including
  WireGuard and Diagnostics, which opened the menu reference before. UPnP and the Crash Reporter have
  their own help topics. Help links of the 1.1 line go straight to the Stable documentation instead
  of redirecting from `/1.1/`.
- **REST API.** Creating or updating an alias with a field the endpoint does not know (for example
  `descr` or `address`, the field names of `config.xml`) now fails with `400 unknown_field`. Before,
  such fields were ignored and the alias was created without a description or entries. Use
  `description` and `entries`; see [Getting started with the API](/api/getting-started/).
- **Error pages.** The WebUI's 404 and server error pages use the sign-in page's design.
- **Update channel name.** The Stable channel is shown as **FreeSense 1.1 Stable**.

#### Optional packages

- **Threat Shield** (`FreeSense-pkg-ThreatShield` 1.0.0_6):
  - Saving **Settings** from a browser always failed with "Settings could not be saved to
    config.xml; the previous settings were restored." It now saves, on 1.1.3 and on older 1.1.x
    systems that install the updated package.
  - The **Query log** never marked a query as **Blocked**, so the **Blocked** filter was empty and
    **Allow** never appeared. Blocked queries are now marked, and rewritten answers (including safe
    search) show as **Rewritten**.
- Copyright notices of all packages list every source copyright line.

### What to check after updating in 1.1.3

- **Multi-line fields saved on 1.1.0 to 1.1.2.** Lines that were merged before the update stay
  merged. Open the pages where you entered several lines, such as the Threat Shield **Upstream
  servers**, **Bootstrap DNS** and **Fallback DNS**, and put each entry back on its own line.
- **Stray VLAN interfaces.** A `vlanN` interface left behind by an earlier VLAN save disappears at
  the next reboot. It carries no configuration.
- **API clients** that send alias fields other than `name`, `type`, `description`, `entries` and
  `update_frequency` must drop them.

### Known issues in 1.1.3

The [known issues of 1.1.0](#known-issues-in-110) still apply, except the dashboard
"built on" time ([1.1.1](#freesense-111)), the empty change list and the `/1.1/` help links,
which this release fixes.

### Upgrade notes in 1.1.3

- **From 1.1.0, 1.1.1 or 1.1.2:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/). Update the Optional Packages
  afterwards if **System → Package Manager** offers them.
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.

## FreeSense 1.1.2

| | |
| --- | --- |
| **Released** | 2026-10-14 |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.2-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 |
| **FreeSense source** | `0318257` (unchanged from 1.1.0) |
| **System ports** | `26853c0` (unchanged from 1.1.0) |
| **Optional packages** | `bacc305` |
| **Previous release** | [1.1.1](#freesense-111) |

The release lock is `config/releases/1.1.2.json` in the `freesense-os-base` repository. It names
the same FreeSense, System ports and FreeBSD revisions as 1.1.1; only the Optional Packages move.

### What changed in 1.1.2

FreeSense 1.1.2 is a security fix for two Optional Packages. The base system is unchanged, so
**System → Update** lists no base-system changes for this release.

- **Tailscale.** Connecting the firewall wrote the full `tailscale up` command line, auth key
  included, to the system log, and passed the key on the command line, where other processes could
  read it. The key now goes through a root-only temporary file that is removed right away, and it is
  never logged. Changing the auth key no longer logs it either.
- **WireGuard.** An invalid pre-shared key was repeated in the validation error message, and
  deriving a public key put the private key in a shell command. Neither happens any more.

### What to do in 1.1.2

Update to 1.1.2 or later, then update the Tailscale and WireGuard packages if
**System → Package Manager** offers them.

If Tailscale was configured with an auth key on 1.1.0 or 1.1.1, the key may be in the system log
and in any remote syslog server that receives it. Revoke it in the Tailscale admin console and create a new
one. See [Tailscale](/packages/tailscale/) and [WireGuard](/packages/wireguard/).

### Known issues in 1.1.2

The [known issues of 1.1.0](#known-issues-in-110) still apply, except the dashboard
"built on" time, which [1.1.1](#freesense-111) fixed.

### Upgrade notes in 1.1.2

- **From 1.1.0 or 1.1.1:** a normal Stable update. See
  [Updates and release channels](/guides/updates-and-channels/).
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.

## FreeSense 1.1.1

| | |
| --- | --- |
| **Released** | October 2026 (sealed release lock) |
| **Line** | Stable 1.1.x |
| **Product version** | `1.1.1-RELEASE` |
| **Architectures** | amd64; arm64 (generic UEFI installer image) |
| **Sources** | Identical to [1.1.0](#freesense-110) |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 |
| **FreeSense source** | `0318257` |
| **System ports** | `26853c0` |
| **Optional packages** | `ce79191` |
| **Previous release** | [1.1.0](#freesense-110) |

The release lock is `config/releases/1.1.1.json` in the `freesense-os-base` repository. It names
the same FreeSense, System ports, Optional Packages, and FreeBSD revisions as the 1.1.0 lock and adds
an arm64 build.

### What changed in 1.1.1

FreeSense 1.1.1 brings **arm64** to the Stable line. It is the first Stable release with:

- a signed **arm64 System repository** and **arm64 Optional Packages repository**, built from the
  1.1.0 sources;
- the **generic arm64 UEFI installer image** (`installer.img`, build profile
  `generic-arm64-uefi`) for machines with standard UEFI firmware and virtio storage and networking.

It also fixes the dashboard build time: the System build now stamps the real build time and source
commit into `/etc/version.buildtime` and `/etc/version.lastcommit`, which were empty in 1.1.0. This
is a build pipeline fix (freesense-os-base `f1123cd`); the FreeSense source code is unchanged.
FreeSense 1.1.0 itself was published for amd64 only.
<!-- needs verification: confirm on a 1.1.1 system that the dashboard shows the real build time -->

### For amd64 systems in 1.1.1

The amd64 System and Optional Packages are built from exactly the same sources as 1.1.0. Updating
a 1.1.0 firewall to 1.1.1 moves the reported version to 1.1.1 and corrects the dashboard's "built
on" time; nothing else changes.

### Known issues in 1.1.1

Because the code is the same, the [known issues of 1.1.0](#known-issues-in-110) also
apply to 1.1.1, on amd64 and arm64, except the dashboard "built on" time, which 1.1.1 fixes.

### arm64 notes in 1.1.1

- **Installer image only.** Stable arm64 ships the generic UEFI installer image. Write it to a USB
  drive or attach it as a virtual disk, then follow
  [Installation](/getting-started/installation/). Machines need UEFI firmware; the image does not
  boot with legacy BIOS or U-Boot without UEFI.
- **No arm64 cloud images.** There are no arm64 QCOW2 or raw cloud disks on Stable. Cloud images
  remain amd64 only; see [Cloud images](/getting-started/cloud-images/).
- **No Raspberry Pi images.** The Raspberry Pi appliance images are not part of Stable. They are
  published only on the [Development](/releases/development/) 1.2 line; see
  [Raspberry Pi](/1.2/getting-started/raspberry-pi/).
- **Packages not built for arm64.** The Optional Packages architecture policy leaves
  [Suricata](/packages/suricata/) and Web Gateway Local Antivirus (the
  [Secure Web Gateway](/packages/web-gateway/) ClamAV add-on) out of arm64 builds, because their
  dependencies still need Rust source builds under emulation. The policy excludes no other package
  in the [catalog](/packages/catalog/).
  <!-- needs verification: confirm on a Stable 1.1.1 arm64 install which catalog packages actually appear in Available Packages (individual ports may also restrict architectures) -->

### Upgrade notes in 1.1.1

- **From 1.1.0:** a normal Stable update. See [Updates and release channels](/guides/updates-and-channels/).
- **From 1.0.x:** the upgrade to the 1.1 line is one-way. Read
  [Upgrading from 1.0](/guides/upgrading-from-1.0/) first.

## FreeSense 1.1.0

| | |
| --- | --- |
| **Released** | 2026-10-13 (sealed release lock) |
| **Line** | Stable 1.1.x, replaces 1.0.x as the supported line |
| **Architecture** | amd64 only. Stable arm64 (generic UEFI installer) starts with [1.1.1](#freesense-111). |
| **Platform** | FreeBSD 16.0-CURRENT snapshot, source `a52c50b4`, `osversion` 1600027 |
| **FreeSense source** | `0318257` |
| **System ports** | `26853c0` |
| **Optional packages** | `ce79191` |
| **Previous release** | [1.0.7](/1.0/) |

The release lock is `config/releases/1.1.0.json` in the `freesense-os-base` repository. For a
narrative tour of the changes, read [What's new in FreeSense 1.1](/releases/whats-new-1.1/). To
upgrade an existing firewall, follow [Upgrading from 1.0](/guides/upgrading-from-1.0/).

### New in 1.1.0

- **REST API.** A versioned JSON API at `/api/v1` with per-user API keys, privileges matching the
  WebUI pages, read-only keys, ETag-protected writes, batch requests, and an OpenAPI document.
  Configure it at **System → REST API**. It is disabled until enabled. Includes the **API
  Explorer** and a built-in guide. See the [API overview](/api/overview/).
- **Custom package repositories.** **System → Package Manager → Repositories** adds custom HTTPS
  pkg repositories (signed or explicitly unsigned) and the FreeBSD package repository at fixed
  priorities below FreeSense. Available and Installed Packages gain a **Source** column and filter.
  See [Custom package repositories](/packages/custom-repositories/).
- **VXLAN interfaces.** **Interfaces → Assignments → VXLANs** creates unicast or multicast VXLAN
  tunnels that can be assigned and bridged, with an optional outer pass rule. See
  [VXLAN](/configure/interfaces-vlans-bridges/#vxlan).
- **Encrypted remote configuration backups.** **Diagnostics → Backup & Restore → Remote Backup**
  uploads encrypted backups to S3-compatible storage, WebDAV, or SFTP on a schedule or after
  configuration changes, with retention, browsing, and restore. New CLI `freesense-remote-backup`.
- **Grouped menus and menu search.** System, Services, Status, and Diagnostics open as grouped
  panels with a filter; **Ctrl+K** searches every menu.
- **Threat Shield & DNS Protection** optional package: DNS filtering with AdGuard Home and
  automatically updated threat feeds. It takes over DNS blocking from the removed pfBlockerNG.
  GeoIP country blocking does not take effect in 1.1.0; see [Known issues](#known-issues-in-110).

### Improved in 1.1.0

- WebUI restyle and navigation overhaul: rebuilt lists, editors, status pages, logs, diagnostics,
  traffic shaper, captive portal, IPsec, OpenVPN, and L2TP pages. The existing light and dark themes
  and all page addresses are kept.
- Package Manager rebuilt: searchable lists with filters, a review step, progress header, and output
  console. Available Packages starts with the packages that are not installed.
- **System → Update**: the available version is shown only when it is newer, the page is locked
  behind a progress overlay during an update, and the overlay shows the from and to versions.
- **System → Boot Environments** is one list with create, edit, and clone dialogs.
- **Interface Assignments** is a searchable list; **NIC Settings** shows link speed and duplex;
  interface link settings (MAC, MTU, MSS, speed) sit in a collapsible section.
- **Configuration History** pages the revision table (25, 50, 100, or all).
- Optional package pages rebuilt in the same style: Suricata, Threat Shield, CrowdSec, Secure Web
  Gateway, WireGuard, ACME, FRR, Automation, syslog-ng, OpenVPN Client Export. Package menu entries
  declare their menu group.
- WebUI performance: the configuration cache works again after the first configuration write,
  parsed menu data is cached, PHP OPcache is configured correctly, systems with more than 2 GB of
  memory get more PHP-FPM workers, and dashboard polling skips busy widgets, backs off on errors,
  and pauses in hidden tabs.
- Base system on PHP 8.5; front-end libraries updated.
- Kea log level is configurable on the DHCP and DHCPv6 settings pages; URL and URL table aliases can
  import `.tgz` and `.tar.gz` archives; the traffic graph ceiling is raised to 200 Gbps.
- Download and pkg requests identify only as `FreeSense/<version>`; the device ID and remaining
  upstream phone-home code are removed.

### Fixed in 1.1.0

#### Base system

- The dashboard update check never reported an available update; it now checks the selected
  channel.
- The System image now includes the `if_wg` kernel module. Without it, WireGuard tunnels failed
  with "Unable to create WireGuard tunnel(s)".
- Services queued by package install scripts are started; a removed package's services are stopped.
- Package restore matches the catalog by package name when the internal name differs.
- Configuration arrays with numeric keys are never written as XML tags.
- OpenVPN cipher list crash and NTP GPS page writes.
- One `X-Frame-Options` header on the HTTPS WebUI; no fatal error when `csrf_error.php` is opened
  directly.
- `check_reload_status` start is retried with backoff.
- Fixes from the pfSense 2.9.0 release notes, rewritten for FreeSense, including: unassociated filter
  rules for port forwards, OpenVPN networks in `vpn_networks`, no `reply-to` on NAT64 rules, the
  failed ruleset kept as `rules.debug.failed`, applying one interface no longer restarting every
  OpenVPN instance, Unbound binding the same address twice, Kea DNS registration while Unbound is
  disabled, nginx messages kept out of `system.log`, a single `updaterrd.sh` collector, synchronous
  trust store rehash at boot, and fstab swap entries kept when the first device is missing.
- Ported upstream fixes: unicast DHCP renewals stay on the WAN holding the lease, OpenVPN gateway
  monitor routes pinned to their tunnel, filter rules can match IPIP, and traffic graph tooltips work
  on touch devices.
- Status Monitoring saved views validate their fields.
- The UEFI boot entry is labelled "FreeSense (*disk*)".

#### Optional packages

- **Threat Shield:** settings that never saved, AdGuard Home not starting in proxy or standalone
  mode, broken Unbound configuration in proxy mode, and DNS outages when switching modes or turning
  the package off.
- **Secure Web Gateway:** local antivirus scanning blocked all browsing with ICAP errors; the
  parent-proxy password is no longer printed into the page.
- **CrowdSec:** the Decisions page hung while CrowdSec was not running, and the block list stayed
  empty, so nothing was blocked.
- **Automation:** settings could never be saved.
- **BIND:** DNSSEC on BIND 9.20 took named down; key generation and DS records now work; zones that
  fail to load raise a notice.
- **WireGuard:** uninstalling no longer leaves the firewall without a DNS resolver and gateway
  monitoring; the service starts after a reinstall when enabled.
- **Suricata:** fragment pages and the alias picker no longer crash or loop; the interface editor's
  **View list** buttons work again.
- **HA sync** in BIND, ACME, FreeRADIUS, and Suricata called a function that does not exist on
  FreeSense; **OpenVPN Client Export** downloads failed with a fatal error.
- **FreeRADIUS:** includes the FreeSense RADIUS dictionary; the placeholder localhost client gets a
  random secret instead of a fixed one.
- **net-snmp:** corrected default `sysDescr`.
- The post-deinstall stage now runs for Automation, CrowdSec, Threat Shield, and ZeroTier.

### Security in 1.1.0

FreeSense 1.1.0 fixes the WebUI issues described in advisories **SA-26_05 through SA-26_21**. The
upstream fixes were not published as source, so each fix was written for FreeSense from the
advisory text.

| Advisory | Area | Fix |
| --- | --- | --- |
| SA-26_05 | Captive Portal dashboard widget | Cross-site scripting |
| SA-26_06 | Proxy settings | Control characters rejected and kept out of the crontab (command execution) |
| SA-26_07 | OpenVPN | DNS default domain and NetBIOS scope validated; unsafe push values dropped |
| SA-26_08 | File browser | Cross-site scripting |
| SA-26_09 | Status Monitoring saved views | Fields validated and safely encoded (System ports `c9e2ca4`) |
| SA-26_10 | Firewall log rule descriptions | Cross-site scripting |
| SA-26_11 | Rule schedules | Cross-site scripting |
| SA-26_12, SA-26_13 | DHCP pool descriptions | Cross-site scripting |
| SA-26_14 | IPsec Phase 1 description | Cross-site scripting |
| SA-26_15 | PPP provider and plan | Cross-site scripting |
| SA-26_16 | Dynamic DNS dashboard widget | Cross-site scripting |
| SA-26_17 | URL table alias popups | Cross-site scripting |
| SA-26_18 | Dashboard layout | Only installed widget names accepted (file inclusion) |
| SA-26_19 | Encrypted backups | Passphrase passed to `openssl` over a pipe, temporary files created private |
| SA-26_20 | Custom Kea configuration | Requires administrator or the new privilege **WebCfg - Services: DHCP Server: Edit Custom Kea Configuration** |
| SA-26_21 | Traffic Graphs host table | Cross-site scripting |

All except SA-26_09 are fixed in FreeSense source commit `183c419`. Related hardening in the same
change: `pam_ldap` is a required account module so an LDAP group restriction denies shell logins,
Captive Portal usernames are sanitized in log lines, `is_ipaddrv4()` rejects NUL bytes, Dynamic DNS
credentials are URL-encoded, and **Wake All** on Wake-on-LAN acts only on POST. Existing encrypted
backups still decrypt.

Report security issues privately through GitHub private vulnerability reporting.

### Packages added and removed in 1.1.0

| Change | Package | Notes |
| --- | --- | --- |
| Added | Threat Shield & DNS Protection | DNS filtering with a native AdGuard Home build and threat feeds |
| Removed | pfBlockerNG | No longer in the catalog. Threat Shield replaces its DNS blocking; for IP block lists use a URL table alias with a firewall rule. |
| Changed | ntopng | The FreeSense 6.6-stable overlay is removed; the package now uses FreeBSD's `net/ntopng` (a 6.6 development snapshot) |
| Changed | Open VM Tools | The `nox11` flavor is the default |
| Changed | Prometheus Node Exporter | Interface metrics renamed to `node_freesense_interface_up` and `node_freesense_interface_info` in `freesense.prom` |

The 1.1 catalog lists 34 optional packages. See the [package catalog](/packages/catalog/).

### Known issues in 1.1.0

- **Dashboard "built on" time.** The System Information widget shows the current time as the build
  time, because `/etc/version.buildtime` is empty in 1.1.0. Fixed in [1.1.1](#freesense-111).
- **Secure Web Gateway stopped after upgrade.** In an upgrade test the Web Gateway service was found
  stopped after the post-upgrade reboot. Starting it by hand from **Status → Services** works. The
  cause is not yet known. <!-- needs verification: root cause of Web Gateway not starting after upgrade reboot -->
- **Older boot environments are not locked everywhere.** The REST API refuses to activate a boot
  environment that holds an older release (HTTP 409, `locked`), but **System → Boot Environments**,
  `freesense-be`, and the loader menu do not yet enforce this. Activating a 1.0 boot environment is
  not a supported downgrade; see [Upgrading from 1.0](/guides/upgrading-from-1.0/#if-the-upgrade-fails).
- **Threat Shield GeoIP and DNS redirect rules are not loaded.** The package's GeoIP country
  blocking and its option to redirect clients' DNS traffic generate firewall rules that 1.1.0 never
  loads, so neither takes effect. DNS filtering for clients that use the firewall as their DNS
  server works. See [Threat Shield](/packages/threat-shield/).
- **No change list in System → Update.** 1.1.0 is the first release in its Stable release document,
  so the **What is new** panel on **System → Update** has no entries for it. These release notes are
  the change list. From [1.1.3](#freesense-113) the panel also lists Optional Packages changes.
- **Multi-line settings lose their line breaks.** A list entered one entry per line in the WebUI
  can be read back as a single line. Fixed in [1.1.3](#freesense-113); see its notes for what to
  check after updating.
- **Threat Shield settings do not save from a browser, and the query log never shows Blocked.**
  Fixed in Threat Shield 1.0.0_6, published with [1.1.3](#freesense-113).
- **WebUI help links.** Help links in 1.1.0 point to `/1.1/` addresses on the documentation site,
  which redirect to the matching Stable page. Fixed in [1.1.3](#freesense-113).

### Upgrade notes in 1.1.0

- **One-way.** Upgrading from 1.0.x to 1.1 cannot be undone through the updater, which never offers
  a downgrade. Back up the configuration first.
- **pfBlockerNG.** pfBlockerNG is not available in 1.1. Note its settings and plan a move to
  [Threat Shield](/packages/threat-shield/) before upgrading.
  <!-- needs verification: what happens to an installed pfBlockerNG package and its config during the 1.0 -> 1.1 upgrade -->
- **Node Exporter dashboards** that use `node_pfsense_*` metric names must switch to the
  `node_freesense_*` names.
- **Custom Kea configuration** is now limited to administrators and users with the new privilege.
- **Device ID.** The **Do NOT send Device ID** option is removed; saving **System → Advanced →
  Miscellaneous** drops the old setting.
- **Tested path.** A Stable 1.0.6 system was upgraded to 1.1.0 with the console updater. An upgrade
  from 1.0.7 was not tested separately.

Follow [Upgrading from 1.0](/guides/upgrading-from-1.0/) for the full procedure.
