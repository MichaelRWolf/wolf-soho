# wolf-air Time Machine Backup: Observations

**Status as of 2026-12-31 11:12 EST:** Time Machine on wolf-air has no completed backup to `Backups-TM-Wolf`. Last complete backup on the NAS is 2026-09-12. Backups do not start from the GUI or `tmutil startbackup`.

## Machine

- Host: `wolf-air`, MacBook Air (MacBookAir7,2), Intel, macOS 12.7.6 Monterey.
- Logged in as `michael`. Wendy's account exists on this Mac (UID 501).

## NAS destination

- Share: `Backups-TM-Wolf` on `wolfden_NAS` (wolfden-nas, 192.168.8.129).
- NAS account: `tm-wolf-air`. Login and System keychain entries for `wolfden_NAS._smb._tcp.local.` / `tm-wolf-air` both exist.
- Destination ID: `FB2CA112-1A66-480F-86C1-51CBDD7A931D`.
- `tmutil destinationinfo` URL: `smb://tm-wolf-air@wolfden_NAS._smb._tcp.local/Backups-TM-Wolf`.
- Finder lists one `Backups-TM-Wolf` on the NAS. The earlier "two disks" in the TM dialog were most likely one share listed twice.
- Other NAS shares seen in Finder: `Backups-TM-Michael`, `Backups-TM-Michael-Air`, `Backups-TM-Michael-Air-FirstBack`, `Backups-TM-OBSOLETE`, `Backups-TM-Wendy`, `Backups-CCC-*`, `Backups-Arq-*`.

## Backup image on the NAS

- `wolf-air.sparsebundle`: 117 GB on disk, 473 bands, 3.7 TB logical size.
- Image has `SnapshotHistory` with 11 snapshots from 2026-03-01 through 2026-09-12/13.
- Snapshot folders seen at the top of the attached volume:
  - `2026-09-12-201514.previous`: last complete backup.
  - `2026-09-14-105309.interrupted`
  - `2026-09-14-133111.interrupted`
- Bands were last written 2026-10-07.
- `Results.plist` holds a stale record from 2026-09-12 of a backup stopped at 93.6%.

## Behavior observed

- The GUI "Latest backup: None" was wrong. The data exists; TM just could not attach to it.
- Earlier, TM stuck in `FindingBackupVol` for 6+ minutes with `Running = 1`. Cause unknown.
- `tmutil stopbackup` then `startbackup` cleared the first session, but a new one also stuck in `FindingBackupVol` at 11:07 EST.
- `hdiutil info` shows the sparsebundle attached at `/Volumes/Backups of wolf-air` (image-path via `/Volumes/.timemachine/...05AF77E5.../Backups-TM-Wolf`).
- Recent `backupd` log (last 15 min): only `cache_delete` noise. No auth or mount errors.
- Spurious network interruption occurred earlier. The user clicked Ignore.
- Shell tool in this session began failing on every command (`source ~/.profile` error visible in terminal). The user's terminal runs commands fine via `!` prefix.

## How TM picks credentials

- `backupd` runs as root, not as the logged-in user. It reads the SMB credential from the System keychain (`/Library/Keychains/System.keychain`), account `tm-wolf-air`.
- One TM destination covers the whole machine. All local users (michael, wendy) go into the same backup. Login user does not change which NAS account is used.
- Which user is logged in should not block backups. Wendy's attempt and Michael's attempt both failed the same way, which points at the destination, not the user.

## Open questions

- Why does `backupd` stall in `FindingBackupVol` even though the image mounts?
- Does the stale `.interrupted` snapshot folders block a new session?
- Does the 2026-10-07 band write date mean the image was modified after the last completed snapshot (2026-09-12)?
- Is the Monterey SMB client mishandling the NAS share?
