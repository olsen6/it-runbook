# Forgot My VM's Password: Reset It from Proxmox with the Guest Agent

| Field | Details |
|---|---|
| **Type** | Ticket |
| **Category** | Linux / Account Access |
| **Environment** | Debian 13 VM (`hermes`) on Proxmox VE 9.2 (`olympus`), QEMU guest agent |
| **Status** | Resolved |
| **Tools** | `qm guest exec`, `qm guest passwd`, SSH |
| **Skills** | Password resets, admin access through the hypervisor, reading error messages |

## Problem
I needed to SSH into `hermes` to set up a new drive, and I didn't remember my user's password at all.

## Diagnosis
1. **The guest agent was my way in.** `hermes` runs the QEMU guest agent, a small helper that lets the Proxmox host run commands inside the VM without logging in. I turned it on when I made the VM.
2. **My first reset failed:**
   ```
   chpasswd: (user yourusername) pam_chauthtok() failed, error:
   Authentication token manipulation error
   ```
   The agent worked, since it got as far as running `chpasswd` inside `hermes`. But I'd typed the placeholder name from the instructions I was following instead of my real username.
   - **Root cause:** that user didn't exist, so there was no password to change.
3. **Found the real username from outside the VM.** Every user gets a folder in `/home` named after them:
   ```
   qm guest exec 100 -- ls /home
   ```
   The answer came back as `"out-data" : "<user>\n"`. The `\n` is just the end of the line, and `"exitcode" : 0` means the command worked.

## Resolution
1. Set a new password from the Proxmox shell, typing it twice when it asked:
   ```
   qm guest passwd 100 <user>
   ```
2. SSH'd into `hermes` with the new password, and `sudo` worked.

## Lesson
- "Authentication token manipulation error" can just mean the user doesn't exist. Check the username before anything else.
- Anyone with root on the Proxmox host can reset passwords inside any VM running the guest agent. That's handy for me, and it's also a reason to lock down the Proxmox login with 2FA.
- Save passwords in a password manager the day I set them.
