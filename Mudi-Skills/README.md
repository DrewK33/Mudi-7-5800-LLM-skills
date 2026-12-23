# Mudi 7 Skills (GL.iNet GL-E5800)

How to work a GL.iNet Mudi 7 5G router, which is the home router at 192.168.8.1 on LAN 192.168.8.0/24.
Each skill is a folder with a SKILL.md that says when to use it and gives the steps.
Settings listed as "current" were read from the Mudi on 2026-12-22 and can change, so check before relying on them.

| Skill | Folder | Use it for |
| --- | --- | --- |
| Connect and check status | mudi-7-connect-and-status | SSH from a LAN computer, admin pages, firmware, uptime, read-only status checks |
| Ethernet port LAN vs WAN | mudi-7-ethernet-port | The single Ethernet port, currently a LAN port |
| AdGuard Home and DNS | mudi-7-adguard-and-dns | Turning AdGuard Home off or on, where DNS goes, DNS over Tailscale |
| Tailscale and exit node | mudi-7-tailscale-exit-node | Tailscale on the Mudi, exit node, remote LAN access |
| SMS | mudi-7-sms | Sending texts, checking received texts, polling for replies |
| Power and battery | mudi-7-power-and-battery | USB-C ports, charging, battery, idle timeouts, standby |
| Safe updates and recovery | mudi-7-safe-updates-and-recovery | Package rules, the opkg upgrade breakage, firmware, reset |
| Speed and connection troubleshooting | mudi-7-speed-and-connection-troubleshooting | Slow downloads or uploads, drops, telling local links from the cellular link |

## Rules for every skill
- **Never run `opkg upgrade`** on the Mudi 7. On 2026-12-10 it broke GL.iNet's admin backend. `opkg update` plus installing specific packages is fine.
- **Never switch SIM slots** or change cellular settings casually. Switching SIMs drops the home internet.
- Do not flash firmware from LuCI to recover the Mudi. On 2026-12-10 that failed with "rootfs_data not found" because the Mudi 7 uses A/B system slots.
- Do not run `tailscale update` or `opkg upgrade tailscale`. Wait for a GL.iNet firmware update instead.
- Back up config before changing anything, and check the result afterwards.
- Keep passwords, screen passcodes, phone numbers, ICCIDs and IMEIs out of these files.
- When reporting on the Mudi, Tailscale or AdGuard, give a plain working-or-not status instead of traffic amounts or query counts.
