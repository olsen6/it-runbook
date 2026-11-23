# Locked Out of My New Router: LAN IP Saved as /32, Back In Over IPv6

| Field | Details |
|---|---|
| **Type** | Ticket |
| **Category** | Networking / Router Configuration |
| **Environment** | Netgear R7800 on OpenWrt 25.12.5, Arch Linux PC wired to a LAN port |
| **Status** | Resolved |
| **Tools** | LuCI, `ip -br link`, `ip addr`, `ping`, IPv6 |
| **Skills** | CIDR and subnet masks, DHCP, IPv4 vs. IPv6 troubleshooting, checking the physical layer first |

## Problem
Right after I changed my new router's LAN address, my PC lost the network. LuCI wouldn't load at the old address or the new one, and `ping` said "Network unreachable" for both. The wired icon on my status bar disappeared too.

## Diagnosis
1. **The router looked fine.** All the lights that should be on were on.
2. **My PC had no link.** `ip -br link` showed my 2.5G Realtek port as `NO-CARRIER`, meaning no connection at all even with the cable in. Rebooting the PC brought the link back. That was a separate problem stacked on top of the real one.
3. **Still no IPv4.** With the link back, I still couldn't reach the router. My PC wasn't getting an IPv4 address from it, only IPv6. So DHCP was broken.
4. **Checked what I changed.** I'd saved the new LAN address without `/24` on the end, then used **Apply unchecked** to push it through.
   - **Root cause:** with no prefix, OpenWrt treats the address as `/32`, a network with exactly one address in it: the router. There's no room for any other device, so DHCP had nothing to hand out and my PC had no IPv4 path to the router.

## Resolution
1. IPv6 still worked. OpenWrt gives the LAN a private IPv6 range out of the box (a ULA, starts with `fd`), and my PC had an address in it. The router is `::1` in that range.
2. Opened LuCI over IPv6 by putting the address in brackets: `http://[fdxx:xxxx:xxxx::1]`
3. Changed the LAN address to the same IP with `/24` on the end and applied it.
4. My PC got an IPv4 address from DHCP again, and LuCI loaded at the new address.

## Lesson
- Always type the prefix (`/24`) when setting a router's IP. OpenWrt won't stop you from leaving it off.
- When IPv4 breaks, try IPv6 before a factory reset. Write down the router's IPv6 address before changing its LAN.
- **Apply unchecked** turns off LuCI's safety net. Normally, if you can't reconnect after a change, the router undoes it on its own. That would have saved me here.
- Check the link before the IP settings. `NO-CARRIER` means a cable, port, or driver problem. Two problems at once looked like one.
