# Kobra RFID Spool – ESP32 + PN532 for Spoolman / Moonraker


🇩🇪 [Deutsch (README)](../../README.md)

This project uses an ESP32 with a PN532 NFC reader. It reads a spool's RFID tag, selects the matching spool in **Spoolman**, and activates it in **Moonraker**. Filament usage is therefore recorded on the right spool.

Built for an **Anycubic Kobra S1** running **Rinkhals / Klipper / Moonraker / Fluidd** and **Spoolman 0.27.1**.

## Background and Project Origin

The idea for this project came from switching from an Anycubic Mega to a new printer, the Anycubic Kobra S1.

Even with my old Anycubic Mega, I stored my filament spools in cereal containers. With the new printer, I often print from the external filament feed (bypass).

**External Fi<p align="center">
<img src="../images/20-musli.jpg" width="45%">
<img src="../images/muesli.jpg" width="45%">
</p>lament Box**



I originally wanted to build automatic filament detection with AI.

My requirements were:
- The solution should be inexpensive.
- Installation and operation should be as simple as possible.
- No extra software on another PC or server should be required. Spoolman was already running on my NAS.
- Connection to the printer should be as simple as possible via an ESP32 on the printer's USB port.

I also knew another practical issue: occasionally I had the wrong filament selected in the slicer or wanted to print in a different color on short notice. As a result, the filament amounts consumed in Spoolman no longer matched the actual spools.

So I attached RFID chips to my filament spools with tape. The ESP32 reads the chip and automatically maps the spool to the matching entry in Spoolman.

For storing the spools in the cereal containers, I also designed and printed a custom spool holder.

<p align="center">
<img src="../images/rfid-spool-tags.jpg" width="45%">
<img src="../images/muesli1.jpg" width="45%">
</p>

**STL files follow:**
[STL Files](../../stl)
- RFID chip holder STL file: [RFID Chip](../../stl/RFID_Chip.stl)
- 3MF file for the spool holder for 4L Yashe containers: [RFID Yashe](../../stl/Yashe.3mf)

## Tested Environment

The project was tested with the following combination:

- Printer: Anycubic Kobra S1
- Printer firmware: `V-2.7.0.9`
- Rinkhals: `20261203_01`
- Klipper / Moonraker / Fluidd
- Spoolman: `0.27.1`
- ESP32 Dev Module
- PN532 NFC reader
- NTAG-215

Other printers or systems may also work if they expose a compatible Moonraker API. However, this has not been tested.

A video showing the filament switching from white to black.

Notice the white RFID clip passing the reader and the spool in the center tablet changing from white to black.

<video width="100%" controls>
  <source src="../images/Video1.mp4" type="video/mp4">
  Your browser does not support this video.
</video>

## Features

- Automatic RFID tag detection when a tag arrives.
- Configurable timers for "Absent" and "Re-check same tag".
- Web UI showing the active spool:
  - Fill level in percent
  - Remaining amount in grams and meters
  - SKU
  - Tag UIDs
  - Highlighting of the currently detected UID
- Wi-Fi setup via the hotspot `Spulen-RFID-Setup` at `192.168.4.1`.
- Communication with Moonraker; Spoolman is queried via the Moonraker proxy or optionally directly via a configured Spoolman IP and port.
- Assigning a tag UID to a Spoolman spool via the native `tags` field.
- Writing RFID tags in the **Anycubic ACE RFID format**.
- Reading and detecting various RFID tag formats, including pre-written OpenSpool tags.
- Detection also helps identify which RFID chip or data format newly bought spools use.
- Tag reader page at `/tag`: shows memory contents, detected format, and write protection.
- ACE function: spool switching only when no print is running and the ACE / external spool state matches.
- Firmware updates via the built-in update page at `/update`.

**Note on OpenSpool:** Writing RFID tags in the OpenSpool format is not part of this release. Detection and display of existing OpenSpool tags remain supported.

## Screenshots

### Main View

<p align="center">
<img src="../images/01e-main-print-running.jpeg" width="45%">
<img src="../images/02e-main-ace-active.jpeg" width="45%">
</p>

