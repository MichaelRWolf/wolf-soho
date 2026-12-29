# HOWTO_rascally_raccoon_PtP_config.md

## Purpose

Bench configuration of Ubiquiti airMAX PtP link (NanoStation Loco 5AC) for the **Rascally Raccoon** winter site. This document covers *logical* setup only. No ladders.

---

## Hardware in Scope

* 2× NanoStation Loco 5AC (AP + Station)
* 24V passive PoE injectors (POE-24-12W)
* MacBook with USB-C Ethernet adapter

---

## Safety / Guardrails

* Do **not** change your primary network location
* Use a temporary macOS Location (e.g. `Ubiquiti Setup`)
* Configure **one radio at a time**

---

## macOS Setup (Temporary Location)

1. System Settings → Network → Location → **Add Location**
2. Name: `Ubiquiti Setup` (already exists on michael-air; reuse it)
3. Enable only **Belkin USB-C LAN / Thunderbolt Ethernet**
4. IPv4: **Configure Manually**
   * IP Address: `192.168.1.100`
   * Subnet Mask: `255.255.255.0`
   * Router: *(leave blank)*
5. Wi-Fi: Off

*Note: The Loco5AC radios are managed via static IPs in `192.168.1.0/24` (AP: `192.168.1.20`, Station: `192.168.1.21`). Manual IP is required for bench setup.*

### Bench alias (preferred on michael-air)

Tried "Using DHCP with Manual Address" in System Settings. The IP field stays at `0.0.0.0` with a warning, so it won't save. Use the alias instead. It lasts until reboot, and it works from the **Automatic** location, so the Mac keeps DHCP internet on the same adapter.

```bash
sudo ifconfig en12 alias 192.168.1.100 255.255.255.0
ifconfig en12 | grep 192.168.1.100
ping -c 3 192.168.1.20
ping -c 3 192.168.1.21
```

Remove it when done:

```bash
sudo ifconfig en12 -alias 192.168.1.100
```

Open the radio pages in **Safari** at `https://192.168.1.20` and `https://192.168.1.21`.

---

## Wiring (Bench)

```text
MacBook → USB-C Ethernet → PoE LAN (⚡) → PoE PoE (⇄) → Loco
```

* Use the **LAN/⚡** port for the Mac
* Use the **PoE/⇄** port for the radio

---

## Accessing the Device

* **SSH**: `ssh admin@192.168.1.20` (preferred)
* **Web UI**: `http://192.168.1.20` (Safari only; Chrome blocks HTTP)

---

## Common Settings (Both Radios)

* Firmware: current / matching
* Country: United States
* Management radio: Enabled (temporarily)
* Power: 24V passive PoE (POE-24-12W injector)

---

## PtP Roles: AP vs Station

In a Point-to-Point link, one radio is the **AP (master)** and the other is the **Station (client)**.

|                          | AP (Access Point)            | Station                    |
|--------------------------|------------------------------|----------------------------|
| **Role**                 | Master / Hub                 | Client / Spoke             |
| **Creates the network**  | Yes -- broadcasts SSID       | No -- joins SSID           |
| **Waits for connection** | Yes                          | No -- initiates connection |
| **Typical location**     | Fixed infrastructure (House) | Mobile/remote end (RV)     |

**UI Settings (Wireless → Basic Wireless Settings):**

| Radio        | ACCESS POINT              | PTP MODE |
|--------------|---------------------------|----------|
| House (AP)   | **On**                    | **On**   |
| RV (Station) | **Off** (implies Station) | **On**   |

---

## House-Side Radio (AP / PTP Master)

* MAC Address: **1C:6A:1B:CA:EF:9B**
* Config backup (2026-12-28): 1Password, `Wolfden - Ubiquiti Loco5AC - AP PtP`, attachment `loco-ap_config_2026-12-28.cfg`

**Device label** (photo: [loco_ap_label.jpg](loco_ap_label.jpg), taken 2026-12-28):

* Model: NanoStation AC loco, M/N `Loco5AC`
* Power: 24V 0.3A GigE PoE
* FCC ID: SWX-NS5ACLW / IC: 6545A-NS5ACLW
* MAC ID (label): `1C6A1BCAEF9B`
* Label part code: `*2530AV`
* No default password on the label.

**UI Settings (Network):**

* NETWORK MODE: **Bridge**
* MANAGEMENT IP ADDRESS: **Static**
* IP ADDRESS: `192.168.1.20`
* NETMASK: `255.255.255.0`
* GATEWAY: *(leave blank)*
* DNS: *(leave blank)*

**UI Settings (Wireless → Basic Wireless Settings):**

* ACCESS POINT: **On**
* PTP MODE: **On**
* SSID: `Running Wolf PtP`
* WPA SECURITY: **Personal**
* WPA2 PRESHARED KEY: *(see 1Password: Wolfden - Ubiquiti Running Wolf PtP - WPA2 Link Key)*
* CHANNEL WIDTH: **40 MHz**
* FREQUENCY: Manual (avoid DFS initially)

---

## RV-Side Radio (Station)

* MAC Address: **1C:6A:1B:C6:E5:A3**
* Config backup (2026-12-28): 1Password, `Wolfden - Ubiquiti Loco5AC - Station PtP`, attachment `loco-station_config_2026-12-28.cfg`

**UI Settings (Network):**

