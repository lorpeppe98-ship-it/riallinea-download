# Riallinea

**English** · [Italiano](README.it.md)

Play audio through several sound cards at once on Linux, time-aligned with each other.

Riallinea creates a virtual output that every program sees as the system output, then sends the signal to the real sound cards and compensates for the latency of each one. It is useful for combining USB, HDMI, Bluetooth and analog outputs, or for aligning a subwoofer with a pair of monitors.

![Main window](immagini/finestra.png)

## Features

- Delay for each output, calculated with a microphone or set by ear, shown in milliseconds, meters and feet
- L, R, M/C (mono/center) matrix for every physical channel
- 8-band parametric equalizer for each output, with low cut and high cut at 12 or 24 dB/octave
- Real hardware volume of each card, plus gain, mute and polarity inversion
- Test sounds for aligning a subwoofer with the main speakers
- Keeps running with the window closed, and adapts when a card is plugged in or removed

![Equalizer](immagini/equalizzatore.png)

## Requirements

Ubuntu 24.04 or later on a 64-bit PC (amd64), with PipeWire. The interface is in Italian only.

## Installation

1. Download [riallinea.deb](https://github.com/lorpeppe98-ship-it/riallinea-download/raw/main/riallinea.deb).
2. Open a terminal in the folder where you saved it and run:

   ```sh
   sudo apt install ./riallinea.deb
   ```

3. Open Riallinea from the applications menu, as your normal user and not as root.

To update, repeat the same steps: your settings are kept. To restart both the window and the audio engine: `riallinea --riavvia`.

## Quick start

1. Turn on the outputs you want under **Uscite**, then the switch at the top left.
2. Put the microphone at the listening position and choose it under **Microfono**.
3. Press **Misura e allinea** (measure and align), then **Verifica** (check).

Start with the volumes low.

## Known limits

- Measuring a subwoofer in a reflective room can be off by a few milliseconds, so fine-tune it by ear.
- Bluetooth latency can change at every connection. If it does, measure again.

## License

Copyright © 2026 Broadcast System di Lorusso Giuseppe. Riallinea is free to download and use, including for work. It is not open source: you may not modify, decompile, redistribute or sell it without written permission. The full terms are in [LICENSE](LICENSE) (Italian), with an [English translation](LICENSE.en.md).

Bug reports and suggestions are welcome under Issues, in English or Italian.
