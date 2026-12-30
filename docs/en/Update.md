🇩🇪 [Deutsch](../de/Update_2.md) | 🇬🇧 English

Later firmware updates are performed via the ESP32's built-in update page:

<p align="center">
<img src="../images/Updatee.jpeg">
</p>

1. Open `http://<esp-ip>/update` or click the Firmware Update link on the main page.
2. Select the file `kobra_rfid_spool.ino.bin`.
3. Upload the firmware and reboot the ESP32.

**Important:** For regular updates, use **only** the `.ino.bin` file. Do not upload `bootloader`, `partitions`, or `merged` files.

[Home](./README.en.md)
