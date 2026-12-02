# Graupel setup

The setup page for **Graupel**, a tiny e-paper weather display.

**→ https://virtuator.github.io/graupel/**

## How setup works

1. Hold the button on Graupel for 3 seconds. It shows a QR code and its
   Bluetooth name, `Graupel-XXXX`.
2. Scan the QR code. It opens this page with `?d=XXXX`, so the page offers
   exactly that device.
3. Connect, enter your Wi-Fi and location, and send. Graupel shows the weather
   about a minute later.

The page talks to the device directly over Bluetooth. Your Wi-Fi password goes
from your browser to the device and nowhere else. The page loads nothing from
third parties, and asks for your location only when you tap "Use my location".

## Browsers

- **Chrome or Edge** on a computer or Android phone: works directly.
- **iPhone and iPad:** their browsers can't use Bluetooth. Open the page in a
  small Bluetooth app instead, for example
  [Bluefy](https://apps.apple.com/app/id1492822055); the page explains this.
- **Firefox, Safari on a Mac:** not supported (no Web Bluetooth).

## Demo

To look at every step without a device:

- [`?demo`](https://virtuator.github.io/graupel/?demo): a pretend Graupel to connect to
- [`?demo=ios`](https://virtuator.github.io/graupel/?demo=ios): the iPhone/iPad hint
- [`?demo=nobt`](https://virtuator.github.io/graupel/?demo=nobt): the hint for browsers without Bluetooth

## For firmware developers

The page connects to a device named `Graupel-XXXX` (or any `Graupel…` without
`?d=`) and writes one JSON object to a characteristic:

| | UUID |
|---|---|
| Service | `4fafc201-1fb5-459e-8fcc-c5c9c331914b` |
| Characteristic (write) | `beb5483e-36e1-4688-b7f5-ea07361b26a8` |

```json
{ "ssid": "…", "pass": "…", "lat": 47.3769, "lon": 8.5417, "name": "Zürich" }
```

These must match the firmware.

## License

The page is MIT-licensed (see [LICENSE](LICENSE)). The Silkscreen font is by
The Silkscreen Project Authors under the SIL Open Font License 1.1
([fonts/OFL-Silkscreen.txt](fonts/OFL-Silkscreen.txt)).
