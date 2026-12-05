# 4 TB Media Drive for hermes: Testing a Used Drive and Passing It Through

| Field | Details |
|---|---|
| **Type** | Lab Build |
| **Category** | Homelab / Storage |
| **Environment** | Lenovo M720s (`olympus`) on Proxmox VE 9.2, Debian 13 VM (`hermes`), used HGST Ultrastar 7K6000 4 TB SATA drive |
| **Status** | Complete |
| **Tools** | `smartctl`, `grep`, `qm`, `lsblk`, `parted`, `mkfs.ext4`, `/etc/fstab`, `rsync`, Docker |
| **Skills** | Hardware install, drive health testing (S.M.A.R.T.), passing a physical disk to a VM, partitioning and formatting, persistent mounts |

## Goal
Give my media its own drive. `hermes` only has a 40 GB virtual disk, which isn't enough for movies. I bought a used 4 TB drive, so I wanted to test it before trusting it with anything, while the return window was still open.

## Environment
- **Server:** `olympus`, a Lenovo M720s SFF. Proxmox runs on the 256 GB NVMe. The case has one 3.5" bay, empty until now.
- **Drive:** used HGST Ultrastar 7K6000 4 TB, 7200 rpm, SATA. It's an enterprise drive built to run 24/7. SAS drives won't work in the M720s, so SATA mattered.
- **VM:** `hermes`, Debian 13. Jellyfin and Navidrome run there in Docker and read from `/srv/media`.

## Steps
1. Shut `olympus` down from Proxmox (that shuts `hermes` down cleanly too), unplugged it, and opened the case.
2. Took off the front bezel so the drive cage could swing up. The bay already had a SATA power plug and a data cable, so I didn't need to buy anything. Mounted the drive and plugged both in.
3. Booted back up. Proxmox showed the drive under **Disks** as `/dev/sda`, 4 TB, S.M.A.R.T. **PASSED**.
4. Read the drive's full health report with `smartctl -a /dev/sda`:
   - 0 reallocated sectors, 0 pending, 0 uncorrectable, and no errors logged
   - 37,862 power-on hours (about 4.3 years) but only 30 power cycles, so it ran 24/7 in a server its whole life
   - The last full surface test was at hour 19, basically at the factory
5. Ran a full surface test, which reads every sector and took about 10.5 hours:
   ```
   smartctl -t long /dev/sda
   ```
   Checked progress with:
   ```
   smartctl -c /dev/sda | grep -A1 "Self-test execution"
   ```
6. Found the drive's permanent name. `sda` can change if I add another drive. The `by-id` name is built from the model and serial, so it doesn't.
   ```
   ls -l /dev/disk/by-id/ | grep sda
   ```
7. Checked `hermes`'s disk slots with `qm config 100`. Only `scsi0` (its own disk) was in use, so I gave it the whole drive as `scsi1`:
   ```
   qm set 100 -scsi1 /dev/disk/by-id/ata-HGST_HUS726040ALE610_<serial>,backup=0
   ```
   `backup=0` keeps the nightly backup from trying to copy 4 TB onto a 256 GB drive.
8. Inside `hermes`, `lsblk` showed it as `sdb` at 3.6T. Partitioned and formatted it:
   ```
   sudo parted /dev/sdb --script mklabel gpt mkpart media ext4 0% 100%
   sudo mkfs.ext4 -L media /dev/sdb1
   ```
   GPT because the older MBR style can't handle drives over 2 TB.
9. The old `/srv/media` only had empty folders (16K), so I copied them over with `rsync -a` and mounted the drive there for good. I added it to `/etc/fstab` by UUID, with `nofail` so `hermes` still boots if the drive ever dies:
   ```
   echo 'UUID=<uuid> /srv/media ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
   sudo systemctl daemon-reload
   sudo mount -a
   ```
   `mount -a` printing nothing meant the line was good, so it was safe to reboot later.
10. Made my user the owner so I can copy files in without `sudo`, and restarted the containers so they'd see the new drive:
    ```
    sudo chown -R <user>:<user> /srv/media
    docker restart jellyfin navidrome
    ```

## Verification
- The long self-test came back **Completed without error**.
- `df -h /srv/media` shows `/dev/sdb1`, 3.6T, mounted on `/srv/media`.
- Jellyfin and Navidrome restarted with the new drive mounted.

## Issues Hit
- **Couldn't get the drive cage open.** The front bezel has to come off first. After that, the cage swings up.
- **Didn't remember `hermes`'s password.** Reset it from the Proxmox host. Full write-up: [Forgot My VM's Password](Forgot-VM-Password-Reset-with-Guest-Agent.md).
- **`parted` wasn't installed, and installing it gave `404 Not Found`.** The package list on `hermes` was out of date, the same root cause as my [Tailscale install ticket](../07_Linux/Tailscale-Install-Disk-Full-Kernel-Mismatch.md). `sudo apt update` and then the install worked.
- **`rsync` wasn't installed on `hermes` either.** My backups run it on `olympus` and my PC, never on `hermes`. `sudo apt install rsync` fixed it.
- **The drive shows as 3.6T, not 4 TB.** Nothing's missing. Drive makers count 1 TB as 1,000,000,000,000 bytes, and Linux counts in TiB (1,099,511,627,776 bytes).

## Lesson
- Test a used drive before you trust it, while you can still return it. **PASSED** only means it isn't failing right now. The history and a full surface test tell you much more.
- Attach drives by their `/dev/disk/by-id/` name, not `sda` or `sdb`.
- Check which drive you're on before every `parted` or `mkfs`. On `hermes`, `sda` is the OS and `sdb` is the new drive. One wrong letter wipes the server.
- `fstab` mistakes can stop a machine from booting. Use `tee -a` (append, not overwrite), add `nofail`, and test with `mount -a` before rebooting.
- This drive isn't in the nightly backup. Anything on it needs a second copy somewhere else. My music stays on my phone too.

## Next
- Fill it with movies, shows, and music
