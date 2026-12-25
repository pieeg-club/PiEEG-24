<div align="center">

# PiEEG-24

**24 channels of EEG on a Raspberry Pi**

Open-source shield with 3 × TI ADS1299 · EEG, EMG, ECG<br>
Linux app · PiEEG-server · Python SDK

[Docs](https://docs.pieeg.com/hardware/devices/pieeg-24) · [Store](https://pieeg.com/store/pieeg-24) · [Buy at Elecrow](https://www.elecrow.com/pieeg-24.html) · [Discord](https://discord.gg/5Ps24p47)

[![Download for Raspberry Pi](https://img.shields.io/badge/DOWNLOAD-Raspberry_Pi-C51A4A?style=for-the-badge&logo=raspberrypi&logoColor=white)](https://github.com/pieeg-club/PiEEG-24/releases/download/v0.52.1/pieeg_0.52.1_arm64.deb)
[![Download for Linux PC](https://img.shields.io/badge/DOWNLOAD-Linux_PC-0A7BBB?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/pieeg-club/PiEEG-24/releases/download/v0.52.1/pieeg_0.52.1_amd64.deb)

<img src="https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/13/pieeg24_board_photo.webp" alt="PiEEG-24 shield" width="460">

</div>

> [!WARNING]
> PiEEG-24 is **not a medical device**. It is for research, education and engineering. Run it **from a 5 V battery (power bank) only**, never from the mains, and read the [safety page](https://docs.pieeg.com/hardware/devices/pieeg-24/safety) before the first recording.

## Software for PiEEG-24

There are three ways to use the board.

| | [1. PiEEG-server](#1-pieeg-server) | [2. Linux app](#2-linux-app) | [3. Python SDK](#3-python-sdk) |
|---|---|---|---|
| **Best for** | Watching from another device, or feeding your own program | Seeing and recording EEG on the Raspberry Pi | Writing your own Python code |
| **Coding** | None to watch, a little to use the data | None | Python |
| **You get** | A live dashboard in any browser, plus a live data stream | A window with live channels, spectrum, head map and recording | Self-test, live plot, recording scripts and a driver |
| **Install** | [One command](#install) | [The same command](#install) | `git clone` |

Only one program can use the board at a time. Close one before you start another.

## Install

One package installs both PiEEG-server and the Linux app. Needs the 64-bit Raspberry Pi OS with desktop, Bookworm or newer. Paste this in a terminal and press Enter. The Raspberry Pi restarts at the end.

```bash
cd ~ && wget -O pieeg_0.52.1_arm64.deb https://github.com/pieeg-club/PiEEG-24/releases/download/v0.52.1/pieeg_0.52.1_arm64.deb && {
sudo systemctl disable --now pieeg-server 2>/dev/null
sudo raspi-config nonint do_spi 0
sudo apt update
sudo apt install -y ./pieeg_0.52.1_arm64.deb && sudo reboot
}
```

## 1. PiEEG-server

The server reads the board and sends the data to your network. You watch in a browser, on any device in the same network.

![PiEEG dashboard with 24 live channels, spectrum and head map](Images/pieeg-linux-live-data.png)

*Simulated signal.*

1. On the Raspberry Pi, open **PiEEG** from the menu.
2. Choose **PiEEG-24**, tick **Share on my network** and press **Start**.
3. On a phone, tablet or computer in the same network, open **http://raspberrypi.local:1617**

If that address does not open, use the IP address of the Raspberry Pi. `hostname -I` shows it.

> [!NOTE]
> While sharing is on, anyone on the same network can watch and control the session. Use it only on a network you trust.

### Use the live data in your own program

Every sample is sent as JSON over a WebSocket on port 1616. Install the library with `sudo apt install -y python3-websockets`, then:

```python
import asyncio, json, websockets

async def main():
    async with websockets.connect("ws://127.0.0.1:1616") as ws:
        async for message in ws:
            frame = json.loads(message)
            if "channels" in frame:
                print(frame["channels"])   # 24 values in microvolts

asyncio.run(main())
```

This runs on the Raspberry Pi while live data is showing. From another computer, turn sharing on and replace `127.0.0.1` with the address of the Raspberry Pi.

### Standalone server

[PiEEG-server](https://github.com/pieeg-club/PiEEG-server) can also be installed on its own. The current version, 0.53.0, checks a PiEEG-24 but does not stream from it yet, so use the package above for live data.

```bash
pieeg-server doctor --hardware --device pieeg24
```

## 2. Linux app

See and record all 24 channels in one window. It also works with PiEEG-8 and PiEEG-16.

![Start PiEEG in three steps, then see the live data](Images/pieeg-linux-easy-start.png)

### Start

1. Open **PiEEG** from the menu.
2. Choose **PiEEG-24**.
3. Press **Start**.

Press **Record** to save a CSV file. **File > Open recordings folder** shows your files.

No board yet? Choose **Demo signal**.

### Linux PC

The [Linux PC version](https://github.com/pieeg-club/PiEEG-24/releases/download/v0.52.1/pieeg_0.52.1_amd64.deb) is for Ubuntu and Debian. It shows the data of a Raspberry Pi on your network, or a demo signal. The board itself always plugs into a Raspberry Pi.

## 3. Python SDK

Simple scripts and a driver for your own code, in the [`SDK`](SDK) folder.

**1. Enable SPI.** Run `sudo raspi-config` and choose **Interface Options → SPI → Yes**, then reboot. Keep GPIO19 and GPIO21 free: no SPI1 overlay and no I²S audio overlay in `/boot/firmware/config.txt`.

**2. Install.**

```bash
sudo apt install -y git python3-spidev python3-numpy python3-scipy python3-matplotlib python3-openpyxl
git clone https://github.com/pieeg-club/PiEEG-24.git
cd PiEEG-24/SDK
```

**3. Self-test (no electrodes).**

```bash
python3 selftest.py
```

![PiEEG-24 self-test](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/13/pieeg24_selftest.webp)

**4. Live view.** Connect the electrodes, then:

```bash
python3 plot_live.py                 # 24 channels, 1–40 Hz, 50 Hz notch
python3 plot_live.py --save rec.csv  # also record to CSV
```

> [!NOTE]
> Close the PiEEG app before you run these scripts. If an older PiEEG Server is running, run `python3 reset_gpio.py` first to stop it and free the pins.

### Scripts and driver

| Script | What it does |
|---|---|
| [`selftest.py`](SDK/selftest.py) | Chip IDs, data rate, noise with shorted inputs, internal test signal; PASS/FAIL and a PNG report |
| [`plot_live.py`](SDK/plot_live.py) | Live plot of 24 channels. Options: `--mode`, `--rate`, `--lo`/`--hi`, `--notch`, `--raw`, `--save`. Keys: `n` `t` `s` `+` `-` `a` |
| [`record.py`](SDK/record.py) | Records to Excel with `data` and `summary` sheets |
| [`record_short.py`](SDK/record_short.py) | Records the noise floor with all inputs shorted |
| [`one_channel.py`](SDK/one_channel.py) | Large live view of one channel |
| [`reset_gpio.py`](SDK/reset_gpio.py) | Stops PiEEG Server and frees the SPI/GPIO pins |
| [`pieeg24.py`](SDK/pieeg24.py) | The driver for your own code |

Add `--mock` to any script to try it without hardware.

```python
from pieeg24 import PiEEG24

with PiEEG24(sample_rate=250) as dev:
    print(dev.chip_ids)    # three IDs, 0x3E each
    data = dev.read(250)   # numpy array (250, 24), microvolts
```

# Hardware

## At a glance

| | |
|---|---|
| **Channels** | 24 biosignal inputs, plus reference and bias |
| **Converters** | 3 × TI ADS1299, 24-bit, 8 channels each, one shared clock |
| **Sample rate** | 250 SPS default; 500, 1000, 2000 SPS in the SDK |
| **Noise** | 0.47–0.85 µV rms per channel with inputs shorted (self-test) |
| **Signals** | EEG, EMG, ECG |
| **Host** | Raspberry Pi 3, 4 or 5, 40-pin header |
| **Interface** | SPI0, one chip select and one DRDY line per chip |
| **Electrodes** | Dry or wet Ag/AgCl, 2.54 mm headers J2, J3, J4 |
| **Board** | 65.1 × 56.2 mm, 4 × Ø2.7 mm holes on the Raspberry Pi pattern |
| **Power** | 5 V battery only |

## Connectors and LEDs

![PiEEG-24 board overview](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/13/pieeg24_overview.webp)

| Part | What it is |
|---|---|
| **J1** | 40-pin socket to the Raspberry Pi |
| **J2** | Ref, Bias, electrodes E1–E8 (chip 1, U5) |
| **J3** | Electrodes E9–E16 (chip 2, U6) |
| **J4** | Electrodes E17–E24 (chip 3, U7) |
| **D1** | Power LED |
| **D2, D3, D4** | Status LEDs of the three chips |

A rotatable 3D model is in the [docs](https://docs.pieeg.com/hardware/devices/pieeg-24).

## Electrodes

![PiEEG-24 electrode connections](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/13/pieeg24_electrodes.webp)

Ref goes on the left ear, Bias on the right ear. Both are shared by all three chips.

## Raspberry Pi pins

![PiEEG-24 Raspberry Pi pins](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/13/pieeg24_gpio.webp)

| Chip | Electrodes | CS | DRDY |
|---|---|---|---|
| 1 · U5 | E1–E8 | pin 24 · GPIO8 (CE0) | pin 37 · GPIO26 |
| 2 · U6 | E9–E16 | pin 35 · GPIO19 | pin 33 · GPIO13 |
| 3 · U7 | E17–E24 | pin 40 · GPIO21 | pin 29 · GPIO5 |

Shared SPI0: MOSI pin 19, MISO pin 21, SCLK pin 23. Chip 1 drives the clock of chips 2 and 3, so all 24 channels sample together.

## Suggested montage

![PiEEG-24 suggested montage](https://raw.githubusercontent.com/pieeg-club/PiEEG-docs/main/public/images/hardware/2026/13/pieeg24_montage.webp)

| Channels | Sites |
|---|---|
| 1–8 (J2) | Fp1, Fp2, C3, C4, P7, P8, O1, O2 |
| 9–16 (J3) | F7, F8, F3, F4, T7, T8, P3, P4 |
| 17–24 (J4) | Fz, Cz, Pz, Oz, FC3, FC4, CP3, CP4 |

## Datasets

Each file in [`Dataset`](Dataset) holds 15,000 samples of all 24 channels at about 249 SPS (about 60 s), in µV.

| File | Setup | Noise (rms) |
|---|---|---|
| 1. Internal Short … Around a lot of electromag noise | Inputs shorted, next to noise sources | 0.49–2.81 µV |
| 2. Internal Short … 2 m away from electromag noise | Inputs shorted, 2 m away | 0.48–0.54 µV |
| 3. Internal Short … without around electromag noise | Inputs shorted, quiet room | 0.49–0.53 µV |
| Dataset, Connected only 24 Ch, other 23 Ch in floating | One electrode on channel 24: eye blinks | — |

Eye blinks on channel 24, filtered 0.1–15 Hz with [`Dataset/Graph_SDK/eeg_ch24_filter.py`](Dataset/Graph_SDK/eeg_ch24_filter.py):

![PiEEG-24 eye blinks](Images/ch24_blinks_filtered.png)

## Documentation

- **Docs:** [docs.pieeg.com/hardware/devices/pieeg-24](https://docs.pieeg.com/hardware/devices/pieeg-24) covers setup, pinout, software, specification, troubleshooting and safety.
- **PDFs:** datasheet, mechanical drawing, pinout guide, quick start and software guide are on the [store page](https://pieeg.com/store/pieeg-24).

## Support

- Discord: [discord.gg/5Ps24p47](https://discord.gg/5Ps24p47)
- Email: [pieeg@pieeg.com](mailto:pieeg@pieeg.com)
- More PiEEG projects: [github.com/pieeg-club](https://github.com/pieeg-club)
