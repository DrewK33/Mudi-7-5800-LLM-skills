---
name: Mudi 7 AdGuard Home and DNS
description: >-
  Use when checking, turning off, or turning on AdGuard Home on the GL.iNet
  Mudi 7, when DNS fails for LAN or Tailscale devices, or when internet speed
  drops and AdGuard Home is suspected.
---
# Mudi 7 AdGuard Home and DNS

## When to use
- The owner asks whether AdGuard Home is on or off, or asks to turn it off or on.
- Devices on the Mudi or on Tailscale cannot resolve names.
- Internet speed is slow and you want to rule AdGuard Home in or out.

## How DNS is set up on the Mudi
- AdGuard Home config: `/etc/AdGuardHome/config.yaml`. Its DNS listens on port **3053**, and its web UI address is port 3000.
- The on/off switch is `adguardhome.config.enabled` in UCI (`1` on, `0` off). The init script `/etc/init.d/adguardhome` exits without starting if it is `0`, even though the boot link `S99adguardhome` exists.
- With AdGuard Home enabled, the router can force client DNS through AdGuard Home. The admin page toggle is **APPLICATIONS -> AdGuard Home**; the related option is **AdGuard Home Handle Client Requests** (firewall rules send client DNS to AdGuard Home instead of dnsmasq).
- With AdGuard Home disabled, `dnsmasq` answers DNS on port 53 for the LAN, the USB and Wi-Fi links, and the Tailscale address, and forwards to the carrier DNS.
- `dnsmasq` setting `localservice='0'`: on 2026-12-11, after Tailscale DNS on the Mudi broke internet on Tailscale devices, this was set to 0 so the Mudi answers DNS over Tailscale. Keep it at 0.
- **Current (2026-12-22): AdGuard Home is off** (`enabled='0'`, no AdGuardHome process). Earlier that day it was turned off because it appeared to slow the connection (about 100 Mbps faster afterwards). It was later found back on with speeds around 30 Mbps, then turned off again.

## Check (read-only, over SSH)
```sh
uci get adguardhome.config.enabled        # 1 = on, 0 = off
pgrep -af AdGuardHome || echo "AdGuard Home not running"
netstat -lnup | grep ':53 '               # who answers DNS on port 53
uci get dhcp.@dnsmasq[0].localservice     # should be 0
nslookup google.com 192.168.8.1           # from a client: does the Mudi resolve names
```
Report a plain on/off and working/not-working status, not query counts.

## Turn AdGuard Home off or on
Preferred: use the **AdGuard Home** page in the GL.iNet admin page at `http://192.168.8.1` (**APPLICATIONS -> AdGuard Home**) and use its enable switch, then **Apply**.

Over SSH, only when asked to change it:
```sh
# turn off
uci set adguardhome.config.enabled='0'
uci commit adguardhome
/etc/init.d/adguardhome stop
/etc/init.d/dnsmasq restart

# turn on
uci set adguardhome.config.enabled='1'
uci commit adguardhome
/etc/init.d/adguardhome start
```
The stop/start reloads the firewall, which is how the init script hands DNS between dnsmasq and AdGuard Home.

## Verify after a change
1. `uci get adguardhome.config.enabled` shows the wanted value.
2. `pgrep -af AdGuardHome` shows the process only when it should be on.
3. A client on the Mudi resolves names (`nslookup google.com 192.168.8.1`) and can browse.
4. If speed was the reason, re-test with a multi-connection speed test such as Speedtest by Ookla. Single-stream downloads read lower than Ookla.

## If DNS breaks over Tailscale
- Check `uci get dhcp.@dnsmasq[0].localservice`. If it is not `0`, setting it back to `0` and restarting dnsmasq is what fixed it on 2026-12-11:
  ```sh
  uci set dhcp.@dnsmasq[0].localservice='0'
  uci commit dhcp
  /etc/init.d/dnsmasq restart
  ```
