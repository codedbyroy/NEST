# Web Flasher & ESP32 Browser Commissioning

You can flash NEST ESP32 firmware directly from your browser (Chrome/Edge/Opera) without installing Arduino IDE, `arduino-cli`, or board toolchains.

## How to Flash via Browser
1. Connect your ESP32 dev board to your computer via a data USB cable.
2. Open the live dashboard ([NEST Dashboard](https://nest-dashboard-roy.leggeth069.workers.dev/)) or local `results/nest/NEST_Dashboard.html`.
3. Click the **"Flash / Configure Node"** button in the top header or serial inspector panel.
4. Select your ESP32 port and click **Flash Firmware**.
5. Once flashed, use the **Provisioning Wizard** tab to configure your Room Profile ID, Dry-Run mode, and serial logging baud rate.

## Alternative: PlatformIO CLI
If you prefer building from source via CLI:
```zsh
cd firmware
pio run -t upload
```
