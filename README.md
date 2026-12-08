# IT Runbook — Olsen Romelus

My notes from fixing things, building labs, and breaking my own setup. Mostly Linux, homelab, and networking so far. Active Directory and Windows entries are coming as I do them.

---

## About Me

I'm Olsen. I'm going for help desk and desktop support roles, with cybersecurity and pentesting as the long-term goal. CompTIA A+ certified, Per Scholas IT Support grad (Nov 2026), studying for Network+ and Security+. Everything here is stuff I actually ran into.

---

## Entries

| Entry | Type | Category | Summary |
|---|---|---|---|
| [Arch Linux Install in a VM: Bootloader and Boot Failures](07_Linux/Arch-Linux-VM-Install-Boot-Failures.md) | Ticket | Linux / OS Installation | Four failed installs (GRUB and boot misconfiguration) before a clean install by changing my approach |
| [Dual-Boot Setup: Arch + Windows 11 on Separate SSDs](07_Linux/Dual-Boot-Arch-Windows11-Separate-SSDs.md) | Ticket | Linux / Boot Configuration | Fixed boot order in UEFI, then isolated Windows to run Arch full time |
| [Arch Update Failing: PGP "Unknown Trust" and File Conflicts](07_Linux/Arch-Update-PGP-Keyring-and-File-Conflicts.md) | Ticket | Linux / Package Management | Reset an outdated keyring, then cleared leftover files with a scoped overwrite |
| [Bootable USB with dd](07_Linux/Bootable-USB-with-dd.md) | Quick Reference | Linux CLI / OS Installation | Verify an ISO, find the right drive, and write a bootable USB safely |
| [Hyprland Update Broke the Desktop: Migrating hyprland.conf to Lua](07_Linux/Hyprland-0.57-Lua-Config-Migration.md) | Ticket | Linux / Desktop Environment | Hyprland 0.57 dropped the old config format; converted my config to Lua by hand |
| [Proxmox VE Homelab Server on a Lenovo M720s ("Olympus")](08_Homelab/Proxmox-VE-Install-Lenovo-M720s.md) | Lab Build | Virtualization / Homelab | Turned a used business PC into a Proxmox server with a Debian Docker VM |
| [Self-Hosted Apps on hermes](08_Homelab/Self-Hosted-Apps-Docker-hermes.md) | Lab Build | Homelab / Containers | Portainer, Uptime Kuma, Pi-hole over Tailscale, Jellyfin, and Navidrome in Docker |
| [Nightly Proxmox Backups with a Second Copy on My PC](08_Homelab/Proxmox-Backups-Second-Copy-on-PC.md) | Lab Build | Homelab / Backup and Recovery | Nightly VM backups, an old Windows drive wiped for storage, and an automatic daily copy with rsync |
| [Tailscale Install Failed: Old Package List, Full Disk, No Reboot](07_Linux/Tailscale-Install-Disk-Full-Kernel-Mismatch.md) | Ticket | Linux / Package Management / Networking | Three stacked problems found by reading logs: stale mirrors, full root partition, kernel not rebooted |
| [Lab Router: OpenWrt on a Netgear R7800](03_Networking/OpenWrt-Lab-Router-Netgear-R7800.md) | Lab Build | Networking / Homelab | Flashed a used router with OpenWrt and moved the homelab onto its own network, with a reserved IP for `hermes` and Pi-hole for every device |
| [Locked Out of My New Router: LAN IP Saved as /32](03_Networking/OpenWrt-Lockout-Missing-Subnet-Prefix.md) | Ticket | Networking / Router Configuration | A missing `/24` killed DHCP and locked me out, so I got back in over IPv6 |
| [No Internet With Tailscale On: DNS Pointed at a Down VM](03_Networking/Tailscale-DNS-Override-Single-Point-of-Failure.md) | Ticket | Networking / DNS | All DNS went to one VM, so I moved Pi-hole to the router's DHCP |
| [Uptime Kuma Said Pi-hole Was Down: Typo in the DNS Monitor](08_Homelab/Uptime-Kuma-False-Alert-DNS-Monitor-Typo.md) | Ticket | Homelab / Monitoring | A "down" alert that was really a typo, caught by reading the error code, and fixed from my phone |
| [4 TB Media Drive for hermes](08_Homelab/Media-Drive-4TB-hermes.md) | Lab Build | Homelab / Storage | Tested a used drive with S.M.A.R.T., passed it through to a VM, then partitioned, formatted, and mounted it for media |
| [Forgot My VM's Password](08_Homelab/Forgot-VM-Password-Reset-with-Guest-Agent.md) | Ticket | Linux / Account Access | Reset a forgotten Linux password from the Proxmox host with the QEMU guest agent |
| [qBittorrent and Jackett on hermes, Locked to a Mullvad Exit Node](08_Homelab/qBittorrent-Jackett-Mullvad-Exit-Node-hermes.md) | Lab Build | Homelab / Containers / VPN | A torrent client in its own Tailscale container on a Mullvad exit node, with a tested kill switch, downloading straight to the media drive |
| [Torrent Container Lost Its Mullvad Connection After a Restart](08_Homelab/Tailscale-Container-Mullvad-Exit-Node-Lost-After-Restart.md) | Ticket | Networking / VPN / Containers | Handshakes worked but no traffic came back; a stale Tailscale cache, fixed and proven with a restart |

---

## Repository Structure

| Folder | Contents |
|--------|----------|
| `03_Networking/` | Router setup, DNS, DHCP, and network troubleshooting |
| `07_Linux/` | Linux installs, configuration, and troubleshooting |
| `08_Homelab/` | Homelab server builds: Proxmox, VMs, and self-hosted services |
| `_templates/` | Templates for each type of entry: **Ticket**, **Lab Build**, and **Quick Reference** |

More folders (Active Directory, Windows, PowerShell) get added once I have real entries for them.

---

## How to Use This Runbook

Every entry starts with a quick summary table. There are three kinds:

- **Ticket:** Problem → Diagnosis → Resolution → Lesson
- **Lab Build:** Goal → Environment → Steps → Verification → Issues Hit → Lesson
- **Quick Reference:** commands and settings for a specific tool or topic

I update entries when something changes or breaks again.

---

> If you spot a mistake or a better way to do something, let me know.
