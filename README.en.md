# lilygo — T-Embed CC1101 Plus Suite (Bruce via Launcher)

[![Board](https://img.shields.io/badge/board-LilyGO%20T--Embed%20CC1101%20Plus-blue)](https://github.com/lucafchala/t-embed-cc1101-suite/blob/main) [![Firmware](https://img.shields.io/badge/firmware-Bruce%20%28via%20bmorcelli%2FLauncher%29-green)](https://github.com/lucafchala/t-embed-cc1101-suite/blob/main) [![Mixed license](https://img.shields.io/badge/license-mixed%20%28see%20below%29-yellow)](https://github.com/lucafchala/t-embed-cc1101-suite/blob/main)

*[Ler em Português](README.md)*

## 🔗 Useful links

| Tool | Link | What it's for |
|---|---|---|
| Launcher Web Flasher (recommended) | [bmorcelli.github.io/Launcher](https://bmorcelli.github.io/Launcher/) | Flashes the Launcher straight from the browser — the flow used in this repository |
| Bruce Web Flasher | [bruce.computer/flasher](https://bruce.computer/flasher) | Installs Bruce straight from the browser, without going through the Launcher |
| Bruce Theme Builder | [bruce.computer/build_theme.html](https://bruce.computer/build_theme.html) | Builds/customizes UI themes for Bruce |
| CH9102 driver (official WCH) | [wch.cn](https://www.wch.cn/downloads/CH343SER_EXE.html) | USB-serial driver, needed on Windows if the board isn't recognized |
| CH9102 driver (LilyGO mirror) | [Xinyuan-LilyGO/CH9102_Driver](https://github.com/Xinyuan-LilyGO/CH9102_Driver) | Same driver, redistributed by LilyGO |
| esptool | [espressif/esptool](https://github.com/espressif/esptool) | Command-line flashing, an alternative to the web flashers |
| CapibaraZero Web-Flasher | [flash.capibarazero.com](https://flash.capibarazero.com/) | Installer for the alternative CapibaraZero firmware (not Bruce — out of scope for this repository, link for reference only) |

Organized SD card content collection for the **LilyGO T-Embed CC1101 Plus**
board, running official **[Bruce](https://github.com/BruceDevices/firmware)**
firmware installed through **[bmorcelli/Launcher](https://github.com/bmorcelli/Launcher)**.

This repository is a **curation and reorganization** of several public GitHub
sources — not original code. See [Provenance and licenses](#provenance-and-licenses)
before redistributing any part of it.

> **Responsible use.** I gathered these files for research and testing on my own
> infrastructure, and opened the repository at the community's request. Part of the
> content (BadUSB, Sub-GHz, NFC, Wi-Fi) is security and RF research material and can
> be misused. Use it only on equipment and networks you own or have written
> authorization to test, and follow local law. I do not support or encourage use
> against third parties. See the [Usage notice](#usage-notice).

**~56,264 files, ~1.1 GB** of IR/Sub-GHz/NFC/BadUSB/music databases, deduplicated
by content hash and organized by category — see the full breakdown in
[`sd_card_content/README.md`](sd_card_content/README.md).

## What this is

- **T-Embed CC1101 Plus**: LilyGO ESP32-S3 board with screen, rotary encoder,
built-in CC1101 Sub-GHz radio, and SD card reader — built for RF/IR/NFC
automation.
- **Bruce**: open-source firmware ([BruceDevices/firmware](https://github.com/BruceDevices/firmware),
formerly `pr3y/Bruce`) with IR, Sub-GHz, NFC, BadUSB, Wi-Fi, and more, running
on a single portable device.
- **Launcher**: instead of flashing Bruce directly via USB every time you want
to switch firmware, this repository documents the flow via
[bmorcelli/Launcher](https://github.com/bmorcelli/Launcher) — a launcher that
stays flashed permanently and installs/updates Bruce (and other firmware)
straight from its built-in OTA gallery, no cable needed after the initial
install.

> **Compatibility note**: despite the repository name, almost all content in
> `sd_card_content/` is **generic to Bruce** — it works on any board running
> the firmware (Cardputer, CYD, other LilyGO variants, etc.), not just the
> T-Embed CC1101. The only exceptions are `themes/` and some boot images,
> which may depend on each board's specific screen resolution.

## Quickstart — installing Launcher and Bruce

1. Connect the T-Embed via USB-C. If the board isn't recognized on Windows,
install the CH9102 USB-serial driver from the [official WCH page](https://www.wch.cn/downloads/CH343SER_EXE.html)
or from [LilyGO's repository](https://github.com/Xinyuan-LilyGO/CH9102_Driver).
2. Flash **Launcher** (not Bruce directly) using the [official Launcher Flasher](https://bmorcelli.github.io/Launcher/) —
always serves the latest version, no manual download needed.
3. From Launcher's menu, open the built-in OTA gallery and install **Bruce**
from there (also always the latest version).
4. Copy **all the contents** of [`sd_card_content/`](sd_card_content/README.md)
(the files, not the folder itself) to the root of a FAT32 microSD card.
5. Insert the card and power on the board — Bruce should boot with access to
the extra databases.

> ⚠️ **FAT32 vs exFAT**: Bruce/ESP32 only reads FAT32-formatted cards.
> Cards larger than 32GB usually ship factory-formatted as exFAT, which
> causes a silent mount failure (the board powers on but doesn't see the
> card). If your SD card is over 32GB, reformat it as FAT32 (on Windows,
> the default formatter refuses FAT32 above 32GB — use a tool like
> [guiformat](http://ridgecrop.co.uk/index.htm?guiformat.htm) or
> `mkfs.vfat -F 32` on Linux/macOS) before copying the content over.

> ⚠️ **If your board is the Plus variant (as documented here)**: you may hit
> a bug where the SD card fails to mount when running via Launcher. See the
> full note in [Launcher issue #411](https://github.com/bmorcelli/Launcher/issues/411)
> (**closed** — check the closing reason before assuming your version
> already has the fix) before spending time debugging a "defective" card.

> ℹ️ **Command-line flashing**: if you prefer esptool over the web flashers,
> it's documented at [espressif/esptool](https://github.com/espressif/esptool) —
> not vendored here, since the Launcher/Bruce web flashers cover the normal
> flow without needing a local install.

### First time? Start small

The full pack is about 56 thousand files and 1.1 GB: it takes a while to copy,
and most of it only helps if you own that exact device. To begin, copy just
these from `sd_card_content/`, keeping the paths, and bring the rest when you
need it:

| Copy | What for |
|---|---|
| `ir/T/TVs/` (only your brand's folder), `ir/A/ACs/`, `ir/P/Projectors/` | TV, air conditioner and projector remotes |
| `rf/W/Weather_stations/` | Seeing Sub-GHz work with a common signal |
| `nfc/Access_Control_and_Dictionaries/` | Dictionaries to read your own MIFARE cards |
| `themes/` | How Bruce looks |
| `interpreter_js_apps/` | Ready-made apps (games, utilities) |

## Repository structure

```
lilygo/
├── sd_card_content/             → content to copy to the SD card root
│   ├── esp32_serial_navigator.html → PC-side tool (Web Serial) to navigate Bruce over USB
│   ├── ir/                      → complete IR database (official + extras), by category/brand/model
│   ├── rf/                      → complete Sub-GHz database (official + extras), by category/brand/model
│   ├── universal_ir/             → companion data for the "Universal Remote" feature (not yet implemented in Bruce)
│   ├── badusb_ducky_scripts/        → official Ducky Script payloads
│   ├── badusb_extra_payloads/   → extra BadUSB payloads
│   ├── nfc/                     → NFC/RFID tags (Amiibo + community)
│   ├── themes/                  → UI themes
│   ├── interpreter_js_apps/     → apps/scripts for Bruce's JS interpreter
│   ├── wifi_portals/            → captive-portal (evil portal) templates for Bruce's Wi-Fi
│   ├── music_rtttl/             → RTTTL music files (.txt) for Bruce's audio player
│   ├── pwnagotchi/              → spam faces/names for Pwnagotchi mode's PwnGrid
│   ├── reverseshell/            → usage doc for Bruce's built-in Reverse Shell / BruceC2
│   └── ssid_list/               → SSID list for Enhanced Karma
├── Launcher/                    → bmorcelli/Launcher install guide (no vendored binary)
├── tools/                       → repository maintenance scripts (e.g. verify_pack.sh)
├── sd_card_mirror/              → mirror of the physical SD card layout (see [SD_CARD_MIRROR.md](SD_CARD_MIRROR.md), Portuguese)
├── CONTRIBUTING.md              → how to contribute + detailed per-folder provenance
├── MAINTENANCE.md               → quarterly maintenance runbook
├── PROVENANCE.csv / CREDITS.md  → per-file origin and per-source credits (generated by tools/)
├── LICENSE
├── README.md / README.en.md
```

> Firmware (Launcher/Bruce), drivers, esptool, development libraries, and
> hardware documentation are **not vendored** in this repository — they go
> stale fast and the official source already handles that better. See the
> links in the [Quickstart](#quickstart--installing-launcher-and-bruce)
> section above.

Each main folder has its own `README.md` with details, file counts, and
provenance: [`sd_card_content/README.md`](sd_card_content/README.md).

## Provenance and licenses

This repository **aggregates content from multiple third-party GitHub
repositories**, each under its own license. No single license covers the
whole set. Before redistributing, using commercially, or submitting upstream
PRs, check the original license of each source — the full per-folder
provenance table is in [`CONTRIBUTING.md`](CONTRIBUTING.md#detailed-provenance-by-folder)
and repeated in each subfolder's README.

Main sources summary:

| Component                       | Source                                                                            | Original license                                                                              |
| -------------------------------- | ----------------------------------------------------------------------------------| ------------------------------------------------------------------------------------------------ |
| Bruce firmware                   | [BruceDevices/firmware](https://github.com/BruceDevices/firmware)                 | AGPL-3.0                                                                                        |
| Launcher                         | [bmorcelli/Launcher](https://github.com/bmorcelli/Launcher)                       | See repository                                                                                   |
| Extra Sub-GHz/IR/NFC/BadUSB banks| Multiple repositories from the Flipper Zero / Bruce community                     | Varies — see [CONTRIBUTING.md](CONTRIBUTING.md)                                                  |
| Board hardware documentation     | [Xinyuan-LilyGO/T-Embed-CC1101](https://github.com/Xinyuan-LilyGO/T-Embed-CC1101) | See original repository                                                                          |

This README and the documentation files (`*.md`) in this repository may be
freely used; aggregated third-party content follows its original licenses.

## Usage notice

Several items here — BadUSB payloads, vehicle/gate Sub-GHz banks, bruteforce
wordlists, the Reverse Shell/BruceC2 (`reverseshell/`), and the Enhanced
Karma SSID list (`ssid_list/`) — are offensive security/RF research tools.
Use is the operator's responsibility: check local legislation on cloning
third-party RF/NFC signals, using BadUSB devices, and remote code
execution before using any of these banks outside a controlled or
authorized environment. Details for each in
[`sd_card_content/README.en.md`](sd_card_content/README.en.md#usage-warning).

## Credits

This repository wouldn't exist without the work of dozens of
developers and open-source communities. The full folder-by-folder
provenance table (with each source's license) lives in
[CONTRIBUTING.md](CONTRIBUTING.md#detailed-provenance-by-folder) — this
section is the summary with a name/credit for each author.

**Firmware and base tools**

- **[BruceDevices/firmware](https://github.com/BruceDevices/firmware)**
  (formerly `pr3y/Bruce`) — the firmware itself, the foundation
  everything else in this repository is built on.
- **[bmorcelli/Launcher](https://github.com/bmorcelli/Launcher)** — the
  OTA launcher used in the installation flow recommended here.
- **[LilyGO](https://github.com/Xinyuan-LilyGO)** — maker of the
  T-Embed CC1101 Plus board; hardware documentation and the
  redistributed USB-serial driver.
- **[espressif/esptool](https://github.com/espressif/esptool)** —
  command-line flashing tool.
- **WCH** — the CH9102 USB-serial driver, official from the chip
  manufacturer.

**Databases and curated content** (by source user/organization,
alphabetical order — see CONTRIBUTING.md for the full per-folder
attribution and each source's license):

[AmiiboDB](https://github.com/AmiiboDB) ·
[anonimoKali](https://github.com/anonimoKali) ·
[badgib](https://github.com/badgib) ·
[Batcherss](https://github.com/Batcherss) ·
[Borys-esp](https://github.com/Borys-esp) ·
[DRA6N](https://github.com/DRA6N) ·
[flipperdevices](https://github.com/flipperdevices) ·
[I-Am-Jakoby](https://github.com/I-Am-Jakoby) ·
[Jiggyv3](https://github.com/Jiggyv3) ·
[koua29](https://github.com/koua29) ·
[LNRC](https://github.com/LNRC) ·
[Lucaslhm](https://github.com/Lucaslhm) ·
[magikh0e](https://github.com/magikh0e) ·
[michauMiau](https://github.com/michauMiau) ·
[niltefa](https://github.com/niltefa) ·
[nortakales](https://github.com/nortakales) ·
[OnChainTemplars](https://github.com/OnChainTemplars) ·
[pfefferle](https://github.com/pfefferle) ·
[Robbbbbbbbb](https://github.com/Robbbbbbbbb) ·
[sasiplavnik](https://github.com/sasiplavnik) ·
[sealldeveloper](https://github.com/sealldeveloper) ·
[Senape3000](https://github.com/Senape3000) ·
[sloth632](https://github.com/sloth632) ·
[Starvinci](https://github.com/Starvinci) ·
[ssstee](https://github.com/ssstee) ·
[UberGuidoZ](https://github.com/UberGuidoZ) ·
[V0lk3n](https://github.com/V0lk3n) ·
[wendells01](https://github.com/wendells01) ·
[Zero-Sploit](https://github.com/Zero-Sploit)

In addition: contributor **"sark"**, author of three universal IR
remote-control collections — original source not identified despite a
dedicated search (folder names were only standardized in this
curation; see the note in CONTRIBUTING.md).

**Curation, documentation, and technical verification**

This repository's organization, hash-based deduplication,
documentation (security/legal warnings, link fixes, file counts), and
technical verification (reading Bruce's own source code to map BadUSB
compatibility, checking claims against primary sources, auditing FAT32
filename collisions) were done with AI assistance (Claude, by
Anthropic), under the human maintainer's
([lucafchala](https://github.com/lucafchala)) supervision and final
decision at every step — no inclusion, removal, or classification of
sensitive content was automatic or unreviewed.
* [bollgio / BruceIRF](https://github.com/bollgio/BruceIRF) -- ESP32 Bruce fork adding UniversalIR/UniversalRF modules (AGPL-3.0); source of this repo's 'Universal*' IR leftover folders

## Contributing

See [`CONTRIBUTING.md`](CONTRIBUTING.md) for how to propose additions to the
databases, report duplicates that weren't removed, or suggest new sources.

## License

See [`LICENSE`](LICENSE) — covers only this repository's documentation and
organization files. Aggregated third-party content keeps its original
licenses (full table in [CONTRIBUTING.md](CONTRIBUTING.md)).
