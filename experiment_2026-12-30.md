# Experiment: 2026-12-30

## Notes

### Setup outcome

- Moe's router replaced Spectrum with T-Mobile on 2026-12-29. Details in
  [PROJECT_raccoon_ethernet_2026-12.md](PROJECT_raccoon_ethernet_2026-12.md).
- The WAN alias (`loco_mgmt`, `192.168.1.2` on `eth0.2`) was applied in LuCI. Save & Apply
  removed beryl's default route, then the change was reverted. Beryl's default route and DNS
  came back. Radios were not reachable from the LAN after the revert.
- Radios were then reached over a direct cable (Mac on the segment, temporary address
  `192.168.1.100`). This is the working method for now. No beryl changes.

### Ranking, all paths

Built from the raw results in the "Full run" section below. Three passes per path, averaged.
Measured from the same spot, within about 20 feet of the PtP link distance.

Method:

- For each metric, the best path is 100.
- Every other path is its value as a percent of the best. For lower-is-better metrics
  (latency), the percent is best divided by value.
- Score is the average of the five percentages.
- "vs. cable" rescales the score so the cable is 100.
- Packet loss is not in the score. It has its own column, because it matters for calls.

Best values: gateway latency 1.3 ms (cable), `1.1.1.1` latency 40.1 ms (2.4 GHz), download
91.5 Mbps (cable), upload 22.5 Mbps (TMOBILE-CC6F), responsiveness 74 (5 GHz).

