# Raspberry Pi 3B+ NAS + Tailscale — Learning Path & Resource Guide

## 1. Path Overview
- **Goal:** Turn a **Raspberry Pi 3B+** and **500GB USB HDD** into a private, authenticated Samba NAS accessible from anywhere via **Tailscale (WireGuard)**—with zero open router ports—plus automated weekly `rsync` backups.
- **Starting Level:** Complete beginner (Level 1; zero assumed Linux/networking knowledge).
- **Format:** 100% free, written documentation, official guides, and step-by-step text tutorials (no videos required).
- **Target Window:** **Jan 1 – Jan 31, 2027** (4 weeks, running alongside ZaPoll + ongoing Q1 projects).
- **Estimated Total Time:** **`25 hrs`** (`20 hrs` core study & labs + `5 hrs` buffer/troubleshooting).

---

## 2. Step-by-Step Curriculum & Curated Resources

### Phase 0: Linux CLI & Permissions Primer *(~1 hr, folded into Week 1)*
> Skip only if you are already comfortable navigating directories, editing files with `nano`, and using `sudo`, `chown`, and `chmod`.

**What You Will Learn:**
- Navigating the Linux filesystem (`/mnt`, `/etc`, `/var/log`) and running commands with `sudo`.
- Understanding Linux users, groups, ownership (`chown`), and read/write/execute permissions (`chmod`).
- Editing system config files safely in `nano` and backing up configs before changing them.

