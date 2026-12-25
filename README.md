<div align="center">

<img src="docs/logo.svg" width="112" alt="hicast logo">

# hicast

**Mirror your Ubuntu screen to Hisense smart boards and TVs.**

A native Linux client for Hi投屏 / EShare receivers, with sound and touch control.

[![Release](https://img.shields.io/github/v/release/gaybullayevumid/hicast?style=flat-square&color=2459d8)](https://github.com/gaybullayevumid/hicast/releases/latest) [![Downloads](https://img.shields.io/github/downloads/gaybullayevumid/hicast/total?style=flat-square&color=1787c4)](https://github.com/gaybullayevumid/hicast/releases) ![Platform](https://img.shields.io/badge/platform-Ubuntu%2024.04%2B-0fb5a0?style=flat-square) [![License](https://img.shields.io/github/license/gaybullayevumid/hicast?style=flat-square&color=555)](LICENSE)

[Download](https://github.com/gaybullayevumid/hicast/releases/latest) · [Features](#features) · [Installation](#installation) · [Usage](#usage) · [Troubleshooting](hicast/README.md#troubleshooting) · [Protocol](analysis/PROTOCOL.md)

<img src="docs/banner.png" alt="Illustration: the hicast window on the left, mirroring a lesson to a smart board" width="100%">

</div>

## Features

| Feature | What it does |
|---|---|
| 🖥️ **Sharp picture** | Up to 1920×1080 at 60 fps, readable even while scrolling |
| 🔊 **Sound where you want it** | Play on the board or on the laptop, and switch without reconnecting |
| 👆 **Touch control** | Tap, swipe and drag on the board to control your computer |
| ⏸️ **Pause** | Freeze the board on your last picture and keep working privately |
| 🔎 **Finds boards by itself** | Pick a receiver from the list. No PIN needed |
| 📌 **Window or top bar** | Use the small window, or run it only from the top-bar menu |
| ⬆️ **Built-in updates** | New versions are checked with SHA-256 before they are installed |

It works with receivers that run **Hi投屏 / EShare**, the casting app on Hisense boards and TVs.

## Installation

Download the `.deb` from the [latest release](https://github.com/gaybullayevumid/hicast/releases/latest), then run this in the download folder:

```bash
sudo apt install ./hicast_*_all.deb
```

<details>
<summary><b>Install from source</b></summary>

```bash
git clone https://github.com/gaybullayevumid/hicast.git
cd hicast/hicast
./install.sh
```

To remove it, run `./install.sh --uninstall`.

</details>

## Usage

1. Connect the computer and the board to the same network.
2. Open **hicast Screen Share** from the app menu, or run `hicast`.
3. Choose your board and press **Connect**.

**Touch gestures on the board**

| Gesture | Action |
|---|---|
| Tap | Click |
| Swipe | Scroll |
| Hold, then drag | Select text or move things |
| Long press, or two-finger tap | Right click |

**From the terminal**

```bash
hicast --list                    # find boards
hicast --connect 192.168.1.2     # mirror screen and sound
hicast --connect 12345678        # use the code shown on the board
```

All options, performance numbers and fixes for common problems are in the [full guide](hicast/README.md).

## Contributing

Bug reports and pull requests are welcome. If your board is not found, [open an issue](https://github.com/gaybullayevumid/hicast/issues) with its model.

| Folder | Contents |
|---|---|
| [`hicast/`](hicast/) | The app: Python 3, GStreamer, GTK4 |
| [`analysis/`](analysis/) | The EShare protocol notes and helper scripts |

## License

[MIT](LICENSE). hicast is an unofficial project and is not affiliated with Hisense or EShare. The vendor's apps, and anything decompiled from them, are not part of this repository.
