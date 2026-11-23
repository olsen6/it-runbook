# No Internet With Tailscale On: DNS Pointed at a VM That Was Down

| Field | Details |
|---|---|
| **Type** | Ticket |
| **Category** | Networking / DNS |
| **Environment** | Tailscale on my iPhone, Arch PC, and servers, with Pi-hole in Docker on `hermes` (Debian 13 VM on Proxmox) |
| **Status** | Resolved |
| **Tools** | Tailscale admin console (DNS settings), Pi-hole, OpenWrt DHCP options |
| **Skills** | DNS troubleshooting, testing one change at a time, spotting single points of failure |

## Problem
While I was moving my homelab to a new router, websites stopped loading on my phone. As soon as I turned Tailscale off, everything worked again.

## Diagnosis
1. **The internet was fine.** With Tailscale off, everything loaded. So the problem was something Tailscale was changing.
2. **Checked Tailscale's DNS settings.** In the admin console, **Override DNS servers** was on, with Pi-hole on `hermes` as the only nameserver. I'd set that up so every device on my tailnet got ad blocking ([setup](../08_Homelab/Self-Hosted-Apps-Docker-hermes.md)).
3. **`hermes` was offline** during the move.
   - **Root cause:** every device on Tailscale was sending all its DNS lookups to one VM. With that VM down, no website names could be looked up, so nothing loaded even though the connection was fine.

## Resolution
1. Turned off **Override DNS servers** in the Tailscale admin console. Devices went back to their normal DNS, and the internet worked with Tailscale on.
2. Moved Pi-hole to my lab router instead. DHCP option 6 gives every device on the lab network Pi-hole as its DNS ([router build](OpenWrt-Lab-Router-Netgear-R7800.md)).

## Lesson
- If one box does DNS for everything, everything goes down with it.
- "Internet's up but nothing loads" is usually DNS. Next time I'll ping an IP, then a name. If the IP answers and the name doesn't, it's DNS.
- The trade-off: no ad blocking on my phone away from home. Worth it so my phone's internet doesn't depend on my homelab.
- Home still has this weak spot. If `hermes` goes down, the lab network loses DNS. Proxmox still loads by IP, so I can start `hermes` back up from there.
