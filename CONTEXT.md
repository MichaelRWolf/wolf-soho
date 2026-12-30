# Wolfden Device Registry

Standard names for all devices. Use these names in project files and session notes to prevent
ambiguous language. Read this file at the start of any network-related session.

## Network Infrastructure -- Rascally Raccoon PtP (Winter 2025-2026)

| Name                   | Device                                                      | IP (Static)  |
|------------------------|-------------------------------------------------------------|--------------|
| `beryl`                | GL.iNet Beryl GL-MT1300                                     |              |
| `loco-station`         | Ubiquiti NanoStation Loco5AC                                | 192.168.1.21 |
| `running-wolf-hotspot` | Netgear Nighthawk M1 (info: no longer active. sold 2026-11) |              |
| `wolfden-nas`          | Synology DS220j                                             |              |
| `wolfden-mesh`         | Ubiquiti UAP-AC-M-US                                        |              |
| `cheapo-extender`      | Generic USB WiFi repeater                                   |              |

## Network Infrastructure -- Rascally Raccoon PtP (Winter 2025-2026) -- Moe's House Side

| Name          | Device                                        | IP (Static)                                      |
|---------------|-----------------------------------------------|--------------------------------------------------|
| `loco-ap`     | Ubiquiti NanoStation Loco5AC                  | 192.168.1.20                                     |
| `moe-router`  | T-Mobile modem/gateway (installed 2026-12-29) | 192.168.12.1 (DHCP gateway, observed from beryl) |
| `moes-roomba` | iRobot Roomba i7                              |                                                  |

### Retired names

| Name              | Device           | Status                                                                |
|-------------------|------------------|-----------------------------------------------------------------------|
| `spectrum-router` | Spectrum SAC2V1A | Decommissioned 2026-12-29; replaced by `moe-router`. Dated logs only. |

Current setup: [PROJECT_raccoon_ethernet_2026-12.md](PROJECT_raccoon_ethernet_2026-12.md).

## Network Infrastructure -- Trails End Campground (Summer 2026)

| Name                 | Device                                           | IP (Static)   |
|----------------------|--------------------------------------------------|---------------|
| `loco-bridge`        | Ubiquiti NanoStation Loco5AC                     | 192.168.1.22  |
| `eap225-outdoor`     | TP-Link EAP225-Outdoor Wireless AC1200           | 192.168.8.130 |
| `surge-protector-01` | Ubiquiti Outdoor Ethernet Surge Protector (10kA) |               |
| `surge-protector-02` | Ubiquiti Outdoor Ethernet Surge Protector (10kA) |               |

### EAP225 Dual-IP Configuration

- **Bridged to Beryl**: 192.168.8.130 (static IP reservation on Beryl)
- **Standalone mode**: 192.168.1.9 (via mDNS discovery at `omadaeap.net`)
- **Access**: Both modes accessible via `omadaeap.net` or direct IP

### Antenna Survey & Location Registry

**Authoritative Source:** [Trails_End/antenna_survey.md](Trails_End/antenna_survey.md)

**Zero Point Reference:** Welcome Antenna (MAC suffix :38)

**Confirmed Antennas:**

- Welcome Antenna (:38) -- 0 ft, primary outdoor reception (channels 36, 44)
- Barn North Antenna (:C1) -- 200 ft, bearing 45° (outdoor ridge, north roof)
- Barn Equipment Panel (:93) -- 227 ft, bearing 15° (inside barn, north window)

**Unconfirmed Candidates (need field verification):**

- Site 3 -- 210 ft, bearing 0°
- Dirt Circus -- 657 ft, bearing 135°
- Pump House -- 1,392 ft, bearing 270°
- Barn Farm Antenna (reserved for south-side inside barn, if exists)

**PtP Link Candidate:** Site 3 ↔ Pump House (1,254 ft, bearing 260°)

## Computing Devices

