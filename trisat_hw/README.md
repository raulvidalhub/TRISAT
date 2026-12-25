# TRISAT Hardware Bridges & Receivers (`trisat_hw`)

This directory houses the hardware firmware, drivers, and local telemetry bridges for physical GNSS receivers supported by the **TRISAT** multiplatform suite (iOS, macOS, Android).

---

## 📁 Directory Structure

```text
trisat_hw/
├── esp32/
│   ├── esp32_hybrid_bridge/       # Arduino firmware: BLE Nordic UART + WiFi UDP :9090
│   │   └── esp32_hybrid_bridge.ino
│   └── esp32_sniffer/             # Hardware UART/SPI logic analyzer & baud detector
│       └── esp32_sniffer.ino
│
├── zed_f9p/                       # SparkFun u-blox ZED-F9P High-Precision GNSS
│   ├── f9p_bridge.py              # USB-CDC daemon (/dev/cu.usbmodem*) to UDP :9090
│   └── f9p_factory_reset.py       # Configuration restore and persistent Flash optimizer
│
└── sxblue/                        # Geneq SXblue Sub-Meter Survey Receiver
    ├── sxblue_reader.py           # USB FTDI reader daemon to UDP 127.0.0.1:9090
    ├── sxblue_config.py           # EEPROM programmer for Galileo I/NAV ($JBIN)
    ├── run_bridge.sh              # Elevated launcher script for macOS
    └── PDFs/ & SDK/               # Original Geneq manuals and manufacturer SDK
```

---

## 1. ESP32 Hybrid Telemetry Bridge (`trisat_hw/esp32/esp32_hybrid_bridge`)

The **ESP32 Hybrid Bridge** is the recommended wireless adapter for portable field testing with an iPhone or iPad. It reads NMEA, binary Galileo E1 `UBX-RXM-SFRBX` (OSNMA), and Galileo `UBX-RXM-RAWX` (pseudoranges) from the u-blox ZED-F9P over **hardware SPI at 2 MHz** and bridges them across Wi-Fi UDP and Bluetooth Low Energy.

### Hardware Specifications & Verified SPI Pinout:
* **Microcontroller:** LOLIN32 / ESP32-D0WDQ6 DevKit (with CH340 or CP2102 USB-UART).
* **GNSS Receiver:** SparkFun GPS-RTK-SMA (u-blox ZED-F9P, `FWVER=HPG 1.51` / `1.13+`) with **`D_SEL` closed (SPI mode)**.
* **Physical SPI Wiring (photo-verified):**

| Wire Color | ESP32 Pin | SparkFun ZED-F9P Pin | Signal / Role |
| :--- | :--- | :--- | :--- |
| **Black** | `GND` | `GND` | Common ground |
| **Red** | `3V` | `3V3` | 3.3 V power from ESP32 |
| **Green** | **`GPIO 33`** | `CS` | SPI Chip Select (active LOW) |
| **Orange** | **`GPIO 23`** | `RX / MOSI` | SPI Master Out → u-blox In |
| **White / Grey** | **`GPIO 19`** | `TX / MISO` | u-blox Out → SPI Master In |
| **Pink** | **`GPIO 18`** | `SCK` | SPI Clock (`2 MHz`, Mode 0) |

* **On-Boot Receiver Configuration:** Sends `UBX-CFG-VALSET` (RAM layer) and 3-byte `UBX-CFG-MSG` over SPI to enable `UBX + NMEA` output, standard NMEA (`GGA`, `GSA`, `GSV`, `RMC`, `GST`), `UBX-RXM-SFRBX`, and `UBX-RXM-RAWX` at 1 Hz on the SPI port.

### Transmission Protocols:
1. **Wi-Fi SoftAP & UDP (`:9090`) — Recommended for Live OSNMA + Authenticated Position:**
   * SSID: `TRISAT-GNSS` | Password: `trisat4ever` (up to 4 concurrent clients by default).
   * **Unicast Registration (`TRISAT_PING`):** Listens for `"TRISAT_PING"` packets from iOS/iPadOS/macOS clients on `192.168.4.1:9090` and streams unicast UDP to up to 4 registered clients (avoiding iOS Wi-Fi power-save broadcast drops and duplicate reception). Falls back to subnet broadcast (`192.168.4.255:9090`) when no unicast client is registered.
   * Streams all raw NMEA sentences, every Galileo E1 I/NAV page (`$GALINAV`, word type from bits `29..24`, `sigId 0/1` only), and Galileo-only `UBX-RXM-RAWX` epochs (`$PTRSRAWX,<hex>*CS`, capped at 22 measurements / 11 dual-frequency SVs so every UDP datagram stays ≤ 1454 B without IP fragmentation).
