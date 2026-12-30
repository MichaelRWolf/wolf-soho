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

### Network comparison, same location

Measured from the same spot, within about 20 feet of the PtP link distance. Pings were 20 per
target, except where noted.

| Rank | Level | Path                                | Local hop avg | `1.1.1.1` avg | `1.1.1.1` loss | `google.com` avg | Responsiveness | vs. cable                                  |
|------|-------|-------------------------------------|---------------|---------------|----------------|------------------|----------------|--------------------------------------------|
| 1    | 1     | Cable (Belkin, via beryl and PtP)   | 1 ms          | 35 ms         | 0%             | 32 ms            | 121            | baseline                                   |
| 2    | 2     | Running Wolf 2.4 GHz (via beryl)    | 9 ms          | 48 ms         | 10%            | 58 ms            | not measured   | 1.4x slower                                |
| 3    | 2     | TMOBILE-CC6F (Moe's router, direct) | 13 ms         | 57 ms         | 0%             | 49 ms (5% loss)  | 62             | 1.6x slower, about half the responsiveness |
| 4    | 3     | Running Wolf 5G (via beryl)         | 18 ms         | 111 ms        | 15%            | 59 ms            | not measured   | 3.2x slower                                |
| 5    | 3     | Phone hotspot                       | about 20 ms   | about 108 ms  | not measured   | about 124 ms     | not measured   | about 3x slower                            |

Notes on the table:

- Throughput was about 85 Mbps download on the two paths measured with `networkQuality`
  (cable and TMOBILE-CC6F). Upload was 22 Mbps on cable and 17 Mbps on TMOBILE-CC6F.
- The cable run used 20 pings. The first 5-ping run was superseded.
- The 5G run used the second run. The first was discarded after `airportd` hit about 220%
  CPU. It was restarted by hand.
- The phone hotspot row is from two runs of 5 pings each, so it is the least certain.
- Significance (Welch t-test on summary stats, approximate): cable vs. each Wi-Fi path on
  local-hop and `1.1.1.1` latency is significant at p < 0.05 for TMOBILE-CC6F and 5G. The
  2.4 GHz `1.1.1.1` difference is not (p = 0.12). Loss differences are not significant at
  20 pings.

### Open

- A broader test is not yet run. It needs repeated runs in alternating order, a jitter
  measure from raw pings, and `networkQuality` on every path.
- Wi-Fi joins from the command line fail with error `-3900` for saved networks. Joins have
  been done from the Wi-Fi menu, so that test cannot run unattended yet.
- Real-application feel (Zoom, Claude, Chrome) has not been measured. The ranking above is
  from pings and throughput only.
