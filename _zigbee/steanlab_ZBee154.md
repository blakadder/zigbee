---
date_added: 2026-12-04
model: ZBee154
vendor: steanlab
title: E-Ink Display (Hanshow Nebular 154QN / Plus / Pro)
category: misc
supports: battery, batterypct, identify, action, temperature
action: toggle
zigbeemodel: ['ZBee154']
compatible: [z2m, zha]
mlink: https://github.com/steanlab/ZBee154
link: https://hackaday.io/project/207483-zbee154
link2: 
link3: 
---
Open-source Zigbee 3.0 firmware (based on `pvvx/ZigbeeTLc`) for Hanshow Nebular 154 1.54" 200x200 4-color BWRY e-ink price tags (Telink TLSR8359 / HS9118).

Tested and verified on:
- **Hanshow Nebular 154QN**
- **Hanshow Nebular Plus 154QN**
- **Hanshow Nebular Pro 154QN**

Build log and hardware documentation: [Hackaday.io](https://hackaday.io/project/207483-zbee154)

### Zigbee2MQTT
Requires the external converter [`z2m/zbee154.mjs`](https://github.com/steanlab/ZBee154/blob/main/z2m/zbee154.mjs).
1. Copy `zbee154.mjs` into `data/external_converters/`.
2. Enable `enable_external_js: true` under `advanced:` in `configuration.yaml` (required in Z2M 2.11.0+).
3. *(Optional)* For Zigbee OTA updates, set `zigbee_ota_override_index_location: https://raw.githubusercontent.com/steanlab/ZBee154/main/ota_index.json` under `ota:`.
4. Restart Zigbee2MQTT and pair the tag.

### ZHA
Requires the custom quirk [`zha/quirk_zbee154.py`](https://github.com/steanlab/ZBee154/blob/main/zha/quirk_zbee154.py) in Home Assistant `custom_zha_quirks`.

### Pairing
Initial flashing requires USB-UART connection to the PCB test pads (see [HARDWARE.md](https://github.com/steanlab/ZBee154/blob/main/docs/HARDWARE.md)).
Once flashed, the tag pairs automatically on first boot or after power-cycling the batteries. Tap with an NFC reader/phone to trigger `action: toggle` and wake the radio for pending updates.