2. **Bluetooth Low Energy (Nordic UART Service - NUS):**
   * Service UUID: `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`
   * RX Char UUID: `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`
   * TX Char UUID: `6E400003-B5A3-F393-E0A9-E50E24DCCA9E`
   * Advertises as: `TRISAT-GNSS-BLE` (supports both Arduino-ESP32 `4.x` `BLEStream` and `2.x`/`3.x` `BLEDevice`).
   * **Paced Galileo I/NAV Delivery:** Transmits **1 `$GALINAV` frame every 1200 ms** over BLE with 4 ms inter-chunk pacing to prevent iOS CoreBluetooth queue saturation (no `$PTRSRAWX` over BLE).
   * **Filtered NMEA Stream:** Forwards essential `$GNGGA`, `$GNRMC`, `$GAGSV`, and `$GPGSV` sentences over BLE.
3. **USB Serial Monitor (`115200 bps`):**
   * Live NMEA echo, `[GALILEO I/NAV]` / `[GALILEO RAWX]` summaries, `[UDP]` client registration logs, and a 5-second `[STAT]` diagnostic heartbeat (`SPI rx`, NMEA/UBX/I/NAV/RAWX counts, UDP/BLE clients).

### Flashing Instructions (Arduino IDE / `arduino-cli`):
1. Install the **ESP32 Board Package** (`esp32 by Espressif Systems`, verified on `4.0.0`) and the **CH340** USB-UART driver on Windows if needed (`VID 1A86 / PID 7523`).
2. Open [`esp32_hybrid_bridge/esp32_hybrid_bridge.ino`](esp32_hybrid_bridge/esp32_hybrid_bridge.ino).
3. Select Board: **ESP32 Dev Module**.
4. Set **Tools → Partition Scheme → `Huge APP (3MB No OTA/1MB SPIFFS)`** *(required because Wi-Fi + BLE exceed the default 1.3 MB app partition)*.
5. Set **Tools → Upload Speed → `115200`** *(recommended on CH340 boards; `921600` can drop stub sync on CH340)*.
6. Select Port: `COM*` (Windows) or `/dev/cu.usbserial-*` / `/dev/cu.wchusbserial*` (macOS) and upload.

CLI equivalent:
```bash
arduino-cli compile --fqbn esp32:esp32:esp32:PartitionScheme=huge_app trisat_hw/esp32/esp32_hybrid_bridge
arduino-cli upload  --fqbn esp32:esp32:esp32:PartitionScheme=huge_app,UploadSpeed=115200 --port COM4 trisat_hw/esp32/esp32_hybrid_bridge
```

---

## 2. u-blox ZED-F9P Direct USB (`trisat_hw/zed_f9p`)

Used for direct USB-C connection between the SparkFun ZED-F9P board and a Mac or Linux laptop.

* **Hardware:** SparkFun GPS-RTK-SMA board connected directly via USB-C (`/dev/cu.usbmodem*`).
* **Run Telemetry Daemon:**
  ```bash
  python3 trisat_hw/zed_f9p/f9p_bridge.py
  ```
  Requests NMEA GSV, GGA, RMC, GSA, GST, and `UBX-RXM-SFRBX` output on the connected USB port. The bridge forwards complete NMEA sentences and checksum-validated UBX packets to UDP port `9090` on localhost and the local network. Each UBX datagram starts with `RAW:`.

* **Optional Galileo I/NAV relay:** Add `--emit-galinav` alongside `--port` and `--baud` for text-only consumers. Each nominal SFRBX v2 pair that passes CRC-24Q adds one UDP sentence. E1-B uses `$GALINAV,<svid>,<word_type>,<hex>*<checksum>` and E5b-I uses `$GALE5,GAL_E5B,<svid>,<word_type>,<hex>*<checksum>`. The 64 hex digits preserve all eight little-endian SFRBX words including padding. CRC checks transmission integrity only. The original `RAW:` stream remains available. Leave the option off for receivers already decoding binary frames to avoid duplicate ingestion. Tested with recorded or constructed input only.