| Rank | Path                                  | Gateway latency | `1.1.1.1` latency | Download | Upload | Responsiveness | Score | vs. cable | Loss to `google.com` |
|------|---------------------------------------|-----------------|-------------------|----------|--------|----------------|-------|-----------|----------------------|
| 1    | Cable (Belkin, via beryl and PtP)     | 100             | 80                | 100      | 47     | 83             | 82    | 100       | 0%                   |
| 2    | Wi-Fi 2.4 GHz (via beryl and PtP)     | 6               | 100               | 79       | 52     | 72             | 62    | 75        | 3%                   |
| 3    | Wi-Fi 5 GHz (via beryl and PtP)       | 8               | 69                | 38       | 66     | 100            | 56    | 69        | 22%                  |
| 4    | TMOBILE-CC6F (direct to Moe's router) | 8               | 53                | 11       | 100    | 23             | 39    | 48        | 0%                   |
| 5    | Tigger iPhone (Michael)               | 5               | 44                | 18       | 68     | 33             | 33    | 41        | 0%                   |
| 6    | Smiley iPhone (Wendy), retry          | 23              | 32                | 16       | 67     | 18             | 31    | 38        | 0%                   |

Notes on the ranking:

- The 5 GHz path ranks third on score, but it lost 22% of `google.com` pings. For calls, that loss
  matters more than the score shows. The 2.4 GHz path is the better Wi-Fi choice on that basis.
- Smiley's score uses the retry. The first Smiley run (`wendy_run1`) had 10% loss to both
  `1.1.1.1` and `google.com`, and responsiveness 12. The retry had no loss. Both are in the raw data.
- Three passes per path is a small sample.

### Experimental presentation 3: traffic lights by use

Experimental. The cutoffs are my choices, not standards. Each cell shows the 3-pass average and
its gap to the green line. A positive gap meets green. A negative gap is how far short it falls.

Key:

| Use           | Criterion            | 🟢 Green        | 🟡 Yellow           | 🔴 Red           |
|---------------|----------------------|-----------------|---------------------|------------------|
| Video calls   | Responsiveness (RPM) | 50 or more      | 20 to under 50      | under 20         |
| Video calls   | Loss to `google.com` | under 1%        | 1% to under 5%      | 5% or more       |
| Browsing      | `google.com` latency | under 80 ms     | 80 ms or more       | no red threshold |
| Browsing      | Loss to `google.com` | under 5%        | no yellow threshold | 5% or more       |
| Bulk download | Download             | 50 Mbps or more | 15 to under 50      | under 15         |

Rules:

- Video calls: green needs both green criteria. Red if either is red. Yellow otherwise.
- Browsing: green needs both green criteria. Red if loss is 5% or more. Yellow otherwise.
- Bulk download: one criterion.

| Path                  | Video calls                              | Browsing                                    | Bulk download                |
|-----------------------|------------------------------------------|---------------------------------------------|------------------------------|
| Cable (Belkin)        | 🟢 Green: RPM 61 (+11), loss 0% (+1.0)   | 🟢 Green: 48.5 ms (+31.5), loss 0% (+5.0)   | 🟢 Green: 91.5 Mbps (+41.5)  |
| Wi-Fi 2.4 GHz         | 🟡 Yellow: RPM 54 (+4), loss 3.3% (-2.3) | 🟢 Green: 61.3 ms (+18.7), loss 3.3% (+1.7) | 🟢 Green: 71.9 Mbps (+21.9)  |
| Wi-Fi 5 GHz           | 🔴 Red: RPM 74 (+24), loss 21.7% (-20.7) | 🔴 Red: 66.5 ms (+13.5), loss 21.7% (-16.7) | 🟡 Yellow: 34.9 Mbps (-15.1) |
| TMOBILE-CC6F (direct) | 🔴 Red: RPM 17 (-33), loss 0% (+1.0)     | 🟢 Green: 74.4 ms (+5.6), loss 0% (+5.0)    | 🔴 Red: 9.8 Mbps (-40.2)     |
| Tigger iPhone         | 🟡 Yellow: RPM 24 (-26), loss 0% (+1.0)  | 🟡 Yellow: 132.1 ms (-52.1), loss 0% (+5.0) | 🟡 Yellow: 16.0 Mbps (-34.0) |
| Smiley iPhone (retry) | 🔴 Red: RPM 13 (-37), loss 0% (+1.0)     | 🟡 Yellow: 138.9 ms (-58.9), loss 0% (+5.0) | 🔴 Red: 14.2 Mbps (-35.8)    |

Why each one is what it is:

- Video calls: the cable is the only path that meets both green criteria. 2.4 GHz is short on
  loss by 2.3 points. 5 GHz is 20.7 points over the loss line. TMOBILE and Smiley have no loss
  but are short on responsiveness by 33 and 37 points.
- Browsing: 5 GHz is red only because of its loss. Its latency is 13.5 ms under the green line.
- Bulk download: TMOBILE is 40 Mbps short this evening, against 85 Mbps on the earlier run.

### Open

- Done since the first comparison: the full automated run (6 paths, 3 passes each, plus the
  Smiley retry). The table above replaces the earlier 20-ping table, which had stale "not
  measured" entries.
- Jitter is not measured. The runner saved averages and loss, not raw pings.
- Real-application feel (Zoom, Claude, Chrome) is not measured.
- Wi-Fi joins are still manual. CLI joins fail with error `-3900` for saved networks.
- The significance tests were run on the earlier 20-ping runs. They were not recomputed on the
  full run.

## Full run: all paths, raw results

### How the run worked

Each row is one pass. Each pass ran this sequence:

```text
for each pass:
    wait until the default route matches the path
    ping gateway          x 20
    ping 1.1.1.1          x 20
    ping google.com       x 20
    networkQuality -I <interface> -c
    append one row to the CSV
```

- 21 rows: 6 paths x 3 passes, plus the first Smiley run, kept as `wendy_run1`.
- The Smiley retry is the 3 rows labeled `wendy`.

Column key:

- `ip_` = `1.1.1.1`
- `g_` = `google.com`
- `dl` / `ul` = download / upload, Mbps
- `rpm` = responsiveness, RPM
- `base_rtt` = `networkQuality` base RTT, ms

```csv
timestamp,round,label,iface,gateway,band,gw_avg_ms,ip_avg_ms,ip_loss_pct,g_avg_ms,g_loss_pct,dl_mbps,ul_mbps,rpm,base_rtt_ms
2026-12-30 16:23:05,1,wifi24,en0,192.168.8.1,2GHz,24.264,38.369,0.0,65.873,5.0,63.5,14.1,59,92.7
2026-12-30 16:28:14,2,wifi24,en0,192.168.8.1,2GHz,7.252,42.113,0.0,77.505,5.0,71.7,11.4,59,103.9
2026-12-30 16:30:17,3,wifi24,en0,192.168.8.1,2GHz,32.028,39.772,0.0,40.432,0.0,80.4,9.5,43,139.4
2026-12-30 16:34:53,1,tigger,en0,172.20.10.1,5GHz,37.465,91.020,0.0,134.276,0.0,21.3,17.5,15,312.6
2026-12-30 16:37:11,2,tigger,en0,172.20.10.1,5GHz,23.841,116.241,0.0,112.014,0.0,12.8,16.8,40,97.3
2026-12-30 16:39:25,3,tigger,en0,172.20.10.1,5GHz,17.220,68.042,0.0,149.878,0.0,14.0,11.2,18,142.7
2026-12-30 17:39:10,1,wifi5g,en0,192.168.8.1,5GHz,24.411,56.716,0.0,78.128,20.0,34.2,11.4,66,121.1
2026-12-30 17:41:27,2,wifi5g,en0,192.168.8.1,5GHz,15.491,58.920,0.0,71.730,20.0,35.9,17.3,89,99.6
2026-12-30 17:43:38,3,wifi5g,en0,192.168.8.1,5GHz,10.195,58.374,0.0,49.745,25.0,34.5,16.0,68,129.4
2026-12-30 17:49:04,1,tmobile,en0,192.168.12.1,2GHz,13.494,97.475,0.0,71.880,0.0,8.8,26.6,17,94.6
2026-12-30 17:51:06,2,tmobile,en0,192.168.12.1,2GHz,15.889,60.629,0.0,83.088,0.0,16.0,25.6,22,129.2
2026-12-30 17:53:05,3,tmobile,en0,192.168.12.1,2GHz,15.629,68.661,0.0,68.321,0.0,4.5,15.2,13,86.0
2026-12-30 18:03:18,1,wendy_run1,en0,172.20.10.1,5GHz,39.979,135.207,0.0,138.363,10.0,28.1,14.7,6,158.3
2026-12-30 18:05:33,2,wendy_run1,en0,172.20.10.1,5GHz,6.155,137.448,20.0,71.251,10.0,20.5,12.1,6,62.5
2026-12-30 18:07:51,3,wendy_run1,en0,172.20.10.1,5GHz,68.100,134.381,10.0,160.345,10.0,19.4,12.5,25,229.8
2026-12-30 18:10:39,1,cable,en12,192.168.8.1,none,1.276,50.145,0.0,51.681,0.0,91.4,8.0,48,118.1
2026-12-30 18:12:27,2,cable,en12,192.168.8.1,none,1.316,47.094,0.0,46.189,0.0,87.0,9.2,77,90.8
2026-12-30 18:14:15,3,cable,en12,192.168.8.1,none,1.175,53.135,0.0,47.708,0.0,96.2,14.5,59,96.2
2026-12-30 18:21:01,1,wendy,en0,172.20.10.1,5GHz,4.897,137.286,0.0,134.740,0.0,16.4,16.2,6,451.3
2026-12-30 18:23:11,2,wendy,en0,172.20.10.1,5GHz,5.540,117.902,0.0,159.873,0.0,14.9,16.7,7,375.5
2026-12-30 18:25:22,3,wendy,en0,172.20.10.1,5GHz,5.852,119.626,0.0,122.066,0.0,11.4,12.5,27,140.9
```

## Path guide

How each path reaches the internet, and what it measured across three passes.

| Path                                    | How it connects                                | Goes through Moe's PtP link? | Gateway | `1.1.1.1` | Pings lost to `google.com` | Download / upload (Mbps) | Responsiveness | Plain summary                                                                        |
|-----------------------------------------|------------------------------------------------|------------------------------|---------|-----------|----------------------------|--------------------------|----------------|--------------------------------------------------------------------------------------|
| Cable (Belkin)                          | Mac cable into beryl's LAN                     | Yes                          | 1.3 ms  | 50 ms     | 0%                         | 91.5 / 10.6              | 61             | Best overall. Fastest and steadiest. Upload is the weak spot.                        |
| Wi-Fi `Running Wolf Router` (2.4 GHz)   | Wi-Fi to beryl                                 | Yes                          | 21 ms   | 40 ms     | 3%                         | 71.9 / 11.7              | 54             | Good second choice. Solid download.                                                  |
| Wi-Fi `Running Wolf Router - 5G`        | Wi-Fi to beryl                                 | Yes                          | 17 ms   | 58 ms     | 22%                        | 34.9 / 14.9              | 74             | Fast to the gateway, but drops about a fifth of pings to `google.com`.               |
| `TMOBILE-CC6F` (direct to Moe's router) | Wi-Fi straight to Moe's router, skipping beryl | No                           | 15 ms   | 76 ms     | 0%                         | 9.8 / 22.5               | 17             | Steady, but download was far below the earlier run (85 Mbps). Responsiveness is low. |
| Tigger iPhone (Michael)                 | Wi-Fi to the phone's hotspot                   | No (phone's own data)        | 26 ms   | 92 ms     | 0%                         | 16.0 / 15.2              | 24             | Backup. Slower, with high base RTT (184 ms average).                                 |
| Smiley iPhone (Wendy), retry            | Wi-Fi to the phone's hotspot                   | No (phone's own data)        | 5 ms    | 125 ms    | 0%                         | 14.2 / 15.1              | 13             | Backup. Lowest responsiveness of any path. High base RTT (323 ms average).           |

Notes:

- The first Smiley run (`wendy_run1`) averaged 38 ms to the gateway, 136 ms to `1.1.1.1` with 10%
  loss, 123 ms to `google.com` with 10% loss, 23 / 13 Mbps, and RPM 12. The retry differs on
  loss and gateway latency. Both are kept in the raw data.
- Three passes per path is a small sample. The paths were measured at different times over
  one evening.
- `gping` was running in another Terminal window during the early passes and had stopped by the
  retry.
