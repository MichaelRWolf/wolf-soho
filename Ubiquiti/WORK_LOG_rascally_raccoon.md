# Work Log: Rascally Raccoon PtP Bench Rebuild

Bench rebuild of the Moe's PtP link (loco-ap at Moe's, loco-station at the RV). Summer Trails End hardware and the campground repeater are out of scope here.

Reference: [HOWTO_rascally_raccoon_PtP_config.md](HOWTO_rascally_raccoon_PtP_config.md), [ubiquiti_loco_ptp_settings.md](ubiquiti_loco_ptp_settings.md), [CONTEXT.md](../CONTEXT.md).

## 2026-12-28 11:55 EST

### Setup state

- 1Password (vault Shared-Wolf Den) has three entries. Titles differ from the docs: "AP PtP", "Station PtP", and "Running Wolf PtP - WPA2 Link Key". The Station entry's own "PtP WPA2 Key" field is empty and links to the Link Key entry.
- Each radio entry stores a device admin login with username `admin`. The password is in the password field. Passwords are not recorded here.
- michael-air runs macOS 26.7.3. The `Ubiquiti Setup` network location already exists and is active. It has Belkin USB-C LAN (en12) on manual 192.168.1.100 / 255.255.255.0 with no router.
- Wi-Fi stays on for internet (option 1). It's on the iPhone hotspot (`en0`, 172.20.10.x). Default route is `en0`. Radio routes (192.168.1.20 and .21) go out `en12`.
- The Belkin adapter appears as en12 only when plugged in.

### Wiring and reachability

- First wire test: the radio on the Mac's injector was the station (192.168.1.21, MAC 1c:6a:1b:c6:e5:a3).
- After a cable swap, the AP answers at link-local 169.254.239.155 (MAC 1c:6a:1b:ca:ef:9b). It does not answer at 192.168.1.20.
- The station's MAC matches `loco-station` in the config doc. The AP's MAC matches `loco-ap`.

### Login attempts (AP at 169.254.239.155)

- Web UI at <https://169.254.239.155> redirects from HTTP. Logins failed for `admin`/`ubnt`, `ubnt`/`ubnt`, `admin`/`ubiquiti`.
- SSH is Dropbear. It needs `-o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa -o Ciphers=+aes128-cbc`.
- SSH offers `publickey,password`. Logins failed for `admin`/`ubiquiti`, `ubnt`/`ubnt`, `root`/`ubnt`.
- The AP's password from 1Password was tried once in the web UI and failed.

### Observations

- Wi-Fi scan shows an open network `Loco5AC:1C6A1BCAEF9B`, which is the AP's MAC in the factory SSID format. An open network means the radio is in a default or unconfigured state, not running the `Running Wolf PtP` settings.
- Joining that network would take the Mac off the iPhone hotspot. Only one Wi-Fi network can be active at a time, so Claude's internet access would drop until the Mac rejoins the hotspot.

### Doc issues found

- `HOWTO_ubiquiti_loco_ptp_operations.md` points to `ubiquiti_loco_ptp_checklist.md`. The real file is `ubiquiti_loco_ptp_settings.md`.
- The config doc and campground doc both say to turn Wi-Fi off. That conflicts with the option 1 routing used here.
- No doc records the operating frequency (MHz). Capture it from the live radio before configuring the pair.

### Later checks (same day)

- Station PtP password tried once over SSH as `admin` at 169.254.239.155. Denied.
- Label photo of the house AP converted to `Ubiquiti/loco_ap_label.jpg` (1280 px JPEG) and referenced in the config doc. The label has no default password. It confirms model Loco5AC and MAC 1C6A1BCAEF9B.
- 25-second reset worked: AP came back at 192.168.1.20 (factory default). Ports 22, 80, and 443 stayed closed for several minutes afterward.
- Safari hung on <https://192.168.1.20> and never showed a Local Network prompt. Safari isn't in the Local Network list.
- Chrome opened <https://192.168.1.20> after the Local Network check. Chrome is the working browser for the AP's web UI.
- After the reset, Chrome showed a setup wizard at <https://192.168.1.20>. We chose US and English and created the admin login. The AP's admin password matches the 1Password AP PtP entry.
- The wizard shows a warning that the management radio stays enabled for about 8 hours after reset. Leave it on during setup, then disable it per the config doc.
- Station setup network appeared as `Loco5AC:1C6A1BC6E5A3` after a 30+ second reset and a short wait. The station and AP both use the same config flow, reached at `setup.ui.com` in Safari after joining the radio's own Wi-Fi.
- Static IP settings in the wizard are not the setup path. Use the radio's Wi-Fi network and `setup.ui.com`.
- House AP configured: SSID `Running Wolf PtP`, WPA2 Personal, 40 MHz. Center frequency still needs to match the station, and the frequency value is not yet recorded.
- Station configured per the user, after a 30+ second reset. Verify the link and frequency match before field deployment.
- Web login page is a newer airOS-style UI (title "Ubiquiti", React bundle). It shows no default-credential hint.

