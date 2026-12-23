---
name: Mudi 7 Speed and Connection Troubleshooting
description: >-
  Use when internet on the GL.iNet Mudi 7 is slow (download or upload), when a
  device keeps dropping, or when you need to tell whether a problem is on the
  local link (Wi-Fi, Ethernet) or on the Mudi's cellular connection.
---
# Mudi 7 Speed and Connection Troubleshooting

## When to use
- The owner reports slow download or upload speed, or a device dropping offline.
- Deciding whether Wi-Fi, Ethernet, AdGuard Home, or the cellular link is the cause.

## Key facts
- The Mudi's internet comes from its cellular connection (T-Mobile 5G). The cellular link is the bottleneck, so Ethernet (1 Gbps link observed) and Wi-Fi (about 286 Mbps link observed) give about the same internet speed. Ethernet helps by staying connected when Wi-Fi drops.
- A USB cable from the Mudi to the PC may be charging only; check before assuming it carries traffic (see Power and Battery skill).
- AdGuard Home on the Mudi has lined up with slowdowns. On 2026-12-22 it was turned off and speed jumped about 100 Mbps; later it was on again with downloads around 23-31 Mbps, and after it was turned off again it was much faster.
- Speed tests differ: Speedtest by Ookla uses several connections and reads higher than a single download with curl. Compare like with like.
- Signal position matters. On 2026-12-22 a test was run with the Mudi near a window. Signal readings from the router are worth checking, but one reading does not prove the cause.
- Slow upload with fast download (for example 133 Mbps down, 0.5 Mbps up) was seen on 2026-12-22 both from a LAN computer and directly from the Mudi, so it was on the cellular side, not the cable or PC. Carrier throttling could not be confirmed from the router.

## Steps (read-only unless the owner asks for a change)
1. **Which local link is the computer using, and is it up?** On the computer, check the Ethernet and Wi-Fi adapters' link speed and state. On the Mudi: `cat /sys/class/net/eth0/carrier`, `cat /sys/class/net/eth0/speed`, `brctl show`.
2. **Is AdGuard Home on?** `uci get adguardhome.config.enabled` and `pgrep -af AdGuardHome`. If it is on and speed is low, tell the owner; turn it off only if they ask (see AdGuard Home and DNS skill).
3. **Is Network Acceleration on?** Check **NETWORK -> Network Acceleration**. Documented modes are **Auto**, **Hardware Acceleration** (Ethernet and Repeater), and **Software Acceleration** (Cellular). Official docs note that acceleration conflicts with Client Speed and Traffic Statistics and Client Speed Limit. The Mudi's page has also noted Parental Control, VPN with IPv6, and that toggling hardware acceleration reloads Wi-Fi (10 seconds to 1 minute).
4. **Cellular state:**
   ```sh
   ubus call cellular.network info '{"bus":"cpu","slot":1}'   # network mode, carrier
   ubus call cellular.sim status '{"bus":"cpu","slot":1}'     # signal strength
   ```
   Do not switch SIM slots. Do not record ICCIDs or IMEIs.
5. **Where is the slowdown?** Measure from the computer, then measure directly on the Mudi if possible. If both are slow, the problem is on the cellular side.
6. **Speed limits:** check the Mudi's speed limit / QoS settings are off before blaming the carrier.
7. Report plain results: which link, AdGuard on or off, acceleration on or off, measured speeds, and what is still unknown. Do not report traffic amounts or query counts.
