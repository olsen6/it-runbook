# qBittorrent and Jackett on hermes, Locked to a Mullvad Exit Node

| Field | Details |
|---|---|
| **Type** | Lab Build |
| **Category** | Homelab / Containers / VPN |
| **Environment** | Debian 13 VM (`hermes`) on Proxmox VE 9.2 (`olympus`), Docker Compose, Tailscale with the Mullvad add-on, 4 TB media drive at `/srv/media` |
| **Status** | Complete |
| **Tools** | Docker Compose, Tailscale container, Mullvad exit nodes, qBittorrent, Jackett, `curl` |
| **Skills** | Container networking, VPN routing, kill switch design and testing, reading logs, Linux CLI |

## Goal
Download straight onto the 4 TB drive on `hermes` instead of my PC, with all torrent traffic forced through Mullvad. If the VPN drops, downloads should stop instead of falling back to my home IP. I also wanted to manage it from my phone or PC from anywhere.

## Environment
- **Server:** `hermes`, the Debian Docker VM on `olympus`
- **Storage:** the 4 TB media drive ([setup](Media-Drive-4TB-hermes.md)), mounted at `/srv/media`
- **VPN:** Tailscale's Mullvad add-on, which lets a device use Mullvad servers as exit nodes. One license covers 5 devices.
- **Layout:** everything lives in `/srv/qbittorrent`, with one `compose.yaml` for three containers

## Design
I didn't want to put all of `hermes` on a Mullvad exit node. Pi-hole is the DNS server for my whole lab, so if Mullvad had a problem, every device would lose DNS along with it.

Instead, the VPN lives in its own container:
- **`ts-qbit`** is a Tailscale container that joins my tailnet as its own device (`qbit`) and uses a Mullvad exit node.
- **`qbittorrent`** and **`jackett`** don't get their own network. They share `ts-qbit`'s (`network_mode: service:ts-qbit`), so the only way they can reach the internet is through Mullvad.
- Since all three share one network, qBittorrent reaches Jackett at `127.0.0.1:9117`, and I reach both through `qbit` over Tailscale. No ports are published on `hermes`.

## Steps
1. **Auth key:** generated a one-time auth key in the Tailscale admin console, with every toggle off. Ephemeral would delete the device every time it goes offline.
2. **Compose file:** created `/srv/qbittorrent` and wrote `compose.yaml` (auth key left out here):
   ```yaml
   services:
     ts-qbit:
       image: tailscale/tailscale:latest
       container_name: ts-qbit
       hostname: qbit
       environment:
         - TS_AUTHKEY=<one-time auth key>
         - TS_STATE_DIR=/var/lib/tailscale
         - TS_USERSPACE=false
         - TS_ACCEPT_DNS=true
         - TS_AUTH_ONCE=true
       volumes:
         - /srv/qbittorrent/tailscale:/var/lib/tailscale
       devices:
         - /dev/net/tun:/dev/net/tun
       cap_add:
         - NET_ADMIN
       sysctls:
         - net.ipv6.conf.all.disable_ipv6=1
         - net.ipv6.conf.default.disable_ipv6=1
       restart: unless-stopped

     qbittorrent:
       image: lscr.io/linuxserver/qbittorrent:latest
       container_name: qbittorrent
       network_mode: service:ts-qbit
       depends_on:
         - ts-qbit
       environment:
         - PUID=1000
         - PGID=1000
         - TZ=America/New_York
         - WEBUI_PORT=8090
       volumes:
         - /srv/qbittorrent/config:/config
         - /srv/media:/media
       restart: unless-stopped

     jackett:
       image: lscr.io/linuxserver/jackett:latest
       container_name: jackett
       network_mode: service:ts-qbit
       depends_on:
         - ts-qbit
       environment:
         - PUID=1000
         - PGID=1000
         - TZ=America/New_York
         - AUTO_UPDATE=true
       volumes:
         - /srv/qbittorrent/jackett:/config
       restart: unless-stopped
   ```
   - `TS_USERSPACE=false`, `/dev/net/tun`, and `NET_ADMIN` give the container a real `tailscale0` interface and permission to change routes, so it can route the other containers' traffic.
   - `TS_ACCEPT_DNS=true` sends DNS lookups through Tailscale, so they go to Mullvad's resolvers instead of my ISP.
   - IPv6 is off because my network doesn't have it, and the container kept trying to reach Mullvad over IPv6 and failing.
   - `WEBUI_PORT=8090` keeps qBittorrent from getting mixed up with Pi-hole's 8080.
   - The whole drive is mounted as `/media`, so moving a finished download into a library folder is instant (same drive).
3. **Started it:** `docker compose up -d`. `qbit` showed up in the admin console.
4. **Admin console:** disabled key expiry on `qbit` and gave it Mullvad access.
5. **Exit node:** once `qbit` was fully connected, I set the exit node by name. The setting is saved in the state folder, so it stays after restarts:
   ```
   docker exec ts-qbit tailscale set --exit-node=<server>.mullvad.ts.net --exit-node-allow-lan-access=true
   ```
6. **qBittorrent:** got the temporary password from `docker logs qbittorrent`, then set my own. Under **Options → Advanced → Network interface**, I picked `tailscale0`, which is the kill switch. Set the default save path to `/media/downloads` and restarted the container.
7. **Jackett:** added it to the same compose file and set an admin password. Then I installed qBittorrent's official Jackett search plugin and put Jackett's API key in the plugin's `jackett.json`. I found that file with:
   ```
   sudo find /srv/qbittorrent/config -name "jackett.json"
   ```

## Verification
- **It goes through Mullvad:** `docker exec qbittorrent curl -s https://am.i.mullvad.net/connected` returns `You are connected to Mullvad`. The same check from the `jackett` container passes too.
- **What peers see:** the torrent test on ipleak.net only shows the Mullvad IP, never my home IP.
- **Kill switch:** I stopped the tunnel with `docker stop ts-qbit`, then ran the check again from `qbittorrent`. It failed with `Could not contact DNS servers`. With no tunnel, it has no internet at all.
- **Survives restarts:** after `docker compose up -d --force-recreate`, it reconnects to Mullvad without me doing anything.
- **Search:** searching `ubuntu` in qBittorrent's Search tab returns results through Jackett.

## Issues Hit
- **Exit node by name failed at startup:** `cannot resolve exit node by hostname while Tailscale is starting up; please use its Tailscale IP address instead`. Switching to the IP got it working, and later I replaced that with setting it by name once it's running (step 5).
- **`curl -s` hid the errors.** `-s` silences everything, including failures, so a broken check printed nothing. I dropped `-s` while troubleshooting.
- **I pasted a block into the YAML twice:** `mapping key "cap_add" already defined`. I opened the file with `nano -l` to show line numbers and deleted the duplicate lines with Ctrl+K.
- **The web UI didn't load by name** at first, so I used `qbit`'s Tailscale IP from `docker exec ts-qbit tailscale ip -4`.
- **The tunnel stopped passing traffic after a restart.** Full write-up: [Torrent Container Lost Its Mullvad Connection After a Restart](Tailscale-Container-Mullvad-Exit-Node-Lost-After-Restart.md).

## Lesson
- Give the VPN to the one app that needs it, not the whole server. If Mullvad has a problem, Pi-hole and Jellyfin keep working.
- A kill switch isn't real until you test it. I killed the tunnel on purpose and confirmed the client had no internet.
- Containers that share a network namespace can talk over `127.0.0.1`, which is why the Jackett plugin's default URL just worked.
- Mullvad doesn't do port forwarding, so other peers can't connect to me. Torrents with only a few seeders are slow, and that's expected, not broken.