* NETWORK MODE: **Bridge**
* MANAGEMENT IP ADDRESS: **Static**
* IP ADDRESS: `192.168.1.21`
* NETMASK: `255.255.255.0`
* GATEWAY: *(leave blank)*
* DNS: *(leave blank)*

**UI Settings (Wireless → Basic Wireless Settings):**

* ACCESS POINT: **Off** *(Off implies Station, not AP)*
* PTP MODE: **On**
* SSID: `Running Wolf PtP`
* WPA SECURITY: **Personal**
* WPA2 PRESHARED KEY: *(see 1Password: Wolfden - Ubiquiti Running Wolf PtP - WPA2 Link Key)*
* LOCK TO AP MAC: **1C:6A:1B:CA:EF:9B** *(House AP -- prevents connecting to rogue APs)*

---

## Using ssh(1)

SSH access requires legacy algorithm support on modern macOS.

### SSH Command

```bash
ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 \
    -o HostKeyAlgorithms=+ssh-rsa \
    -o Ciphers=+aes128-cbc \
    admin@192.168.1.20
```

### SSH Config (recommended)

Add to `~/.ssh/config`:

```ssh-config
Host loco
    HostName 192.168.1.20
    User admin
    HostKeyAlgorithms +ssh-rsa
    KexAlgorithms +diffie-hellman-group1-sha1
    Ciphers +aes128-cbc
```

Then connect with: `ssh loco`

### Useful Commands

```bash
# Show device status
cat /etc/board.info

# Show wireless config
cat /tmp/system.cfg | grep wireless

# Show network config
cat /tmp/system.cfg | grep netconf

# Backup config
cat /tmp/system.cfg > backup.cfg

# Apply changes after editing
cfgmtd -w -p /etc/

# Reboot device
reboot
```

---

## 1Password Notes

Three 1Password entries:

1. **Wolfden - Ubiquiti Loco5AC - House PtP (AP)**
2. **Wolfden - Ubiquiti Loco5AC - RV PtP (Station)**
3. **Wolfden - Ubiquiti Running Wolf PtP - WPA2 Link Key** (linked from #1 and #2)

### Wolfden - Ubiquiti Loco5AC - House PtP (AP)

```text
Role: Point-to-Point bridge - Access Point (AP)
Location: House
Physical Mount: TBD (house-facing RV direction)
Power: 24V passive PoE (POE-24-12W injector)

MAC Address: 1C:6A:1B:CA:EF:9B
Firmware: WA.ar934x.v8.7.11.46972.220614.0420
Band: 5 GHz
Peer: RV-side Loco5AC (Station)

UI Settings (Network):
  NETWORK MODE: Bridge
  MANAGEMENT IP ADDRESS: Static
  IP ADDRESS: 192.168.1.20
  NETMASK: 255.255.255.0
  GATEWAY: (leave blank)
  DNS: (leave blank)

UI Settings (Wireless → Basic Wireless Settings):
  ACCESS POINT: On
  PTP MODE: On
  SSID: Running Wolf PtP
  WPA SECURITY: Personal
  WPA2 PRESHARED KEY: (see 1Password: Wolfden - Ubiquiti Running Wolf PtP - WPA2 Link Key)
  CHANNEL WIDTH: 40 MHz
  FREQUENCY: Manual (avoid DFS initially)

Access:
  SSH: ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa -o Ciphers=+aes128-cbc admin@192.168.1.20
  Web UI: http://192.168.1.20 (Safari only)
```

### Wolfden - Ubiquiti Loco5AC - RV PtP (Station)

```text
Role: Point-to-Point bridge - Station
Location: RV
Physical Mount: TBD (RV-facing house direction)
Power: 24V passive PoE (POE-24-12W injector)

MAC Address: 1C:6A:1B:C6:E5:A3
Firmware: WA.ar934x.v8.7.11.46972.220614.0420
Band: 5 GHz
Peer: House-side Loco5AC (AP)

UI Settings (Network):
  NETWORK MODE: Bridge
  MANAGEMENT IP ADDRESS: Static
  IP ADDRESS: 192.168.1.21
  NETMASK: 255.255.255.0
  GATEWAY: (leave blank)
  DNS: (leave blank)

UI Settings (Wireless → Basic Wireless Settings):
  ACCESS POINT: Off (Off implies Station, not AP)
  PTP MODE: On
  SSID: Running Wolf PtP
  WPA SECURITY: Personal
  WPA2 PRESHARED KEY: (see 1Password: Wolfden - Ubiquiti Running Wolf PtP - WPA2 Link Key)
  LOCK TO AP MAC: 1C:6A:1B:CA:EF:9B (House AP -- prevents connecting to rogue APs)

Access:
  SSH: ssh -o KexAlgorithms=+diffie-hellman-group1-sha1 -o HostKeyAlgorithms=+ssh-rsa -o Ciphers=+aes128-cbc admin@192.168.1.21
  Web UI: http://192.168.1.21 (Safari only)
```

---

## Validation (Bench)

* Both radios reachable via Ethernet (loco-ap: 192.168.1.20, loco-station: 192.168.1.21)
* Station sees AP (check Main/Status page)
* Signal strength visible (dBm)
* Peer MAC matches expected

---

## Before Moving On

* Restore macOS Location to **Automatic**
* Power down radios
* Label radios physically (House / RV)

---

END
