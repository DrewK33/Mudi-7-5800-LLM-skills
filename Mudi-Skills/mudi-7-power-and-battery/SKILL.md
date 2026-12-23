---
name: Mudi 7 Power and Battery
description: >-
  Use when checking the GL.iNet Mudi 7's battery or charging state, working out
  which USB-C port does what, or checking idle timeouts, standby and power-off
  settings.
---
# Mudi 7 Power and Battery

## When to use
- Checking whether the Mudi is charging and its battery level.
- Working out whether a USB-C cable is only power or also a data/network link.
- Checking whether idle timeouts or standby could be turning things off.

## Ports
- Two USB-C ports: one is a 10 Gbps **data** port (USB storage, USB tethering, OTG; power in and out), the other is **power-only** (power in and out). The USB & Power page notes that USB settings apply only to the data port and do not affect the power-only port.
- A USB cable from the Mudi to a PC can be charging only. On 2026-12-22 the Mudi showed charging over USB while its USB network link (`rndis0`) was down and the PC had no USB network adapter, so that cable was only charging.

## Check battery and charging (read-only, over SSH)
```sh
for f in /sys/class/power_supply/*; do echo "$f"; grep -E 'TYPE|STATUS|CAPACITY|ONLINE|HEALTH' $f/uevent; done
```
- `cw221X-bat` shows battery `CAPACITY` (percent) and `HEALTH`.
- `charger` shows `STATUS` (for example `Charging`) and `ONLINE=1` when power is connected.
- Current (2026-12-22): charging over USB, battery 100%, health Good.
- Is USB acting as a network link? `ip -br link show rndis0` (DOWN means no USB network link) and `brctl show`.

## Idle, standby and power-off settings
Admin page: **SYSTEM -> USB & Power**, **Power** section. Documented labels: **Wi-Fi Idle Timeout**, **Ethernet Idle Timeout**, **Power Off Timeout**, **Power On with Charger**, **Auto Standby** (the UI files on this Mudi also use **Auto System Standby**; "never" is an option for the timeouts).
The standby description on the device: when enabled, if Ethernet, Wi-Fi and Repeater are idle and no USB device is connected, the device enters system standby, cellular enters low power mode, and the power-off countdown begins.

Current values (2026-12-22, `/etc/config/lpm`):
```sh
uci show lpm
# phy_sleep_time='0'  wifi_sleep_time='0'  auto_shutdown_time='18000'  system_sleep_enable='1'
ubus call lpm get_status '{}'    # phy_sleep, wifi_sleep, power_insert
```

## Touchscreen
- The screen auto-locks after 300 seconds and is passcode protected. Do not record the passcode here.
- The touchscreen depends on GL's backend. When `opkg upgrade` broke that backend on 2026-12-10, the touchscreen upgrade could not be used either.
