# 02 — Raspberry Pi 3B+ NAS + Tailscale VPN

## Overview
- **Goal:** Turn your **Raspberry Pi 3B+** + **500GB HDD** into a secure NAS accessible from anywhere via **Tailscale / WireGuard** — with zero open router ports.
- **Priority:** Medium (Early Win)
- **Target Window:** **Jan 1 – Jan 31, 2027**
- **Time Budget:** `25 hrs` *(`20 hrs` core labs + `5 hrs` buffer/troubleshooting)*

---

## Step-by-Step Timeline & Labs

| Step | Time | Target Week | Read (Free Official Docs) | Lab & "Done When" Check |
| :--- | ---: | :--- | :--- | :--- |
| **1. Headless OS & SSH** | `4 hrs` | Wk 1 | [Raspberry Pi Getting Started](https://www.raspberrypi.com/documentation/computers/getting-started.html) | Flash Pi OS Lite, connect via **Ethernet**, enable SSH keys, disable password auth. *Done:* Reconnect after reboot with zero password prompt. |
| **2. Drive Format & `/etc/fstab`** | `4 hrs` | Wk 1 | [Raspberry Pi Config Docs](https://www.raspberrypi.com/documentation/computers/configuration.html) | Format 500GB HDD as `ext4`, get `UUID` via `blkid`, mount to `/mnt/nas` with `nofail` in `/etc/fstab`. *Done:* Auto-mounts on reboot; still boots if unplugged. |
| **3. Samba Local Share** | `6 hrs` | Wk 2 | [Samba Official Docs](https://www.samba.org/samba/docs/) | Configure `[PiNAS]` share in `/etc/samba/smb.conf` with `valid users` and `smbpasswd`. *Done:* Read/write works on LAN; guest access blocked. |
| **4. Tailscale Remote Access** | `4 hrs` | Wk 3 | [Tailscale Knowledge Base](https://tailscale.com/kb/) | Install Tailscale on Pi + phone + laptop; verify router has **no** port `445` forwarding. *Done:* Upload & open a file from mobile data using `smb://<tailscale-ip>/PiNAS`. |
| **5. Backup Automation** | `2 hrs` | Wk 3 | `man rsync`, `man df`, `man crontab` | Write a weekly `rsync` backup script to `/mnt/nas/backups` logging timestamp & `df -h`. *Done:* Script runs cleanly on demand. |

---

## Hardware Notes & Pitfalls
- **Ethernet only:** Pi 3B+ Wi-Fi is 2.4GHz only; use Ethernet for reliable NAS transfers.
- **Speed expectations:** USB 2.0 + 100Mbps Ethernet caps real throughput around `10–35 MB/s` — great for documents, Obsidian vault backups, and light media.
- **Security:** Never expose Samba port `445` to the public internet. Tailscale/WireGuard handles remote encryption safely.
- **Power:** Use a proper `5V 2.5A` power supply so the 500GB HDD doesn't brown out.

## Completion Gate
- [ ] Read & write a file on your 500GB HDD from **outside home Wi-Fi** over Tailscale.
- [ ] Weekly backup script tested at least once.
