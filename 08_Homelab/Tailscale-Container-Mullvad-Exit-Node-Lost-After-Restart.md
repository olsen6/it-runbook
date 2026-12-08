# Torrent Container Lost Its Mullvad Connection After a Restart: Stale Tailscale Netmap Cache

| Field | Details |
|---|---|
| **Type** | Ticket |
| **Category** | Networking / VPN / Containers |
| **Environment** | Tailscale container (`ts-qbit`) using a Mullvad exit node, with qBittorrent sharing its network, on `hermes` |
| **Status** | Resolved |
| **Tools** | `docker logs`, `tailscale status`, `curl`, `find`, Docker Compose |
| **Skills** | Reading logs, VPN troubleshooting, testing a fix the same way it broke |

## Problem
My qBittorrent setup ([build](qBittorrent-Jackett-Mullvad-Exit-Node-hermes.md)) worked through Mullvad and passed the leak test. Then I stopped and recreated the containers to test the kill switch, and it never came back:
```
curl: (6) Could not resolve host: am.i.mullvad.net (Could not contact DNS servers)
```
Both containers showed **Up**, and the Tailscale log said `Startup complete`.

## Diagnosis
1. **Tried the obvious fixes first, and none of them worked:**
   - Waited longer after starting it.
   - The log showed `Failed to send handshake initiation: write udp [::]...: sendmmsg: network is unreachable`, meaning it was trying Mullvad over IPv6, which my network doesn't have. I disabled IPv6 in the container. The error went away, but there was still no internet.
   - Added `--exit-node-allow-lan-access=true`. Still nothing.
2. **Checked whether the tunnel was actually passing traffic:**
   ```
   docker exec ts-qbit tailscale status | grep -i "exit node"
   ```
   It showed the Mullvad server as `active; exit node; direct <ip>:51820, tx 552 rx 184`. A WireGuard handshake reply is 92 bytes, so `rx 184` is just two handshake replies. The tunnel was half up: it could say hello to Mullvad, but none of my actual traffic came back.
3. **Read the startup log more closely.** On every start it loaded a saved copy of the network list (`nm=true`) and logged `home DERP changing` followed by `updating netmap in disk cache`. That lines up with a Tailscale bug ([#22334](https://github.com/tailscale/tailscale/issues/22334)): a home DERP change rewrites the cache with no peers, so the next start comes up from a bad copy. On top of that, the container re-ran `tailscale up --exit-node=<ip>` on every start, and setting an exit node by IP before it's in the network list has its own bug ([#22012](https://github.com/tailscale/tailscale/issues/22012)).

## Resolution
1. Stopped everything with `docker compose down`.
2. Found and deleted the cache:
   ```
   sudo find /srv/qbittorrent/tailscale -name "*netmap*"
   sudo rm -rf /srv/qbittorrent/tailscale/profile-data/<profile>/netmap-cache
   ```
   This only removes the cache. The node's login is stored separately, so it stayed logged in.
3. In `compose.yaml`, removed the `TS_EXTRA_ARGS` exit node line and added `TS_AUTH_ONCE=true`. Now the container only runs `tailscale up` on its first login, and the settings stay in the state folder.
4. Started it with `docker compose up -d`, waited for it to connect, and set the exit node by name:
   ```
   docker exec ts-qbit tailscale set --exit-node=<server>.mullvad.ts.net --exit-node-allow-lan-access=true
   ```
5. Checked it: `You are connected to Mullvad`.
6. **Tested it the same way it broke.** I ran `docker compose up -d --force-recreate` without setting the exit node again. It still said `connected`.

## Lesson
- `tx` and `rx` in `tailscale status` show whether a tunnel is really carrying traffic. If `rx` is only handshake-sized, it's half up.
- In a container, don't set the exit node by IP at startup. Set it once while it's running and let it persist with `TS_AUTH_ONCE`.
- If a Tailscale node breaks only after restarts, look for a stale cached network list.
- My first few fixes were guesses. Reading the logs and searching the project's issue tracker is what found it.