<p align="center">
<img src="../images/03e-main-printer-off.jpeg" width="45%">
<img src="../images/04e-settings.png" width="45%">
</p>

[Read and Write RFID Tags](./RFID-write.md)

## Hardware

- ESP32 board (ESP32 Dev Module)
- PN532 NFC module in software SPI mode
- RGB status LED (optional)
- NTAG213 / NTAG215 / NTAG216
- MIFARE Classic: UID detection only

### Pinout

Wire everything on the ESP32 and PN532 **without power** (USB unplugged). Set the mode switch or jumpers on the PN532 to **SPI** (check the table on the board or your module's datasheet; many modules use two switches). The firmware uses "Software SPI", so these pins are freely chosen:

|   |   |   |
|---|---|---|
|PN532|ESP32|Cable color in image|
|SCK|GPIO 25|orange|
|MISO|GPIO 26|green|
|MOSI|GPIO 27|blue|
|SS / CS|GPIO 14|violet|
|RST|GPIO 13|red|
|VCC|3V3|orange|
|GND|GND|black|

<p align="center">
<img src="../images/pin.png" width="80%">
</p>

## Installation

### Initial Installation

1. Open the [ESPBoards Online Flash Tool](https://www.espboards.dev/tools/program/).
2. Connect the ESP32 to your computer via USB.
3. Select the firmware file from the `firmware/first_installation/` folder.
4. Follow the instructions of the online flash tool.

If no configuration is stored yet, the ESP32 will then start its Wi-Fi setup hotspot.

### Initial Setup

1. Connect to the Wi-Fi hotspot **`Spulen-RFID-Setup`**.
2. Open `http://192.168.4.1` in your browser.
3. Enter your Wi-Fi SSID and password as well as the printer's IP address (Moonraker). Optionally, you can also enter Spoolman's IP address and port.
4. Save the settings.
5. Then open the ESP32's IP address in your browser. The status tiles indicate whether Moonraker and Spoolman are reachable.
6. In Spoolman, each spool should have its tag UID in the native `tags` field. Alternatively, you can assign the tag via the web UI.

### Firmware Updates

[Firmware Updates](./Update.md)

## 1. Anycubic ACE-RFID and Spoolman

[Anycubic ACE-RFID and Spoolman](./ACE.md)

## 2. Detection in Anycubic Next Slicer

[Detection in Anycubic Next Slicer](./Next.md)

## 3. ACE Function

[ACE Function](./Function.md)

## 4. RFID Tag Formats

[RFID Tag Formats](./RFID.md)

## Limitations and Security

- The web UI and administrative endpoints such as `/update`, `/config`, and `/assign` have no authentication. Only use the device on trusted networks.
- Communication uses unencrypted HTTP.
- MIFARE Classic tags are detected by UID only.
- Mapping in the real Anycubic slicer depends on the corresponding Rinkhals and Moonraker settings.
- The Anycubic tag layout has not been verified against all original Anycubic tags.
- Other printer models and firmware versions have not been tested.

Screenshots show fabricated sample data.

## Acknowledgments

Thanks to the developers and community members whose work and documentation helped with this project:

- [DnG-Crafts / ACE-RFID](https://github.com/DnG-Crafts/ACE-RFID) – Information on the Anycubic ACE-RFID tag layout.
- [Rinkhals – Spoolman Support](https://rinkhals-community.github.io/Rinkhals/guides/spoolman-support/) – Guide to Spoolman integration and custom RFID tags.
- [Drucktipps3D Forum – Anycubic ACE RFID and Third-Party Filaments](https://forum.drucktipps3d.de/forum/thread/49001-anycubic-ace-rfid-und-fremdelemente/) – Background info on third-party filament detection.
- [Anycubic RFID Mapping File](https://forum.drucktipps3d.de/file-download/170525/) – Additional information on serial number mapping.
- [Spoolman](https://github.com/Donkie/Spoolman) – Filament spool management.
- [Moonraker](https://github.com/Arksine/moonraker) – API and communication with Klipper.
- Rinkhals, Adafruit PN532, and ArduinoJson.

## License

MIT – see [LICENSE](../../LICENSE).