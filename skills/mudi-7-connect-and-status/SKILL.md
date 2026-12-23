---
name: Mudi 7 Connect and Status
description: >-
  Use when connecting to a GL.iNet Mudi 7 (GL-E5800) over SSH from a
  LAN-connected computer, opening its admin pages, or checking its status
  (firmware, uptime, interfaces, services) without changing anything.
---
# Mudi 7 Connect and Status

## When to use
- Before any other Mudi skill, to get a shell on the router.
- When asked whether the Mudi is up, what firmware it runs, or what is connected.

## Access
- LAN address: `192.168.8.1` (LAN 192.168.8.0/24). SSH user: `root`, port 22.
- From a LAN-connected computer, use key auth (the computer's SSH agent serves keys; the matching public key is stored on the Mudi):
  ```sh
  ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o ConnectTimeout=10 root@192.168.8.1
  ```
- Run one command without opening a shell:
  ```sh
  ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o ConnectTimeout=10 -o BatchMode=yes root@192.168.8.1 "uptime"
  ```
- Tailscale: the Mudi is on the tailnet as `mudi`. Its Tailscale IP has changed after resets and re-binds, so read the current one from `tailscale status` on the Mudi instead of relying on an old note.
- GL.iNet admin page: `http://192.168.8.1` (nginx, ports 80/443).
- LuCI (advanced OpenWrt UI): ports 8080 (http) and 8443 (https). Open it from **SYSTEM -> Advanced Settings -> Go To LuCI** in the admin page.
- Admin and Wi-Fi passwords stay in a password manager. Do not write them into notes or skills.

## Read-only status checks (run over SSH)
```sh
cat /etc/glversion                 # GL firmware version (4.10.4 as of 2026-12-22)
cat /etc/openwrt_release           # OpenWrt base (23.05.4)
uptime
ip -br addr                        # interfaces and addresses
brctl show                         # what is bridged into br-lan (eth0, rndis0, wlan0, wlan1)
cat /sys/class/net/eth0/carrier /sys/class/net/eth0/speed   # Ethernet link up (1) and speed (1000 = 1 Gbps)
cat /tmp/dhcp.leases               # DHCP leases
df -h /overlay                     # free space on the writable layer
```
When reporting leases or clients, do not copy client names, SSIDs, or LAN addresses into this skill or into a public note. Summarize counts and link state instead.

## Current layout (read 2026-12-22)
- Firmware GL 4.10.4 on OpenWrt 23.05.4. The device boots from A/B slots (slot suffix `_a`).
- `br-lan` (192.168.8.1) holds `eth0` (Ethernet port, LAN mode), `rndis0` (USB tethering), `wlan0` and `wlan1`.
- Cellular internet runs on `rmnet_data0` (interface `modem_cpu`). Carrier T-Mobile, 5G (NR5G).
- Wi-Fi: 2.4 GHz and 5 GHz SSIDs are in use. The 6 GHz radio and guest networks are disabled. Do not record SSIDs in this skill. On this model, 5 GHz and 6 GHz cannot be enabled at the same time.
- Hardware: no microSD slot, two nano-SIM slots plus eSIM, 8 GB eMMC, 2 GB RAM. Extra storage uses the 10 Gbps data USB-C port. The other USB-C port is power-only.

## Safety
- Never run `opkg upgrade`. Never switch SIM slots.
- Status checks are read-only. Do not change settings unless the task asks for it.
