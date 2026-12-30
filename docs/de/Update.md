Spätere Firmware-Updates erfolgen über die integrierte Update-Seite des ESP32:

<p align="center">
<img src="../images/Update.png">
</p>

1. Öffne `http://<esp-ip>/update` oder auf der Haupseite den Firmware-Update Link drücken.
2. Wähle die Datei `kobra_rfid_spool.ino.bin`.
3. Lade die Firmware hoch und starte den ESP32 neu.



**Wichtig:** Für normale Updates ausschließlich die Datei `.ino.bin` verwenden. Nicht die Dateien `bootloader`, `partitions` oder `merged` hochladen.

[Home](../../README.md)