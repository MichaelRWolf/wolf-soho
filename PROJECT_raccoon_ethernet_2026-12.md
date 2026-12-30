# Project: Rascally Raccoon Moe's Router Swap -- 2026-12

## Context

Moe replaced the Spectrum gateway with a T-Mobile modem on 2026-12-29. The Spectrum equipment
(`spectrum-router`, SAC2V1A) is decommissioned as of that date. The T-Mobile gateway is now
`moe-router`.

The earlier setup and the May outage are in
[PROJECT_raccoon_ethernet_2026-05.md](PROJECT_raccoon_ethernet_2026-05.md). That file is the
history; this file is the current state.

Device names and IPs: [CONTEXT.md](CONTEXT.md)
Physical topology: [Ubiquiti/HOWTO_rascally_raccoon_PtP_install.md](Ubiquiti/HOWTO_rascally_raccoon_PtP_install.md)

## Current status (2026-12-30)

- Manual proof of the WAN alias: tasks 1-6 passed. Task 7 (undo) is not needed, because a
  beryl reboot clears the RAM-only test address.
- **Active path: LuCI only (Path B).** Make the alias persistent through the web UI.
- **Reference only, not run: Path A (CLI).** Kept below for a later automation attempt. Do not
  run the CLI blocks marked NOT RUN.
- Open: the T-Mobile gateway model and serial are not yet recorded. Round-trip latency to
  `1.1.1.1` was 189-317 ms during the proof, against about 27 ms in May. Cause not known.

## Current topology

```text
michael-air (wifi or cable)
  -> beryl LAN (192.168.8.1)            # ours
  -> beryl WAN eth0.2 (DHCP 192.168.12.227, gw 192.168.12.1)
  -> poe-rv -> loco-station (192.168.1.21)
  -> RF -> loco-ap (192.168.1.20)
  -> cable -> moe-router (192.168.12.1 LAN)   # Moe's
  -> internet
```

The NAS (`wolfden-nas`, 192.168.8.129) sits on the beryl LAN. Any Mac on beryl wifi or cable
already reaches it. Nothing on this project changes the NAS.

## Problem

Beryl's WAN is on `192.168.12.0/24` (Moe's LAN). The radios are static on `192.168.1.0/24`
with no gateway. Beryl has no interface on `192.168.1.0/24`, so a ping to `192.168.1.20` goes
out the default route to `192.168.12.1`, which doesn't know that subnet.

Bench testing (2026-12-28) did not cover this. The bench had beryl on the iPhone hotspot and
reached the radios through the Belkin adapter at `192.168.1.100`. The field has beryl on
`moe-router`, so the bench result doesn't apply.

### Baseline probe, 2026-12-30 (read-only, before any change)

```text
route to radios:  192.168.1.20 via 192.168.12.1 dev eth0.2 src 192.168.12.227
route to internet: 1.1.1.1 via 192.168.12.1 dev eth0.2 src 192.168.12.227
loco_mgmt:        none
```

This confirms the failure.

## Decision: keep 192.168.1.* (add a WAN alias on beryl)

Reasons:

- No change to `moe-router`, Moe's LAN, or Moe's DHCP. Moe's side stays his.
- No change to the radios. Their IPs stay as they are in `CONTEXT.md`, the config doc,
  `~/.ssh/config`, and 1Password.
- `192.168.1.0/24` is free on Moe's LAN, which runs `192.168.12.0/24`. No collision.
- The fix lives entirely in beryl, which is ours. Undoing it is one command.

The alternative, moving the radios to `192.168.12.*`, would need a radio change through the
bench procedure and edits to about eight docs, three ssh host blocks, and the 1Password
entries. It would also put our addresses on Moe's DHCP range. Revisit only if Moe's router
ever needs to reach the radios directly.

The alias adds `192.168.1.2/24` to `eth0.2`. Beryl's default route stays on `192.168.12.1`,
so internet traffic is unchanged.

## Naming

- `moe-router` is the new canonical name for the T-Mobile gateway (replaces `spectrum-router`).
- `spectrum-router` is retired. It stays only in dated logs.
- Historical logs (`PROJECT_raccoon_ethernet_2026-05.md`, the bench worklog, the uplink
  ledger) keep the old names.

## Manual proof, 2026-12-30

Each task was run by hand, one at a time, with the output checked before the next.

| Task | Check                                                   | Result                                                   |
|------|---------------------------------------------------------|----------------------------------------------------------|
| 1    | Baseline `ip route get 192.168.1.20`                    | `via 192.168.12.1 dev eth0.2`. Failure confirmed.        |
| 2    | Add `192.168.1.2/24` to `eth0.2` (RAM only)             | Both addresses on `eth0.2`. Default route unchanged.     |
| 3    | Beryl pings `.20` and `.21`                             | Both 0% loss. Route `dev eth0.2 src 192.168.1.2`.        |
| 4    | Mac pings `.20` and `.21` through beryl NAT; traceroute | Both 0% loss. Traceroute: `192.168.8.1`, then radio.     |
| 5    | Internet route and Mac ping to `1.1.1.1`                | Route unchanged. 0% loss. Latency 189-317 ms (see Open). |
| 6    | Safari to `http://192.168.1.20`                         | airOS login page loads.                                  |