* **Test without a receiver:**
  ```bash
  python3 -m unittest discover -s trisat_hw/zed_f9p/tests -v
  ```
  Tests include nominal E1-B page pairs from Annex A.6.3 and a published E5b-I example, wrapped in UBX for transport testing. [Galileo OSNMA Receiver Guidelines](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Galileo-OSNMA-RX-Guidelines_in_force.pdf) · [NovAtel E5b-I example](https://docs.novatel.com/OEM7/Content/Logs/GALINAVRAWDATA.htm)

* **Receiver follow-up:** With the receiver in open sky, run the bridge with `--emit-galinav`. Save the binary `RXM-SFRBX` stream and UDP datagrams from the same interval. Record the module variant and firmware, then compare SVID, signal ID and word type between the binary capture and the decoded output.

* **Factory Restore:**
  ```bash
  python3 trisat_hw/zed_f9p/f9p_factory_reset.py
  ```
  Restores default 38400 bps u-blox settings if communication is ever lost.

### Offline OSNMA verification for ZED-F9P

The F9P replay uses the same OSNMAlib verifier as the [Septentrio SBF viewer](../trisat_sdr/README.md#optional-offline-osnma-verification). It checks the UBX checksum and Galileo CRC, then passes complete E1-B pages to the verifier for DSM-KROOT, TESLA and navigation-tag verification. Each reported count is for a tag and its target SVID. A failed tag is a cryptographic mismatch. An empty count can also mean that the capture lacked enough OSNMA material to verify tags. The result describes the recorded navigation data.

Set up OSNMAlib using the [SBF replay instructions](../trisat_sdr/README.md), then run from the repository root:

```bash
python -m trisat_hw.zed_f9p.osnma_replay capture.jsonl --merkle-tree merkle.xml --public-key public.xml
```

The capture contains one JSON object per line. Each object has an integer `galileo_week`, an integer `tow_s` for the first transmitted symbol of the even E1-B page, and `ubx_hex` for the full `RXM-SFRBX` packet, including its sync bytes and checksum. For UDP captures, remove the four-byte `RAW:` prefix before hex encoding. Order the rows by GST. Satellites can share a timestamp. Identical copies at one epoch count once. Conflicting copies cause the replay to stop.

`RXM-SFRBX` and `$GALINAV` carry no page timestamp. Supply the page GST from a timing source that can correlate the capture with the transmission epoch. The replay assumes those times and the supplied Merkle tree and public key XML files are trusted. Use authenticated material appropriate to the capture date. This offline tool does not establish independent clock synchronisation or live replay protection.

#### Reproduce the hardware-free validation

Download [Annex B from the European GNSS Service Centre](https://www.gsc-europa.eu/sites/default/files/sites/all/files/Test_vectors.zip) and set `TRISAT_OSNMA_ANNEX_B` to the ZIP path. Run `python -m unittest discover -s trisat_hw/zed_f9p/tests -v`. The optional tests use configurations 1 and 2 with their matching test keys. They use the official transmission time and wrap each original page in a constructed UBX packet.

| Input | Verified tags | Failed tags |
| --- | ---: | ---: |
| Configuration 1 | 12,418 | 0 |
| Configuration 2 | 11,325 | 0 |
| Configuration 1 with all 40 OSNMA bits erased | 0 | 0 |
| Configuration 1 with altered WT1–4 navigation bits | 1,054 | 11,364 |

Both altered controls recalculate the Galileo CRC and UBX checksum. The remaining verified tags in the last row cover data unaffected by the changed bits.

With the physical receiver, capture `RXM-SFRBX` in open sky and establish a way to correlate every E1-B page with GST using a separate time reference. Record the firmware and timing setup. Check for missing pages, duplicates and subframe alignment before replaying with the operational keys. Confirm that tags verify after the corresponding TESLA keys arrive.

---

## 3. Geneq SXblue Sub-Meter Receiver (`trisat_hw/sxblue`)

Used for professional GIS receivers featuring custom FTDI USB chips (`VID: 0x0403, PID: 0xb5a0`).

* **One-Time EEPROM Configuration:**
  ```bash
  sudo python3 trisat_hw/sxblue/sxblue_config.py
  ```
  Programs the SXblue EEPROM to output `$JBIN,94` and `$JBIN,95` Galileo navigation pages.

* **Run Daemon:**
  ```bash
  sudo ./trisat_hw/sxblue/run_bridge.sh
  # or:
  sudo python3 trisat_hw/sxblue/sxblue_reader.py
  ```
  Reads raw FTDI packets and broadcasts NMEA sentences to `127.0.0.1:9090`.
