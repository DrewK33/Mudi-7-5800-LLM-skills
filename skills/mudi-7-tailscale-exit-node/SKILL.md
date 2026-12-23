---
name: Mudi 7 Tailscale and Exit Node
description: >-
  Use when checking Tailscale on the GL.iNet Mudi 7, checking whether it offers
  an exit node, or troubleshooting devices that use the Mudi as their Tailscale
  exit node or reach the home LAN through it.
---
# Mudi 7 Tailscale and Exit Node

## When to use
- Checking whether Tailscale on the Mudi is running and offering an exit node.
- A device using the Mudi exit node loses internet or LAN access.
- Tailscale devices cannot resolve DNS (see the AdGuard Home and DNS skill).

## Facts
- Tailscale is bundled in GL firmware. Installed version 1.92.5 (with GL 4.10.4 as of 2026-12-22). **Do not run `tailscale update` or `opkg upgrade tailscale`**; wait for a GL.iNet firmware update.
- The Mudi's Tailscale name is `mudi`. Its Tailscale IP has changed after factory resets and re-binds, so read the current one from `tailscale status`. Do not record Tailscale IPs in this skill.
- Settings live in `/etc/config/tailscale`. Current (2026-12-22): `enabled='1'`, `run_exit_node='1'`, `lan_enabled='1'`, `wan_enabled='1'`. Status shows "offers exit node".
- Admin page: **APPLICATIONS -> Tailscale**. Labels on this firmware include **Run Exit Node**, **Exit Node**, **Custom Exit Node**, **Allow Remote Access LAN**, and **Allow Remote Access WAN**. GL.iNet docs for firmware v4.9+ also call the LAN option **Advertise LAN Subnets**.
- Tailscale ACLs must allow the client to use exit nodes. A client tagged so that it cannot use exit nodes will fail until the tag or ACL is updated.
- A device that uses the Mudi as exit node can lose access to its own LAN. On 2026-12-10 a LAN device's local service only worked after Tailscale was turned off on that device for that reason.
- The Tailscale admin console controls exit node approval and subnet route approval.
- Carrier CGNAT: on 2026-12-10 a test showed no outside traffic arriving on the Mudi's cellular side, so port forwarding plus DDNS on the Mudi cannot reach the home network from the internet. Use Tailscale or a tunnel instead.

## Check (read-only, over SSH)
```sh
uci show tailscale
tailscale status                 # Mudi line says "offers exit node" when it does
tailscale debug prefs | grep -E 'AdvertiseRoutes|WantRunning'
```
On a client: `tailscale status` and `tailscale exit-node list`.

## Troubleshooting
1. Mudi offline in Tailscale: check `uci get tailscale.settings.enabled` and that the Tailscale process runs (`pgrep -af tailscaled`).
2. Exit node not offered: check `uci get tailscale.settings.run_exit_node` is `1`, and that the exit node is approved in the Tailscale admin console.
3. Client using the exit node has no internet: check DNS first (the DNS skill, `localservice` must be 0).
4. Client using the exit node cannot reach LAN devices: check whether LAN access is allowed for that exit node on the client, and **Allow Remote Access LAN** / **Advertise LAN Subnets** on the Mudi, with the subnet approved in the Tailscale admin console.
5. Do not re-bind or factory-reset the Mudi to fix Tailscale unless the owner asks.
