# Lab Router: OpenWrt on a Netgear R7800

| Field | Details |
|---|---|
| **Type** | Lab Build |
| **Category** | Networking / Homelab |
| **Environment** | Used Netgear R7800 (Nighthawk X4S) on OpenWrt 25.12.5, Proxmox VE 9.2 (`olympus`), Debian 13 VM (`hermes`), Arch Linux PC |
| **Status** | Complete |
| **Tools** | OpenWrt (LuCI), Netgear firmware update page, DHCP static leases, DHCP options, Proxmox network settings, Uptime Kuma, Tailscale |
| **Skills** | Flashing router firmware, subnetting, DHCP and DNS, IP reservations, NAT, moving running services to a new network |

## Goal
Get my homelab off the house network. I can't log into the house router, so I couldn't reserve IPs or change DNS. With my own router, the lab gets a network I control, and nothing I break in there touches the rest of the house.

## Environment
- **Router:** used Netgear R7800 running OpenWrt 25.12.5. Its internet port plugs into the house network, so the lab sits behind its own NAT.
- **Lab network:** its own `/24` subnet, separate from the house's
- **On it:** `olympus` (static IP), `hermes` (reserved IP), my Arch PC (wired), and my phone (Wi-Fi)
- **Remote access:** Tailscale, same as before

## Steps
1. Made sure I had the newest stable OpenWrt release (25.12.5) so I'd have the latest security fixes. Coming from Netgear's firmware, you want the **factory** image, not sysupgrade.
2. Plugged my PC into a LAN port and uploaded the factory image through Netgear's own firmware update page. When it finished, the browser showed "Not Found." That's normal. The Netgear software was gone and OpenWrt was booting. Then the OpenWrt login page (LuCI) came up.
3. Moved the LAN to a new subnet by changing the router's address, **with `/24` on the end**. I left that off the first time and locked myself out ([ticket](OpenWrt-Lockout-Missing-Subnet-Prefix.md)).
4. Set up Wi-Fi, which is off on a fresh OpenWrt install. Set the country code, turned on both radios, gave 5 GHz and 2.4 GHz separate names, and used WPA2/WPA3 mixed mode with new passwords.
5. Gave `hermes` a static lease tied to its MAC address, so it always gets the same IP. Rebooted it to pick up the new address.
6. Added DHCP option 6 with `hermes`'s address. Now every device on the lab network gets Pi-hole as its DNS automatically, even devices that can't run Tailscale.
7. Moved `olympus` over in Proxmox: static IP on the new subnet for the `vmbr0` bridge, gateway and DNS set to the router, hosts entry updated, then **Apply Configuration**. Its DNS points at the router, not Pi-hole, so the host can still get online if `hermes` is down.
8. Updated everything that still used old IPs: the Uptime Kuma monitors, and the server addresses in Amperfy and the Jellyfin app on my phone.
9. Turned off Tailscale's DNS override. Pi-hole comes from the router now ([ticket](Tailscale-DNS-Override-Single-Point-of-Failure.md)).

## Verification
- All Uptime Kuma monitors are green.
- Every device shows connected in Tailscale.
- Proxmox loads at its new address, and `hermes` came back on its reserved IP.
- Jellyfin and Navidrome work from my phone.

## Issues Hit
- **Locked myself out of the router** by saving the LAN address without `/24`. Got back in over IPv6. Full write-up: [Locked Out of My New Router](OpenWrt-Lockout-Missing-Subnet-Prefix.md).
- **No internet on my phone with Tailscale on.** Tailscale was sending all DNS to Pi-hole, and `hermes` was offline during the move. Full write-up: [No Internet With Tailscale On](Tailscale-DNS-Override-Single-Point-of-Failure.md).
- **Couldn't reach the lab from the house Wi-Fi.** That's the router doing its job. The lab is behind its own NAT, so devices on the house network can't open connections into it. I manage the lab from the lab network or over Tailscale.
- **Uptime Kuma showed `olympus` down** after the move. The monitor still had the old IP. Updating it fixed it.

## Lesson
- Using Tailscale names instead of IPs paid off. My backup job didn't need a single change.
- Before moving to a new network, list everything that uses a hard-coded IP. Monitors and phone apps are easy to forget.
- Whatever does DNS for the whole network is a single point of failure. Keep the server host off it so you can always get in and fix things.
- With my own router, I control DHCP, DNS, and reservations without the house router's login.

## Next
- Back up the router config (System → Backup / Flash Firmware)
- ~~Set `hermes` to start at boot, since the lab network depends on it for DNS now~~ Done
