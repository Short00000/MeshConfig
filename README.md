# MeshConfig
Easy Meshtastic Config Front End.
# 📘 Meshtastic Field Configurator – Developer Specification

### Version

**Draft 1.0 — October 2025**

### Purpose

Provide an easy, reliable tool to configure **T1000 Meshtastic radios** in the field via Windows laptops.  
The tool should automate provisioning (naming, channel setup, GPS, PSK management, etc.) while storing node configs locally for audit and re-deployment.

---

## 1️⃣ Core Functional Requirements

### A. Auto-Detection

- Detect connected serial (COM) ports automatically.
    
- Identify Meshtastic radio by attempting `meshtastic --info`.
    
- If multiple radios detected, prompt user to select which COM port to use.
    

### B. Display Device Info

- After detection, read and display:
    
    - Node ID (hardware ID from device)
        
    - Firmware version (string only — **no validation** or “latest” check)
        
    - Current Node Name (if available)
        
- Display these at the top of the interface for operator awareness.
    

---

## 2️⃣ User Input Options

| Category          | Setting             | Notes                                                       |
| ----------------- | ------------------- | ----------------------------------------------------------- |
| **Node Identity** | Node Name           | Required input; used for local config filename              |
| **GPS**           | Enable / Disable    | Boolean toggle                                              |
|                   | Update Interval     | Integer seconds (default 600)                               |
| **LoRa / Radio**  | Region              | Default: US                                                 |
|                   | Modem Preset        | Dropdown (LONG_FAST, MEDIUM_FAST, SHORT_FAST)               |
|                   | Frequency Slot      | Dropdown (see section 4)                                    |
|                   | Hop Limit           | Integer (default 3)                                         |
|                   | Override Duty Cycle | Always enabled automatically                                |
| **Bluetooth**     | 4-digit PIN         | Randomly generated or user input; default 5432              |
| **MQTT**          | Enable / Disable    | Boolean toggle                                              |
|                   | Mode                | Upload / Download (only visible if MQTT enabled)            |
| **Channels**      | 0 → Public          | default behavior                                            |
|                   | 1 → CHIWork         | Editable; PSK selection required                            |
|                   | +Add Channel        | Import via Meshtastic URL (optional future feature)         |
| **PSK**           | Generate new        | Generates 32-byte random key (Base64, prefixed “base64:”)   |
|                   | Select existing     | Loads from `/psk_library/`                                  |
| **Execution**     | Apply / Generate    | Creates and optionally runs PowerShell configuration script |

---

## 3️⃣ Local Data Handling

### File Structure

`/configs/       ← one JSON per node (full configuration snapshot) /psk_library/   ← stored PSKs by date/alias /scripts/       ← generated PowerShell scripts for re-upload /keys/          ← per-node public/private key exports /logs/          ← setup logs and run history`

### PSK Naming Convention

`YYYYMMDD_<index>_<alias>.psk`  
Example: `20251029_1_fieldops.psk`

### Per-Node Config File Example

`{   "NodeID": "!7c76be4d",   "NodeName": "CHI3",   "Firmware": "2.6.11.60ec05e",   "ConfiguredOn": "2025-10-29T21:00:00Z",   "LoRa": {     "region": "US",     "modem_preset": "SHORT_FAST",     "channel_num": 60,     "hop_limit": 3,     "override_duty_cycle": true   },   "Channels": [     { "index": 0, "name": "Public" },     { "index": 1, "name": "CHIWork", "psk_alias": "20251029_1" }   ],   "GPS": {     "enabled": false,     "update_interval": 600   },   "Bluetooth": {     "pin": "5821"   },   "MQTT": {     "enabled": false,     "mode": "upload"   },   "Keys": {     "public": "base64:...",     "private": "base64:..."   } }`

---

## 4️⃣ Frequency Slot Options

For **US915 region**, available frequency slots (per Meshtastic documentation) include:

|Slot|Center Frequency (MHz)|Notes|
|---|---|---|
|52|914.875|Low-mid, quiet|
|58|916.375|Slightly above default band|
|60|916.875|Near common IoT zone|
|68|918.875|Mid-high region|
|72|919.875|Upper edge; same as ANZ slot 20|

**Default selection:** Slot 60 (916.875 MHz)

These values map directly to the command:

`meshtastic --set lora.channel_num <slot_number>`

---

## 5️⃣ Pseudocode Flow

`BEGIN PROGRAM  detect_com_ports() if no ports:     alert "No radios detected."     exit if multiple:     prompt user to choose  read node_info = meshtastic --port COMX --info display node_info.firmware_version, node_info.nodeid  prompt for NODE_NAME prompt for GPS enabled / interval prompt for MODEM_PRESET (default SHORT_FAST) prompt for SLOT (list of 52, 58, 60, 68, 72) prompt for HOP_LIMIT (default 3) prompt for MQTT enabled / mode prompt for BLUETOOTH_PIN (random 4 digits) prompt for PSK (select existing or generate new) confirm CHANNEL_0 = Public, CHANNEL_1 = CHIWork confirm override_duty_cycle = true  on CONFIRM:     save config JSON under /configs/     write PSK (if new) under /psk_library/     generate PowerShell script under /scripts/     optionally execute script     export keys → /keys/     log action → /logs/setup_log.txt  END PROGRAM`

---

## 6️⃣ PowerShell Script Template

`$port = "COM12" $nodeName = "CHI3" $slot = 60 $psk = "base64:YOUR_GENERATED_KEY" $bluetoothPin = "5821"  meshtastic --port $port --factory-reset-device Start-Sleep -Seconds 10  meshtastic --port $port --set lora.region US meshtastic --port $port --set lora.modem_preset SHORT_FAST meshtastic --port $port --set lora.channel_num $slot meshtastic --port $port --set lora.hop_limit 3 meshtastic --port $port --set lora.override_duty_cycle true  meshtastic --port $port --set device.owner "$nodeName"  # GPS and notifications meshtastic --port $port --set position.gps_enabled false meshtastic --port $port --set position.position_broadcast_smart_enabled false meshtastic --port $port --set external_notification.enabled false  # Bluetooth meshtastic --port $port --set bluetooth.fixed_pin $bluetoothPin  # Channel 1 setup (CHIWork) meshtastic --port $port --ch-add meshtastic --port $port --ch-index 1 --ch-set name "CHIWork" --ch-set psk "$psk"  # MQTT meshtastic --port $port --set mqtt.enabled false  # Save keys & config meshtastic --port $port --get security.public_key > ".\keys\$nodeName-public.key" meshtastic --port $port --get security.private_key > ".\keys\$nodeName-private.key" meshtastic --port $port --export-config ".\configs\$nodeName.toml"  Write-Host "✅ Node $nodeName ($slot) configured successfully"`

---

## 7️⃣ Error Handling (Baseline)

- **Port access errors** → Retry once, then prompt user to replug device.
    
- **CLI failure (non-zero exit)** → capture stderr, append to `/logs/setup_log.txt`.
    
- **Missing Meshtastic binary** → prompt to install via `pip install meshtastic`.
    
- **Duplicate NodeName / NodeID** → warn before overwriting existing JSON/config.
    
- **PSK generation failure** → retry up to 3× before abort.
    

---

### ✅ Summary

This tool:

- Detects radios automatically
    
- Displays firmware and Node ID
    
- Lets operator choose slot, modem preset, GPS, and channel PSK
    
- Saves everything locally for audit
    
- Generates an executable PowerShell script to apply settings based on current 2.6.11.60ec05e firmware.  (note some commands have been updated in this version)