**Written Resources:**
- [Ubuntu: The Linux Command Line for Beginners](https://ubuntu.com/tutorials/command-line-for-beginners) *(Free / Official Tutorial)* — Clear, zero-jargon walkthrough of terminal basics, file manipulation, and `sudo`.
- [Raspberry Pi Official Documentation: Using Linux](https://www.raspberrypi.com/documentation/computers/using_linux.html) *(Free / Official Docs)* — Pi-specific primer on the filesystem, users, permissions, and package management (`apt`).

**Self-Check:** Can you create a directory under `/tmp`, change its owner, edit a text file in `nano`, and explain what `chmod 775` means?

---

### Phase 1: Headless OS Setup & SSH Key Hardening — `4 hrs` *(Week 1)*

**What You Will Learn:**
- Flashing **Raspberry Pi OS Lite (64-bit or 32-bit)** with Raspberry Pi Imager and pre-configuring hostname, user, and SSH (headless—no monitor/keyboard needed).
- Finding your Pi on your local network over **Ethernet** (`<hostname>.local` or router DHCP lease).
- Generating an `ed25519` SSH key pair, copying the public key to the Pi (`ssh-copy-id`), and disabling password login in `/etc/ssh/sshd_config`.

**Written Resources:**
- [Raspberry Pi Docs: Getting Started (Imager & OS Customisation)](https://www.raspberrypi.com/documentation/computers/getting-started.html) *(Free / Official Docs)* — Authoritative instructions for flashing Raspberry Pi OS Lite with headless customization enabled.
- [Raspberry Pi Docs: Remote Access (SSH)](https://www.raspberrypi.com/documentation/computers/remote-access.html) *(Free / Official Docs)* — Official reference for enabling SSH, connecting from Linux/macOS/Windows, and setting up passwordless SSH keys.
- [DigitalOcean: How to Set Up SSH Keys on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-set-up-ssh-keys-on-ubuntu) *(Free / Written Tutorial)* — Applies directly to Debian/Raspberry Pi OS; covers `ssh-keygen -t ed25519`, `ssh-copy-id`, `~/.ssh` permissions (`700`/`600`), and disabling `PasswordAuthentication`.

**Milestone / "Done When" Check:**
- Flash Pi OS Lite, connect via Ethernet, log in with SSH keys, disable SSH password auth, reboot the Pi, and reconnect with **zero password prompt**.

---

### Phase 2: 500GB HDD Formatting (`ext4`) & `/etc/fstab` Auto-Mount — `4 hrs` *(Week 1)*

**What You Will Learn:**
- Inspecting attached block devices and partitions (`lsblk`, `fdisk -l`, `sudo blkid`).
- Partitioning and formatting the 500GB USB HDD as **`ext4`** (native Linux permissions & reliability).
- Creating a mount point (`/mnt/nas`), mounting by **`UUID`** (not `/dev/sda1`, which can change across reboots), and configuring `/etc/fstab` with `defaults,noatime,nofail`.
- Testing `/etc/fstab` safely with `sudo mount -a` before rebooting, and setting directory ownership (`chown`).

**Written Resources:**
- [Raspberry Pi Docs: Configuration (External Storage)](https://www.raspberrypi.com/documentation/computers/configuration.html) *(Free / Official Docs)* — Official Pi guide to external USB storage, mounting, and `fstab` basics.
- [Pi My Life Up: How to Mount a USB Drive on the Raspberry Pi](https://pimylifeup.com/raspberry-pi-mount-usb-drive/) *(Free / Written Tutorial)* — Beginner-friendly, Pi-specific walkthrough covering `blkid`, UUIDs, creating mount directories, and `fstab` persistence.
- [ArchWiki: fstab](https://wiki.archlinux.org/title/Fstab) *(Free / Reference Docs)* — Best technical reference for understanding every column of `/etc/fstab` and options like `nofail` and `noatime`.

**Milestone / "Done When" Check:**
- 500GB HDD is formatted `ext4`, auto-mounts at `/mnt/nas` after a reboot, **and** the Pi still boots cleanly over SSH if the HDD is unplugged (`nofail` verified).

---

### Phase 3: Samba Local Network Share (`[PiNAS]`) — `6 hrs` *(Week 2)*

**What You Will Learn:**
- Installing Samba (`samba`, `samba-common-bin`) and understanding how Samba user accounts (`smbpasswd -a`) map onto Linux system users.
- Backing up and editing `/etc/samba/smb.conf` to define a private `[PiNAS]` share pointing to `/mnt/nas` with `valid users`, `guest ok = no`, `read only = no`, `create mask`, and `directory mask`.
- Validating syntax with `testparm` and managing the daemon via `systemctl restart smbd`.
- Connecting from your laptop/desktop on the LAN and verifying that guest/unauthenticated access is blocked.

**Written Resources:**
- [Raspberry Pi Official Tutorial: How to Build a Raspberry Pi NAS](https://www.raspberrypi.com/tutorials/how-to-build-a-raspberry-pi-nas/) *(Free / Official Tutorial)* — End-to-end official guide tailored specifically to building a Samba NAS on a Raspberry Pi.
- [Pi My Life Up: How to Setup a Raspberry Pi Samba Server](https://pimylifeup.com/raspberry-pi-samba/) *(Free / Written Tutorial)* — Clear, step-by-step Pi walkthrough for `smb.conf`, `smbpasswd`, and connecting from Windows/macOS/Linux.
- [DigitalOcean: How To Set Up a Samba Share on Ubuntu](https://www.digitalocean.com/community/tutorials/how-to-set-up-a-samba-share-for-a-small-organization-on-ubuntu) *(Free / Written Tutorial)* — Deeper explanation of multi-user permissions, `valid users`, and hardening share access.
- [Samba Official Manual: `smb.conf(5)`](https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html) *(Free / Official Reference)* — Authoritative lookup for any `smb.conf` directive when debugging permissions or masks.
- [ArchWiki: Samba](https://wiki.archlinux.org/title/Samba) *(Free / Reference Docs)* — Great troubleshooting reference for client mounts, permissions, and SMB protocol behavior.

**Milestone / "Done When" Check:**
- You can read, write, and delete files in `[PiNAS]` from your laptop on home Wi-Fi/LAN using your Samba credentials, and anonymous/guest login is rejected.

---

### Phase 4: Tailscale Remote Access (Zero Open Router Ports) — `4 hrs` *(Week 3)*

**What You Will Learn:**
- How Tailscale builds an encrypted WireGuard mesh (**tailnet**) using NAT traversal—eliminating router port forwarding (especially keeping SMB port `445` closed to the public internet).
- Installing Tailscale on Raspberry Pi OS, authenticating via `sudo tailscale up`, and retrieving the Pi's private `100.x.x.x` IP (`tailscale ip -4`).
- Using **MagicDNS** so you can reach your Pi by hostname instead of memorizing IPs, and checking `tailscale status` to confirm direct vs. relayed (DERP) connections.
- Connecting to `smb://<tailscale-ip>/PiNAS` from your phone (on mobile data) and laptop (off home Wi-Fi).

**Written Resources:**
- [Tailscale KB: How Tailscale Works](https://tailscale.com/kb/1150/how-tailscale-works) *(Free / Official Docs)* — Concise conceptual overview of WireGuard tunnels, NAT traversal, and why you don't need open router ports. *(Optional deep dive: [How Tailscale Works — Blog](https://tailscale.com/blog/how-tailscale-works)).*
- [Tailscale KB: Install Tailscale on Linux (Raspberry Pi OS)](https://tailscale.com/kb/1031/install-linux) *(Free / Official Docs)* — Official installation script and Debian/Raspberry Pi OS setup instructions.
- [Tailscale KB: MagicDNS](https://tailscale.com/kb/1081/magicdns) *(Free / Official Docs)* — How to reach your Pi NAS via a clean hostname across your tailnet.
- [Pi My Life Up: Installing Tailscale on the Raspberry Pi](https://pimylifeup.com/raspberry-pi-tailscale/) *(Free / Written Tutorial)* — Pi-specific walkthrough covering install, authentication, and verifying connectivity.

**Milestone / "Done When" Check:**
- Router has **zero** port `445` forwarding rules. On **mobile data** (Wi-Fi off), connect to `smb://<tailscale-ip>/PiNAS`, upload a test file, and open it back from the 500GB HDD.

---

### Phase 5: Automated Backups (`rsync` + `cron`) — `2 hrs` *(Week 3)*

**What You Will Learn:**
- Using `rsync` flags (`-avh`, `--delete`, `--dry-run`) and understanding the critical **trailing slash (`/`)** rule on source directories.
- Writing a clean Bash backup script that copies target data into `/mnt/nas/backups`, logs timestamps, records disk space with `df -h`, and checks exit codes.
- Scheduling recurring jobs with `crontab -e` using 5-field cron expressions and verifying execution via logs.

**Written Resources:**
- [DigitalOcean: How To Use Rsync to Sync Local and Remote Directories](https://www.digitalocean.com/community/tutorials/how-to-use-rsync-to-sync-local-and-remote-directories) *(Free / Written Tutorial)* — Clear explanation of `-a`, `-v`, `--delete`, `--dry-run`, and trailing slash behavior.
- [DigitalOcean: How To Use Cron To Automate Recurring Tasks](https://www.digitalocean.com/community/tutorials/how-to-use-cron-to-automate-recurring-tasks-on-ubuntu) *(Free / Written Tutorial)* — Practical guide to `crontab -e`, absolute paths in scripts, redirecting output to log files, and checking `journalctl -u cron`.
- [ArchWiki: Rsync](https://wiki.archlinux.org/title/Rsync) *(Free / Reference Docs)* — Concise reference for backup patterns, exclusions, and incremental snapshots.
- [Crontab Guru](https://crontab.guru/) *(Free / Interactive Reference)* — Quick interactive checker to verify your weekly cron expression before saving it.

**Milestone / "Done When" Check:**
- Backup script runs cleanly on demand (tested with `--dry-run` first, then live), writes timestamp + `df -h` to a log file, and is scheduled weekly in `crontab`.

---

## 3. Checkpoints & Common Pitfalls

| Pitfall | Why It Happens | How to Prevent / Fix |
| :--- | :--- | :--- |
| **HDD disconnects or Pi reboots randomly** | Pi 3B+ USB ports can't reliably power a spinning 2.5" HDD on a weak PSU. | Use a proper **`5V 2.5A`** Pi power supply (or a powered USB hub). Check `dmesg \| grep -i voltage` for under-voltage warnings. |
| **Pi refuses to boot when HDD is unplugged** | Missing `nofail` option in `/etc/fstab` causes systemd to hang waiting for the drive. | Always include `defaults,noatime,nofail` in `/etc/fstab` and test with `sudo mount -a` before rebooting. |
| **"Permission Denied" in Samba despite right password** | Samba permissions **and** underlying Linux `ext4` permissions both apply; the stricter one wins. | Ensure `/mnt/nas` is owned by your Samba user (`sudo chown -R <user>:<user> /mnt/nas`) and `valid users` matches. |
| **`.local` hostname doesn't resolve on SSH** | Some routers or Windows configs block mDNS. | Grab the Pi's IP from your router's DHCP table (and set a **DHCP reservation** so the LAN IP stays static). |
| **Accidental data wipe with `rsync --delete`** | Missing or misplaced trailing `/` on the source path syncs the wrong folder level. | **Always** test with `rsync -avh --dry-run --delete` first and inspect the output before running live. |
| **Exposing SMB to the public internet** | Forwarding port `445` on your router opens Samba to automated attacks. | Never forward port `445`. Keep all remote access strictly inside Tailscale. |

---

## 4. January 2027 Execution Roadmap (Fitted to Your Master Schedule)

### Time Capacity Summary *(from [2027 Master Timeline](../README.md))*
- **Schedule Context:** Work `06:00–15:00` Mon–Fri; **Thu & Fri evenings off**; Sat–Sun morning & evening protected with girlfriend.
- **Coding/Learning Windows:** Mon–Wed `16:30–20:30` (`4 hrs/day`) + Sat–Sun `11:45–15:45` (`4 hrs/day`) = **`20.0 hrs/wk`** coding/learning net *(separate from `7.5 hrs/wk` Steam & `3.0 hrs/wk` weekly buffer)*.
- **Concurrent January Projects:** Pi NAS (`25 hrs` total) runs alongside **ZaPoll** (`230 hrs`, Jan–Mar), **Q1 Crypto** (`~1.5 hrs/wk`), and **Pico/ESP** (`~1 hr/wk`).

### Phased Weekly Allocation (Jan 1 – Jan 31, 2027)

| Week | Pi NAS Hours | Active NAS Phases | Remaining Weekly Coding Budget (ZaPoll + Ongoing) |
| :--- | ---: | :--- | ---: |
| **Week 1** *(Jan 1–7)* | `8 hrs` | Phase 0 (Primer) + Phase 1 (Headless OS & SSH, `4h`) + Phase 2 (HDD `ext4` & `fstab`, `4h`) | `12 hrs` |
| **Week 2** *(Jan 8–14)* | `6 hrs` | Phase 3 (Samba `[PiNAS]` Share & Permissions, `6h`) | `14 hrs` |
| **Week 3** *(Jan 15–21)* | `6 hrs` | Phase 4 (Tailscale Remote Access, `4h`) + Phase 5 (`rsync` + `cron` Backups, `2h`) | `14 hrs` |
| **Week 4** *(Jan 22–31)* | `5 hrs` | **Buffer / Troubleshooting / Final Completion Gate** *(reclaim for ZaPoll if done early)* | `15 hrs` |
| **Total** | **`25 hrs`** | **All Phases + 20% Buffer Complete** | **`55 hrs`** |

### Sample Weekly Block Split (e.g., Week 1 — `8 hrs` Pi NAS)
- **Monday (`16:30–20:30`, 4h):** Phase 0 quick read + Phase 1 (Flash Pi OS Lite, Ethernet boot, SSH keys & hardening).
- **Tuesday (`16:30–20:30`, 4h):** ZaPoll / Q1 ongoing.
- **Wednesday (`16:30–20:30`, 4h):** ZaPoll / Q1 ongoing.
- **Thursday & Friday:** Completely off (protected).
- **Saturday (`11:45–15:45`, 4h):** Phase 2 (Format 500GB HDD `ext4`, `blkid`, `/etc/fstab` with `nofail`, reboot tests).
- **Sunday (`11:45–15:45`, 4h):** ZaPoll / weekly review (take notes in [NOTES.md](./NOTES.md)).

### Risks & Adjustments
- **Hardware snag (power supply / USB enclosure / SD card):** If Phase 1 or 2 hits a hardware issue, pull up to `5 hrs` from Week 4's dedicated buffer without impacting ZaPoll's Q1 timeline.
- **Finish early:** Because Weeks 1–3 complete all `20 hrs` of core labs, any unused buffer from Week 4 rolls straight into ZaPoll.
