# MeshCore for the B&Q Station G1

This is an **unofficial** fork of [MeshCore](https://github.com/meshcore-dev/MeshCore) that adds
firmware for the [B&Q Consulting Station G1](https://meshtastic.org/docs/hardware/devices/station-series/)
(original ESP32, SX1262 radio with an external power amplifier). It is not made or supported by the
MeshCore team or by B&Q Consulting. For any other device, use the official MeshCore firmware.

The G1 support builds on [meshcore-dev/MeshCore#1749](https://github.com/meshcore-dev/MeshCore/pull/1749) by @gordol.

## Download

Every change to `main` is built automatically. Get the newest files from
[Releases](https://github.com/jlochhead/MeshCore/releases/latest).

| File | What it is |
|---|---|
| `Station_G1_companion_radio_ble_wifi-*` | Companion, Bluetooth **or** Wi-Fi (switch on the screen) |
| `Station_G1_companion_radio_ble-*` | Companion, Bluetooth only |
| `Station_G1_companion_radio_usb-*` | Companion over USB |
| `Station_G1_repeater-*` | Repeater |

Each firmware comes in two forms:

- **`-merged.bin`**: first install, or replacing Meshtastic. Flash at address `0x0`. This erases settings.
- **`.bin`**: updating an existing MeshCore install. Flash at address `0x10000`. Keeps settings and contacts.

## Flashing

Connect the G1 by USB and use [esptool](https://docs.espressif.com/projects/esptool/) or the
browser-based [ESP Tool](https://espressif.github.io/esptool-js/). With esptool:

```
esptool.py --chip esp32 write_flash 0x0 Station_G1_companion_radio_ble_wifi-<version>-merged.bin
```

Back up first if you might want to go back: `esptool.py --chip esp32 read_flash 0 0x400000 backup.bin`.

## Bluetooth or Wi-Fi

The G1's ESP32 doesn't have enough memory to run Bluetooth and Wi-Fi together, so the
`ble_wifi` firmware runs one per boot.

1. Connect the MeshCore app over Bluetooth and enter your Wi-Fi network name and password on the
   app's Wi-Fi settings page.
2. On the G1's screen, go to the **Connection** page and long-press the button to switch to Wi-Fi.
   It reboots into Wi-Fi mode. Long-press again to go back to Bluetooth.
3. In the app, connect by TCP to the G1's IP address (shown on the screen), port **5000**,
   or to `meshcore_<node name>.local`.

Notes:

- Wi-Fi is 2.4 GHz only (an ESP32 limit).
- The G1 accepts one app connection at a time; a new one replaces the old one. If the app gets
  stuck, force-quit and reopen it.

## What's different from MeshCore

- Station G1 board support (screen, button, battery reading, radio and amplifier settings).
- Bluetooth-or-Wi-Fi switch for the companion firmware (build flag `WIFI_BLE_EXCLUSIVE`, G1 only).
- In Wi-Fi mode: Wi-Fi power saving off, and the node is findable as `meshcore_<node name>.local`.
- Fixes that apply to all ESP32 boards:
  - Bluetooth could stay "connected" with no app attached and stop advertising.
  - The companion main loop never paused on ESP32, which starved Wi-Fi and dropped most packets.

## Hardware cautions

- The SX1262 output is capped at 16 dBm (`MAX_LORA_TX_POWER=16`) because the G1's amplifier
  saturates above that. Don't raise it.
- Always attach the LoRa antenna before powering the G1.
