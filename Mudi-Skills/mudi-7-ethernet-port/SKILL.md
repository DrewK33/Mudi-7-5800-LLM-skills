---
name: Mudi 7 Ethernet Port (LAN vs WAN)
description: >-
  Use when checking or changing whether the GL.iNet Mudi 7's single Ethernet
  port works as a LAN port (for a wired device on the home network) or a WAN
  port (internet from an Ethernet source), or when a wired device plugged into
  the Mudi is not connecting.
---
# Mudi 7 Ethernet Port (LAN vs WAN)

## When to use
- A device is plugged into the Mudi's Ethernet port and you need to know which mode the port is in.
- The owner wants the port switched between LAN and WAN.

## Facts
- The Mudi 7 has one Ethernet port, labeled **Ethernet** in the firmware (`eth_ports_config_map`, port `eth0`). Its default mode is LAN. The port is 2.5G-capable; a 1 Gbps link is still a valid negotiated speed.
- **Current (2026-12-22): LAN mode.** `eth0` is bridged into `br-lan`, the Ethernet WAN interface is disabled, and `glconfig.general.wan2lan='1'`.
- In LAN mode the port behaves like a switch port on the home network: a wired device gets a 192.168.8.x address from the Mudi.
- Wired vs Wi-Fi: the Ethernet link can run at 1 Gbps (or up to 2.5 Gbps) while Wi-Fi linked slower, but both reach the internet through the same cellular link, so internet speed is about the same. The cable helps because it stays up when Wi-Fi drops.
- USB tethering (`rndis0`) is also bridged into the LAN, so a device tethered to the Mudi by USB gets a LAN address too.
- A USB-C-to-Ethernet adapter on the data USB-C port can add a second Ethernet interface for Dual-Ethernet WAN. That is separate from the built-in port.

## Check the mode (read-only, over SSH)
```sh
uci get eth_ports_config_map.wan.mode     # lan or wan
uci get glconfig.general.wan2lan
uci get network.wan.disabled             # 1 = Ethernet WAN off
brctl show                               # eth0 listed under br-lan means LAN mode
cat /sys/class/net/eth0/carrier          # 1 = cable linked
cat /sys/class/net/eth0/speed            # 1000 = 1 Gbps
```

## Change the mode (admin page)
1. Open `http://192.168.8.1` and log in.
2. Go to **NETWORK -> Ethernet Port**. On this Mudi the page shows **Ethernet Mode** / **Port Mode** and the port's current LAN or WAN state (the UI has used "Using as LAN, Change to WAN" or "Using as WAN, Change to LAN").
3. The Internet page's Ethernet section shows the same state (it has used "WAN port has been used as LAN. You can set it back to WAN below").
4. If the page asks you to unplug the Ethernet cable first ("First, please unplug the Ethernet cable..."), unplug it, switch, then plug it back in.
5. Switching the port to WAN takes it off the home LAN. If the computer you are working from is wired to that port, you lose that connection, so do it from Wi-Fi or the touchscreen.
6. Re-check with the commands above.

## Notes
- Keep the port in LAN mode for normal home use unless the owner asks to switch it.
- Do not record wired client LAN addresses in this skill.
