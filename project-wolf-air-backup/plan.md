# wolf-air Time Machine Backup: Plan

Goal: get wolf-air backing up to `Backups-TM-Wolf` on the NAS under `tm-wolf-air`, covering all local users (michael, wendy). Observations are in [notes.md](notes.md).

## To Do

### Phase 1: Clean restart (when Wendy can)

1. Ask Wendy to restart wolf-air. Restart clears the stuck `backupd` session and the SMB mount.
2. After restart, log in as michael and check status:

   ```bash
   date
   timeout 20 tmutil status
   timeout 20 tmutil destinationinfo
   timeout 20 tmutil latestbackup
   ```

3. Expected: `Running = 0` and `destinationinfo` shows `Backups-TM-Wolf`. `latestbackup` may print nothing until the first backup completes.

### Phase 2: Start a test backup

1. Start a backup:

   ```bash
   timeout 20 tmutil startbackup
   ```

2. Watch progress every 60 to 90 seconds:

   ```bash
   timeout 20 tmutil status
   ```

3. If it stalls at `FindingBackupVol` for more than 5 minutes, record the time and move to Phase 3.

### Phase 3: Diagnose a stall

1. Check the recent `backupd` log, filtering out the `cache_delete` noise:

   ```bash
   timeout 60 log show --last 15m --predicate 'process == "backupd"' --style compact | grep -v cache_delete | tail -60
   ```

2. Confirm the image is attached:

   ```bash
   timeout 20 hdiutil info | grep -i -E "wolf|image-path"
   ```

3. Confirm the NAS share is reachable:

   ```bash
   ls /Volumes/Backups-TM-Wolf/
   ```

4. If the image is attached and the log shows nothing, try the `.interrupted` snapshot cleanup, but only after a backup of the NAS folder and only with explicit approval.

### Phase 4: Verify and record

1. Confirm a new snapshot completes, then check:

   ```bash
   timeout 20 tmutil latestbackup
   ```

2. Update [notes.md](notes.md) with the result and the time it took.
3. Confirm the Time Machine window shows a "Latest backup" date near today.

## To Decide

Not tasks. Each needs Michael's answer before any action.

1. Restart now or wait for Wendy?
2. Remove or rename the `.interrupted` snapshot folders on the NAS, or leave them?
3. Keep the `Backups-TM-Wolf` share name, or rename to match the `Backups-TM-Michael-Air` convention?
