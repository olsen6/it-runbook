# Uptime Kuma Said Pi-hole Was Down: Typo in the DNS Monitor

| Field | Details |
|---|---|
| **Type** | Ticket |
| **Category** | Homelab / Monitoring |
| **Environment** | Uptime Kuma v2 and Pi-hole in Docker on `hermes`, ntfy alerts on my iPhone, Tailscale |
| **Status** | Resolved |
| **Tools** | Uptime Kuma, ntfy, Tailscale |
| **Skills** | Reading error codes, DNS troubleshooting, telling a real outage from a false alarm, fixing things remotely |

## Problem
My phone got ntfy alerts that the Pi-hole DNS monitor was down. I wasn't home.

## Diagnosis
1. **Read the error instead of the color.** The monitor's error was `ENODATA`. That means the DNS server answered, but it had no address for the name it was asked about. So Pi-hole was up. A real outage looks different: the server doesn't answer at all, or the request times out.
2. **Checked what it was looking up.** The monitor's hostname was `googe.com`, not `google.com`.
   - **Root cause:** a typo in the monitor. Pi-hole was correctly answering that there's no address for that name.

## Resolution
- Opened Uptime Kuma on my phone over Tailscale, fixed the hostname to `google.com`, and saved. The monitor went green.

## Lesson
- Read the error code before assuming the service is down. `ENODATA` means the server answered, but the name doesn't resolve.
- A DNS monitor should look up a name that definitely exists.
- Tailscale let me fix it from my phone without being home.