LuCI confirmed the same state from the web side. Routes showed `192.168.1.0/24` on `wan`,
metric 0, and ARP showed both radios' MAC addresses on `wan`.

## Path B: LuCI only (active)

Do these in order. Each step ends with a check.

1. [ ] **Reboot beryl to clear the RAM test address.** LuCI → Status → System → Reboot, or
   `ssh beryl reboot`. The Mac loses internet for about 2 minutes. Reconnect after that.
   - Check: LuCI → Status → Routes. `192.168.1.0/24` on `wan` should be gone. Only the WAN
     default route and the `192.168.12.0/24` route should remain.
2. [ ] **Add the interface.** Network → Interfaces → Add new interface.
   - Name: `loco_mgmt`
   - Protocol: Static address
   - Device: `eth0.2`. If it isn't in the cover list, use the custom interface option and type
     `eth0.2`.
   - Gateway: **leave blank**
   - Netmask: `255.255.255.0`
   - IPv4 address: `192.168.1.2`
   - Click Save. Don't click Save & Apply yet.
3. [ ] **Add it to the firewall zone.** Network → Firewall → Zones → `wan` → Edit. Under
   covered networks, tick `loco_mgmt` next to `wan`, `wan6`, `wwan`. Save.
4. [ ] **Review before applying.** Click Unsaved Changes. Expect the interface name, protocol,
   device, IPv4 address, netmask, and the zone line. **No gateway line.** If anything else
   appears, stop and revert.
5. [ ] **Apply.** Save & Apply. If LuCI asks you to confirm connectivity within a time limit,
   confirm only if the Mac still reaches beryl. If it rolls back, record that here and stop.
6. [ ] **Verify in LuCI.**
   - Status → Overview: `loco_mgmt` up at `192.168.1.2`.
   - Status → Routes: `192.168.1.0/24` on `wan`. ARP shows `192.168.1.20` and `192.168.1.21`.
   - Network → Diagnostics: ping `192.168.1.20` and `192.168.1.21`. Both should answer.
   - Confirm the default route is still `192.168.12.1` (Status → Routes, `0.0.0.0/0`).
7. [ ] **Verify from the Mac.** `ping -c 3 192.168.1.20`, `ping -c 3 192.168.1.21`,
   `traceroute 192.168.1.21` (hop 1 should be `192.168.8.1`), `ping -c 3 1.1.1.1`. Safari to
   `http://192.168.1.20`.
8. [ ] **Reboot test (persistence).** Status → System → Reboot. Wait about 2 minutes, then
   repeat steps 6 and 7. This is the proof the alias survives a reboot.
9. [ ] **Record results** in the table below.

**Undo (if needed):** Network → Interfaces → `loco_mgmt` → Delete. Then Network → Firewall →
Zones → `wan` → remove `loco_mgmt`. Save & Apply.

### Path B results

| Step                       | Result | Notes |
|----------------------------|--------|-------|
| 1 Reboot (clear RAM)       |        |       |
| 2 Add interface            |        |       |
| 3 Zone entry               |        |       |
| 4 Review (no gateway line) |        |       |
| 5 Apply                    |        |       |
| 6 LuCI verify              |        |       |
| 7 Mac verify               |        |       |
| 8 Reboot test              |        |       |

## Path A: CLI (reference only, NOT RUN)

Kept for a later automation attempt. This path is not in use. Its scripts and assumptions are
untested, including the empty-gateway assumption, and must not be run as written.

Steps in order (for a later attempt):

1. Define the interface with `uci set` commands for `network.loco_mgmt` (proto static,
   ifname `eth0.2`, ipaddr `192.168.1.2`, netmask `255.255.255.0`). Check `uci changes`
   before committing: expect five lines and **no gateway line**.
2. Add `loco_mgmt` to `firewall.@zone[1].network` with `uci add_list`.
3. Commit network and firewall. Apply the interface with `ifup loco_mgmt`, not a full network
   reload. Check that `192.168.12.227` survives.
4. Reload the firewall.
5. Reboot and repeat the checks.

Undo: `ifdown loco_mgmt`, delete the UCI section, remove the zone entry, commit, reload.

### Probe (read-only, safe to run)

```bash
ssh beryl '
echo "== WAN UCI"; uci show network.wan
echo "== zones"; uci show firewall | grep -E "zone\[[0-9]+\]\.(name|network)="
echo "== addresses"; ip -4 addr show | grep inet
echo "== default route"; ip route show default
echo "== route to radios"; ip route get 192.168.1.20 2>&1
echo "== route to internet"; ip route get 1.1.1.1 2>&1
echo "== neighbors on WAN"; ip neigh show dev eth0.2
echo "== loco_mgmt present?"; uci -q get network.loco_mgmt.ipaddr || echo none
'
```

