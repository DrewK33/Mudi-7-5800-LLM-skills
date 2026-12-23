---
name: Mudi 7 Safe Updates and Recovery
description: >-
  Use before installing or updating packages, updating Tailscale, or updating
  firmware on the GL.iNet Mudi 7, and when the GL.iNet admin page stops loading
  after a package change.
---
# Mudi 7 Safe Updates and Recovery

## When to use
- Before any `opkg` install or update on the Mudi.
- Before a firmware update.
- When the GL admin page at `http://192.168.8.1` spins forever or will not load.

## Rules
1. **Never run `opkg upgrade`** (with or without a package name) on the Mudi 7.
2. `opkg update` is fine, and so is installing a specific package with `opkg install <package>`.
3. **Do not run `tailscale update` or `opkg upgrade tailscale`.** Tailscale comes with GL firmware; wait for a GL.iNet firmware update.
4. Check free space first: `df -h /overlay`.
5. Back up config before changing packages or firmware, and check the result afterwards.

## What happened on 2026-12-10
- `opkg upgrade` broke GL.iNet's backend. The GL admin page spun forever, while LuCI (ports 8080/8443) and SSH still worked.
- Recovery by flashing from LuCI failed with **"rootfs_data not found"**, because the Mudi 7 uses A/B system slots.
- The touchscreen upgrade could not be used because the screen depends on the same broken backend.
- A config backup was saved. Do not restore it unless the owner asks.

## If the GL admin page stops loading
1. Confirm SSH still works: `ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o ConnectTimeout=10 -o BatchMode=yes root@192.168.8.1 "uptime"`.
2. Check whether LuCI still loads on port 8080.
3. Find out what changed recently (packages installed or upgraded) before trying anything.
4. Do not flash from LuCI. Do not factory-reset without the owner's decision, because a reset wipes settings.
5. Report what you found and let the owner decide on recovery.

## Firmware
- Current firmware: GL 4.10.4 (OpenWrt 23.05.4), read 2026-12-22. GL download center: https://dl.gl-inet.com/router/e5800
- Firmware updates go through **SYSTEM -> Upgrade** in the admin page (**Online Upgrade** or **Local Upgrade**). **Keep Settings** retains configuration; do not keep settings when downgrading. If extra packages were installed, reconnect to the internet after the upgrade and open **APPLICATIONS -> Plug-ins** so they can reinstall. Only update firmware when the owner asks. Keep the power on during the upgrade.
- GoodCloud is kept off.

## Reset
- **SYSTEM -> Reset Firmware**, button **Delete All and Reboot**, wipes all settings, applications and data. Do not power off during the reset.
- Factory reset was done once on 2026-12-05; afterwards Tailscale had to be re-bound and got a new Tailscale IP.
