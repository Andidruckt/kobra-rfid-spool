## RFID-Tag-Formate
### Anycubic ACE-RFID


Das Anycubic-Format verwendet ein NTAG213-Layout mit 4-Byte-Seiten in Little-Endian-Reihenfolge.

Wichtige Speicherbereiche:

- Header `7B 00 65 00` auf Seite 4
- SKU: Seiten 5–8
- Marke: Seiten 10–13
- Typ: Seiten 15–18
- Farbe: Seite 20 (A, B, G, R)
- Extruder-Minimum/-Maximum: Seite 24
- Bett-Minimum/-Maximum: Seite 29
- Durchmesser/Länge: Seite 30

Der Typ sollte dem Slicer-Profilnamen entsprechen, beispielsweise `PLA 13` (Typ plus Spulen-ID).

### Erkennung anderer Formate

Die Firmware kann auch bereits beschriebene Tags anderer unterstützter Formate erkennen und anzeigen.

Dazu gehört beispielsweise das OpenSpool-Format mit einem NDEF-MIME-Record `application/json`.


Die Erkennung dient dazu, den vorhandenen Chip und dessen Datenformat zu identifizieren. Eine neue Beschreibung im OpenSpool-Format ist mit dieser Version nicht vorgesehen.

[Home](../../README.md)
