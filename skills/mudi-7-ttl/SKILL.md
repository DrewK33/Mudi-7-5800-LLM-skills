---
name: Mudi 7 TTL
description: >-
  Use when setting up, checking, fixing, or rolling back conditional TTL /
  IPv6 hop-limit 64 handling on a GL.iNet Mudi 7 (GL-E5800) 5G cellular router
  over local SSH, so tethered/client traffic leaves the modem with TTL 64 while
  traceroute and other custom-TTL traffic keep working, and the rules survive
  reboots and modem reconnects.
---
# Mudi 7 TTL (Conditional TTL / Hop Limit 64)

This skill replaces GL.iNet's blanket "set TTL 64" modem rules with the conditional method from the GL.iNet forum post [Updating TTL in a better way](https://forum.gl-inet.com/t/updating-ttl-in-a-better-way/48437): the TTL (IPv4) or hop limit (IPv6) is set to 64 **only** when the packet's value is 62, 63, 126 or 127. Those are normal client packets after one router hop (63 from Linux/macOS/Android, 127 from Windows) or after two hops behind an extra NAT (62 / 126). Packets with any other value, such as traceroute probes with low TTLs, pass through unchanged.

## Prerequisites & Safety
- SSH into the GL.iNet Mudi 7 (`root@192.168.8.1`) from a LAN-connected computer using key auth:
  `ssh -o PreferredAuthentications=publickey -o PasswordAuthentication=no -o ConnectTimeout=10 root@192.168.8.1 "<command>"`
- **Never switch SIM slots** or change cellular/network settings on the Mudi 7 while working — switching SIMs drops the router's internet connection.
- **Never run `opkg upgrade`** on the Mudi 7. It can break GL.iNet's admin backend. `opkg update` plus installing specific packages is fine. This skill needs no extra packages (`nft` and `fw4` are already present).
- Back up before changing anything (step 1), and keep the backup until the reboot test in step 5 passes.
- Do not flash firmware or factory-reset the router to "fix" TTL.
- GL firmware can regenerate its blanket modem TTL rules on reboot or when the modem reconnects, so editing the `.nft` files once is not enough — the persistence hook in step 4 is required.

## Background: the files involved
GL writes one blanket rule per modem interface into `/usr/share/nftables.d/chain-pre/mangle_postrouting/`, which `fw4` includes at the top of the `inet fw4 mangle_postrouting` chain:

| File | GL original (blanket) |
| --- | --- |
| `01-modem-ttl-rmnet_data0.nft` | `oifname "rmnet_data0" ip ttl set 64` |
| `01-modem-ttl-rmnet_data1.nft` | `oifname "rmnet_data1" ip ttl set 64` |
| `01-modem-hoplimit-rmnet_data0.nft` | `oifname "rmnet_data0" ip6 nexthdr != ipv6-icmp ip6 hoplimit != 255 ip6 hoplimit set 64` |
| `01-modem-hoplimit-rmnet_data1.nft` | `oifname "rmnet_data1" ip6 nexthdr != ipv6-icmp ip6 hoplimit != 255 ip6 hoplimit set 64` |

Check what is there first:
```sh
ls -l /usr/share/nftables.d/chain-pre/mangle_postrouting/
cat /usr/share/nftables.d/chain-pre/mangle_postrouting/01-modem-*.nft
nft list chain inet fw4 mangle_postrouting
```