### Open (before reset)

- Remaining paths before a factory reset: read the radio's physical label, and join the open `Loco5AC:` network (drops the iPhone hotspot while joined).
- Factory reset stays the fallback. It erases any settings on the AP.

## 2026-12-28 18:45 EST status

### Task status

- [x] 1. 1Password passwords read and copied
- [x] 2. macOS location for bench (Ubiquiti Setup exists; Automatic is daily)
- [x] 3. House AP configured (Running Wolf PtP, 40 MHz, PtP on, AP on)
- [x] 4. RV station configured (SSID typo fixed; 40 MHz; AP off, PtP on)
- [ ] 5. Center frequency match (deferred; Auto used so far)
- [ ] 6. Station status page: link connected, peer 1C:6A:1B:CA:EF:9B (not yet checked)
- [x] 7. RF path: ping 192.168.1.21 and 192.168.1.20 over Belkin (passed)
- [ ] 8. Config backup of each radio into repo (not done)
- [ ] 9. Disable management radio on each unit (not done)
- [ ] 10. Restore Mac location, power down, label House / RV (pending)
- [x] 11. Beryl connected to iPhone hotspot
- [x] 12. AP injector LAN to Beryl LAN (white port, not WAN)
- [x] 13. Station injector LAN to Mac Belkin
- [x] 14. Wi-Fi off; Belkin got 192.168.8.218 via DHCP over the link
- [x] 15. 1.1.1.1 reachable with Wi-Fi off
- [x] 16. traceroute: Beryl (192.168.8.1), then iPhone (172.20.10.1), then internet
- [ ] 17. Worklog entry (this entry)
- [ ] 18. Belkin in Ubiquiti Setup: DHCP with manual address 192.168.1.100 (GUI only; pending)
- [ ] 19. Use Automatic for daily work; delete Ubiquiti Setup after 18 works (pending)
- [ ] 20. NAS on Beryl LAN: 192.168.8.129 answers over cable and Wi-Fi (NAS not on bench)

### Findings

- Two locations only: Automatic (DHCP everywhere) and Ubiquiti Setup (Belkin manual 192.168.1.100, no router). The duplicate Beryl location was deleted.
- Ubiquiti Setup gives radio access but no internet over Belkin. Automatic gives internet over the cable through PtP to Beryl to iPhone.
- The radios' Wi-Fi management window (about 8 hours) was only for first setup. After it closes, radio pages are reachable only over wired paths.
- Field plan: Beryl WAN faces the station, LAN devices reach 192.168.1.20 and .21 through Beryl's NAT. No Belkin setup needed in the field.
- At the time of this check, Wi-Fi was on 192.168.1.29, not the iPhone hotspot. Confirm which network it is before relying on it.

### Open

- Belkin change (task 18) needs System Settings clicks.
- Station link status (task 6) and frequency decision (task 5).
- Config backups (task 8) and management radio shutdown (task 9) before field install.

## 2026-12-28 19:05 EST config backups and alias

- Task 6 confirmed: station link up with peer 1C:6A:1B:CA:EF:9B.
- Task 18 failed: "Using DHCP with Manual Address" won't save with the IP field at 0.0.0.0. Replaced by the alias command, which is documented in the config doc.
- Task 8 done: AP and station configs exported from airOS 8 System page and saved to `Ubiquiti/backups/`. The folder is gitignored because the files contain keys and credentials. Do not commit them.
- Doc links added in the config doc.
- Task 9 open: management radio lives on the Management tab in each radio's web UI. Turn it off before install. Re-enable it from the Management tab over the alias if the window times out.
- Task 10 open: restore location, power down, label.

- 2026-12-28 19:07 EST: config backups stored as 1Password Document items in Shared-Wolf Den: "Wolfden - Ubiquiti Loco5AC - AP PtP - Config 2026-12-28" (pv4vbrdyfmq4whwmjmiomhxemy) and "Wolfden - Ubiquiti Loco5AC - Station PtP - Config 2026-12-28" (g7g7po5wow5ljf3sgrmp3gdsjy). Still to do: link each to its base entry with Add related document. Local copies in Ubiquiti/backups/ remain.

- 2026-12-28 19:17 EST: config files attached to the base 1Password entries (AP and station). Sizes match the exported files (7205 and 7080 bytes). Local copies moved to Trash. Ubiquiti/backups/ removed. Config doc now points to 1Password. Standalone Document items from earlier are not found; the attachments are the source of truth.
