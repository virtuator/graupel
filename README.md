# Graupel setup

The setup page for **Graupel**, a tiny e-paper weather display.

**→ https://virtuator.github.io/graupel/**

## How setup works

1. Hold the button on Graupel for 3 seconds. It shows a QR code and its
   Bluetooth name, `Graupel-XXXX`.
2. Scan the QR code. It opens this page with `?d=XXXX#k=…`: the page offers
   exactly that device, and `k` is a one-time key for this setup.
3. Connect, enter your Wi-Fi and location, and send. Graupel shows the weather
   about a minute later.

The page talks to the device directly over Bluetooth. Your Wi-Fi password goes
from your browser to the device and nowhere else, encrypted with the one-time
key from the QR code. Only someone who can see Graupel's screen can configure
it. The key sits after the `#`, which browsers never send to the web server.
The page loads nothing from third parties, and asks for your location only
when you tap "Use my location".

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
`?d=`) and writes one encrypted message to a characteristic:

| | UUID |
|---|---|
| Service | `4fafc201-1fb5-459e-8fcc-c5c9c331914b` |
| Characteristic (write) | `beb5483e-36e1-4688-b7f5-ea07361b26a8` |

The message is `IV (12 bytes) | ciphertext | tag (16 bytes)`: AES-128-GCM with
the key from `#k=` (16 bytes, base64url without padding), a random IV and no
additional data. The plaintext is this JSON:

```json
{ "ssid": "…", "pass": "…", "lat": 47.3769, "lon": 8.5417, "name": "Zürich" }
```

The device makes a new key for each setup session and rejects anything that
doesn't decrypt with it. All of this must match the firmware.

## License

The page is MIT-licensed (see [LICENSE](LICENSE)). The Silkscreen font is by
The Silkscreen Project Authors under the SIL Open Font License 1.1
([fonts/OFL-Silkscreen.txt](fonts/OFL-Silkscreen.txt)).