## 1. Back up the originals
```sh
mkdir -p /root/ttl-backup
cp -p /usr/share/nftables.d/chain-pre/mangle_postrouting/01-modem-*.nft /root/ttl-backup/
[ -e /root/ttl-backup/rc.local.orig ] || cp -p /etc/rc.local /root/ttl-backup/rc.local.orig
ls -l /root/ttl-backup/
```
(`/etc/ttl-fix.sh` from step 3 also keeps GL's originals in `/root/ttl-backup` the first time it sees them, but take this backup yourself anyway.)

## 2. The conditional nft rules
The rewritten files set 64 only for the four normal values:
```
# 01-modem-ttl-rmnet_data0.nft
oifname "rmnet_data0" ip ttl { 62, 63, 126, 127 } ip ttl set 64
# 01-modem-ttl-rmnet_data1.nft
oifname "rmnet_data1" ip ttl { 62, 63, 126, 127 } ip ttl set 64
# 01-modem-hoplimit-rmnet_data0.nft
oifname "rmnet_data0" ip6 nexthdr != ipv6-icmp ip6 hoplimit != 255 ip6 hoplimit { 62, 63, 126, 127 } ip6 hoplimit set 64
# 01-modem-hoplimit-rmnet_data1.nft
oifname "rmnet_data1" ip6 nexthdr != ipv6-icmp ip6 hoplimit != 255 ip6 hoplimit { 62, 63, 126, 127 } ip6 hoplimit set 64
```
The persistence script in step 3 writes these (and creates them for `rmnet_data0`/`rmnet_data1` if missing), so you normally do not edit them by hand. If the modem interface names on the router differ, adjust the script's `rmnet_data0 rmnet_data1` list.

## 3. Persistence script: `/etc/ttl-fix.sh`
Create `/etc/ttl-fix.sh` with this content and make it executable (`chmod +x /etc/ttl-fix.sh`):
```sh
#!/bin/sh
# Conditional cellular TTL / IPv6 hop limit 64 (only when value is 62, 63, 126 or 127,
# so traceroute keeps working). Rewrites GL's blanket 01-modem-*.nft rules.
DIR=/usr/share/nftables.d/chain-pre/mangle_postrouting
BK=/root/ttl-backup
VALS="{ 62, 63, 126, 127 }"
changed=0

mkdir -p "$BK" "$DIR"

# Interfaces: those GL already wrote rules for, plus rmnet_data0/1 if present
ifaces=""
for f in "$DIR"/01-modem-ttl-*.nft "$DIR"/01-modem-hoplimit-*.nft; do
	[ -e "$f" ] || continue
	n=$(basename "$f" .nft); n=${n#01-modem-ttl-}; n=${n#01-modem-hoplimit-}
	case " $ifaces " in *" $n "*) ;; *) ifaces="$ifaces $n" ;; esac
done
for n in rmnet_data0 rmnet_data1; do
	[ -d "/sys/class/net/$n" ] || continue
	case " $ifaces " in *" $n "*) ;; *) ifaces="$ifaces $n" ;; esac
done

for n in $ifaces; do
	t="$DIR/01-modem-ttl-$n.nft"
	h="$DIR/01-modem-hoplimit-$n.nft"
	# keep GL's originals once
	[ -f "$t" ] && [ ! -e "$BK/$(basename "$t")" ] && cp -p "$t" "$BK/"
	[ -f "$h" ] && [ ! -e "$BK/$(basename "$h")" ] && cp -p "$h" "$BK/"
	want_t="oifname \"$n\" ip ttl $VALS ip ttl set 64"
	want_h="oifname \"$n\" ip6 nexthdr != ipv6-icmp ip6 hoplimit != 255 ip6 hoplimit $VALS ip6 hoplimit set 64"
	if [ "$(cat "$t" 2>/dev/null)" != "$want_t" ]; then echo "$want_t" > "$t"; changed=1; fi
	if [ "$(cat "$h" 2>/dev/null)" != "$want_h" ]; then echo "$want_h" > "$h"; changed=1; fi
done

# reload if files changed or live chain lacks the conditional match
if ! nft list chain inet fw4 mangle_postrouting 2>/dev/null | grep -qF "ip ttl $VALS"; then changed=1; fi
if [ "$changed" = 1 ]; then
	fw4 check && fw4 reload
fi
exit 0
```
It only rewrites a file when it differs from the wanted conditional rule, and only reloads the firewall when something changed, so running it often is harmless.

## 4. Hooks: run it at boot and on every interface up
**Boot** — add `/etc/ttl-fix.sh` to `/etc/rc.local` on its own line **before** the final `exit 0`:
```
/etc/ttl-fix.sh
exit 0
```

**Interface up** — create `/etc/hotplug.d/iface/99-ttl-fix` and make it executable (`chmod +x /etc/hotplug.d/iface/99-ttl-fix`):
```sh
#!/bin/sh
# Re-apply conditional TTL 64 rules after an interface comes up (GL may regenerate blanket rules)
[ "$ACTION" = "ifup" ] || exit 0
( sleep 3; /etc/ttl-fix.sh ) >/dev/null 2>&1 &
exit 0
```
The 3-second delay lets GL finish writing its own rules after the interface comes up, so the fix runs after them.

Apply it now:
```sh
/etc/ttl-fix.sh
```

## 5. Verify
1. Check the rule files and the live chain:
```sh
cat /usr/share/nftables.d/chain-pre/mangle_postrouting/01-modem-*.nft
nft list ruleset | grep -iE 'ttl|hoplimit'
```
   Every modem TTL/hop-limit rule must contain `{ 62, 63, 126, 127 }`. A bare `ip ttl set 64` or `ip6 hoplimit set 64` without that set means a blanket rule is still active.
2. **Reboot test:** reboot the Mudi 7, wait for it to come back and the modem to reconnect, then repeat check 1. Also confirm the hooks are still in place: `grep ttl-fix /etc/rc.local` and `ls -l /etc/hotplug.d/iface/99-ttl-fix`.
3. **Modem reconnect test (optional):** after the modem interface comes back up, wait a few seconds and repeat check 1 to confirm the hotplug hook re-applied the rules.
4. **Traceroute still works:** from a client connected to the Mudi 7, run `traceroute 1.1.1.1` (Linux/macOS) or `tracert 1.1.1.1` (Windows). It should show the Mudi 7 as the first hop and then the carrier hops. If the destination appears as the first or only hop, a blanket rule is still forcing TTL 64.
5. Only report the setup as done once checks 1, 2 and 4 pass.

## 6. Roll back
Restore GL's originals and remove the persistence hooks:
```sh
rm -f /etc/hotplug.d/iface/99-ttl-fix
cp -p /root/ttl-backup/rc.local.orig /etc/rc.local
cp -p /root/ttl-backup/01-modem-*.nft /usr/share/nftables.d/chain-pre/mangle_postrouting/
rm -f /etc/ttl-fix.sh
fw4 check && fw4 reload
nft list ruleset | grep -iE 'ttl|hoplimit'
```
Remove the hotplug hook first so it cannot re-apply the fix while you restore. If `/etc/rc.local` has other custom lines added since the backup, do not overwrite it with `rc.local.orig`; just delete the `/etc/ttl-fix.sh` line instead. If `/root/ttl-backup` is missing, write GL's original blanket rules from the Background table back into the four files by hand. Keep or delete `/root/ttl-backup` afterwards as the owner prefers.
