# ESPHome LED Matrix Clock

A small Wi-Fi clock built with an ESP32-C3 Super Mini, a MAX7219 32x8 LED matrix and [ESPHome](https://esphome.io/).

## Features

- Full-height (8 row) digits
- 12-hour mode with AM/PM, or 24-hour mode
- Brightness slider (0–15) and 24-hour switch in the web interface
- Settings are kept after a reboot
- Time synced over the internet (SNTP)
- Bluetooth proxy for Home Assistant

## Hardware

- ESP32-C3 Super Mini
- MAX7219 LED matrix module, 4 x 8x8 (32x8 pixels)
- Jumper wires and a USB cable

## Wiring

| MAX7219 | ESP32-C3 Super Mini |
|---------|---------------------|
| VCC     | 5V                  |
| GND     | GND                 |
| DIN     | GPIO2               |
| CS      | GPIO1               |
| CLK     | GPIO0               |

## Installation

1. Install ESPHome, either as a Home Assistant add-on or from the [command line](https://esphome.io/guides/installing_esphome/).
2. Copy `clock.yaml` into your ESPHome configuration folder.
3. Add your Wi-Fi details to `secrets.yaml` in the same folder:

   ```yaml
   wifi_ssid: "your-network-name"
   wifi_password: "your-password"
   ```

4. Set your time zone in `clock.yaml`:

   ```yaml
   time:
     - platform: sntp
       id: sntp_time
       timezone: America/New_York
   ```

5. Flash the board over USB the first time. Later updates can be sent over Wi-Fi.

With the command line, steps 5 onward are:

```bash
esphome run clock.yaml
```

## Usage

Open the board's web page at `http://<device-name>.local` or at its IP address. The device name is set under `esphome:` in `clock.yaml`.

| Control       | What it does                                   |
|---------------|------------------------------------------------|
| Brightness    | 0 (dimmest) to 15 (brightest)                  |
| 24-Hour Clock | Off shows 12-hour time with AM/PM; on shows 24-hour time |

A short line in the middle of the display means the clock is still waiting for the time to sync.

The web page has no password by default, so anyone on your network can change these settings.

## Bluetooth Proxy

The clock also works as a Home Assistant [Bluetooth proxy](https://esphome.io/components/bluetooth_proxy/):

```yaml
esp32_ble_tracker:

bluetooth_proxy:
  active: true
```

It needs `api:` and the device added to Home Assistant. The ESP32-C3 shares one radio between Wi-Fi and Bluetooth and has limited memory. If it becomes unstable, remove `web_server:` and use the controls in Home Assistant instead, or remove the proxy.

## Troubleshooting

| Problem | Try |
|---------|-----|
| Too bright, even at 0 | Put tinted acrylic, window film or white paper over the matrix. 0 is the dimmest the chip can be set in software |
| Characters are sideways | Change `rotate_chip` to 90, 180 or 270 |
| Sections are in the wrong order | Set `reverse_enable: true` |
| Board won't boot or flash | GPIO2 is a boot strapping pin. Disconnect DIN while flashing, or move it to GPIO3 and update `mosi_pin` |
| Flickering or garbled display | The matrix runs on 5V and the board sends 3.3V signals. Add a level shifter such as a 74AHCT125 |
| Wi-Fi is slow to connect or keeps dropping | Adjust `output_power` under `wifi:`. Boards vary: 15dB worked better than 8.5dB on this build |