### Config, rollback, validate scripts (NOT RUN)

These scripts were drafted before the manual proof and make assumptions that were never
tested. They stay here as reference. Do not run them.

```bash
# NOT RUN -- reference only
ssh beryl 'sh -s' <<'EOF'
set -e
[ "$(uci -q get firewall.@zone[1].name)" = "wan" ] || { echo "zone[1] is not wan; stop"; exit 1; }
[ "$(uci -q get network.wan.ifname)" = "eth0.2" ] || { echo "wan ifname is not eth0.2; stop"; exit 1; }
if uci -q get network.loco_mgmt >/dev/null; then
  echo "loco_mgmt exists; skipping create"
else
  uci set network.loco_mgmt=interface
  uci set network.loco_mgmt.proto='static'
  uci set network.loco_mgmt.ifname='eth0.2'
  uci set network.loco_mgmt.ipaddr='192.168.1.2'
  uci set network.loco_mgmt.netmask='255.255.255.0'
fi
case " $(uci -q get firewall.@zone[1].network) " in
  *" loco_mgmt "*) echo "loco_mgmt already in wan zone" ;;
  *) uci add_list firewall.@zone[1].network='loco_mgmt' ;;
esac
uci commit network
uci commit firewall
/etc/init.d/network reload
/etc/init.d/firewall reload
echo "config applied"
EOF
```

```bash
# NOT RUN -- reference only
ssh beryl 'sh -s' <<'EOF'
uci -q delete network.loco_mgmt
uci -q del_list firewall.@zone[1].network='loco_mgmt'
uci commit network
uci commit firewall
/etc/init.d/network reload
/etc/init.d/firewall reload
echo "rolled back"
EOF
```

The validate block from the earlier draft is also reference only. Path B's LuCI checks and
the Mac-side pings above replace it.

## Incident: Path B apply, 2026-12-30

What happened, in order:

1. Path B steps 1-3 ran. `loco_mgmt` was defined and added to the `wan` zone, with no gateway
   line in the review.
2. Save & Apply was clicked. Afterward the LuCI Routes page showed `loco_mgmt` routes and the
   radios in ARP, but **no `0.0.0.0/0` row**. Beryl's default route was gone.
3. Beryl became unreachable over ssh from the Mac, which was then on Moe's wifi. Mac pings to
   `1.1.1.1` worked. `google.com` lookups failed.
4. Later, `loco_mgmt` was absent from UCI and the running system, and the default route had
   returned. This is consistent with a LuCI apply rollback, but no rollback message was seen,
   so that is inference.
5. The user reverted the LuCI form. Beryl's default route came back. The Mac resolved
   `google.com` and pinged it.

Observed states:

| State                          | Radios (`192.168.1.20/21`) | `1.1.1.1` ping | `google.com` lookup |
|--------------------------------|----------------------------|----------------|---------------------|
| Original config                | Unreachable (the problem)  | OK             | OK                  |
| `loco_mgmt` applied (per user) | Reachable                  | OK             | Failed              |
| After revert (2026-12-30)      | Unreachable                | OK             | OK                  |

The "applied" row is from the user's report. No route dump was taken at the moment the lookup
failed, so the cause is not established. Possible cause: beryl's DNS goes through `192.168.12.1`
(the WAN DHCP DNS server), and the missing default route would break that path.

Current verified state (read-only checks, 2026-12-30):

- `uci show network.loco_mgmt`: none. `loco_mgmt` is not in config.
- `wan` zone: `wan wan6 wwan`.
- Beryl default route: `via 192.168.12.1 dev eth0.2 metric 10`.
- Beryl resolves `google.com`. The Mac resolves it through beryl too.

Note: the LuCI zone form may still list `loco_mgmt` as "(no interfaces attached)". That is the
browser's cached view. Do not save that form. Reload the page first.

## Open

- Gateway: Path B leaves the gateway blank. Step 4 and step 6 check the default route. That
  is the test, not an assumption.
- Persistence: step 8 is the test. If the alias does not survive the reboot, record it here.
- Latency: `1.1.1.1` ran 189-317 ms during the proof, against about 27 ms in May. Not yet
  measured without the alias. Optional: run `ping -c 20 1.1.1.1` from the Mac after step 8,
  and compare with the May baseline.
- The T-Mobile gateway model and serial are not recorded. Add them to
  `equipment_networking.md` once read from the label.
- `Ubiquiti/ubiquiti_loco_ptp_settings.md` still lists a default Wi-Fi password for the
  decommissioned Spectrum router. Remove it once Moe confirms the Spectrum box is off.
- The uplink ledger is append-only. Its Spectrum references stay as recorded history.