| Name             | Device                                    | Status                                                                            |
|------------------|-------------------------------------------|-----------------------------------------------------------------------------------|
| `michael-air`    | MacBook Air (M3, 2024, 16GB/256GB)        | Primary (since 2026-08); +wendy login (UID 501, admin, interim pending wendy-air) |
| `michael-pro`    | MacBook Pro 13" (2020, A2251, 16GB/512GB) | Water damaged 2026-06                                                             |
| `wendy-pro`      | MacBook Pro (Wendy's)                     | Water damaged 2026-08                                                             |
| `wolf-air`       | MacBook Air                               | Backup for Michael/Wendy                                                          |
| `michael-iphone` | iPhone (Michael's)                        |                                                                                   |
| `wendy-iphone`   | iPhone (Wendy's)                          |                                                                                   |

## Test & Measurement

| Name      | Device                          |
|-----------|---------------------------------|
| `tds340a` | Tektronix TDS 340A oscilloscope |

## Accessories

| Name             | Device                                   |
|------------------|------------------------------------------|
| `anker-dongle`   | Anker USB-C to Gigabit Ethernet adapter  |
| `belkin-dongle`  | Belkin USB-C to Gigabit Ethernet adapter |
| `poe-rv`         | Ubiquiti POE-24-12W passive PoE injector |
| `poe-moe`        | Ubiquiti POE-24-12W passive PoE injector |
| `poe-trails-end` | Ubiquiti POE-24-12W passive PoE injector |

## SSIDs

| Canonical name             | Actual SSID                | Device                                | Band   | (GHz)   | BSSID                  |
|----------------------------|----------------------------|---------------------------------------|--------|---------|------------------------|
| `running-wolf-router`      | Running Wolf Router        | beryl                                 | 2.4    |         | *disabled*             |
| `running-wolf-router-5g`   | Running Wolf Router - 5G   | beryl                                 |        | 5.0     | 94:83:C4:11:9C:DA      |
| `running-wolf-guest`       | Running Wolf Guest         | beryl                                 | 2.4    |         | *disabled*             |
| `running-wolf-guest-5g`    | Running Wolf Guest - 5G    | beryl                                 |        | 5.0     | *disabled*             |
| -------------------------- | -------------------------- | ------------------------------------- | ------ | ------- | ---------------------- |
| `running-wolf-hotspot`     | Running Wolf Hot Spot      | running-wolf-hotspot (Nighthawk M1)   | 2.4    | 5.0     | see equipment_*        |
| -------------------------- | -------------------------- | ------------------------------------- | ------ | ------- | ---------------------- |
| `running-wolf-ptp`         | Running Wolf PtP           | loco-ap ↔ loco-station RF link        |        | 5.0     | airMAX link            |
| -------------------------- | -------------------------- | ------------------------------------- | ------ | ------- | ---------------------- |

## Reference Docs

| Topic                           | File                                                                                             |
|---------------------------------|--------------------------------------------------------------------------------------------------|
| Computing device specs          | [equipment_computing.md](equipment_computing.md)                                                 |
| Networking equipment specs      | [equipment_networking.md](equipment_networking.md)                                               |
| Portable / Briefcase & Backpack | [equipment_portable.md](equipment_portable.md)                                                   |
| RV network variants             | [network_rv.md](network_rv.md)                                                                   |
| Physical PtP installation       | [Ubiquiti/HOWTO_rascally_raccoon_PtP_install.md](Ubiquiti/HOWTO_rascally_raccoon_PtP_install.md) |
| PtP config / bench setup        | [Ubiquiti/HOWTO_rascally_raccoon_PtP_config.md](Ubiquiti/HOWTO_rascally_raccoon_PtP_config.md)   |
| PtP settings reference          | [Ubiquiti/ubiquiti_loco_ptp_settings.md](Ubiquiti/ubiquiti_loco_ptp_settings.md)                 |
| PtP operations / health         | [Ubiquiti/HOWTO_ubiquiti_loco_ptp_operations.md](Ubiquiti/HOWTO_ubiquiti_loco_ptp_operations.md) |
| beryl SSH / UCI reference       | [GL-iNet/beryl-cheat-sheet.md](GL-iNet/beryl-cheat-sheet.md)                                     |
