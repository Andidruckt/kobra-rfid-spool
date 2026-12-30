# Kobra RFID Spool – ESP32 + PN532 für Spoolman / Moonraker

🇩🇪 [English version](./docs/en/README.en.md)


Dazu braucht man einen ESP32 mit PN532-NFC-Leser. dieser liest den RFID-Tag einer Spule aus und sucht die passende Spule in **Spoolman** und aktiviert sie in **Moonraker**. Der Filamentverbrauch wird dadurch auf der richtigen Spule verbucht.

Entwickelt für einen **Anycubic Kobra S1** mit **Rinkhals / Klipper / Moonraker / Fluidd** und **Spoolman 0.27.1**.

## Hintergrund und Entstehung des Projekts

Die Idee zu diesem Projekt entstand durch einen Wechsel von einem Anycubic Mega zu einem neuen Drucker, dem Anycubic Kobra S1.

Schon bei meinem alten Anycubic Mega habe ich meine Filamentrollen in Müslibehältern gelagert. Beim neuen Drucker drucke ich häufig von der externen Filamentzuführung (Bypass).

**Externe Filamentbox**

<p align="center">
<img src="docs/images/20-musli.jpg" width="45%">
<img src="docs/images/muesli.jpg" width="45%">
</p>


Ich wollte deshalb eine automatische Filamenterkennung mit Hilfe der KI entwickeln.

Meine Voraussetzungen waren dabei:
- Die Lösung sollte kostengünstig sein. (unter10 €)
- Die Installation und Bedienung sollten möglichst einfach sein.
- Es sollte keine zusätzliche Software auf einem weiteren Rechner oder Server notwendig sein. Spoolman war bereits auf meinem NAS installiert.
- Die Verbindung zum Drucker sollte möglichst einfach über einen ESP32 am USB-Anschluss des Druckers erfolgen.

Ein weiteres Problem kannte ich bereits aus der Praxis: Ich hatte gelegentlich das falsche Filament im Slicer hinterlegt oder wollte kurzfristig mit einer anderen Farbe drucken. Dadurch stimmten die verbrauchten Filamentmengen in Spoolman nicht mehr mit den tatsächlichen Spulen überein.


Deshalb habe ich RFID-Chips auf meine Filamentrollen mit Tesafilm geklebt um ihn öfters zu benutzen. Der ESP32 liest den Chip aus und ordnet die Spule automatisch dem passenden Eintrag in Spoolman zu.


Für die Lagerung der Spulen in den Müslibehältern habe ich zusätzlich eine eigene Spulenhalterung konstruiert und gedruckt.

<p align="center">
<img src="docs/images/rfid-spool-tags.jpg" width="45%">
<img src="docs/images/muesli1.jpg" width="45%">
</p>



**STL Dateien folgen:**
[STL Dateien](./docs/de/STL.md)
- STL Datei vom RFID chip Halter [RFID Chip](/stl/RFID_Chip.stl)
- 3mf Datei vom Spulen Halter für Yashe Dosen 4 Liter [RFID Yashe](/stl/Yashe.3mf)

## Getestete Umgebung

Das Projekt wurde mit folgender Kombination getestet:

- Drucker: Anycubic Kobra S1
- Drucker-Firmware: `V-2.7.0.9`
- Rinkhals: `20261203_01`
- Klipper / Moonraker / Fluidd
- Spoolman: `0.27.1`
- ESP32 Dev Module
- PN532 NFC-Leser
- NTAG-215

Andere Drucker oder Systeme könnten ebenfalls funktionieren, sofern sie eine kompatible Moonraker-API bereitstellen. Dies wurde jedoch nicht getestet.

Ein Video wo das Filament von weiß auf schwarz wechselt

Man beachte den weißen RFID Clip wie er  beim Leser vorbei kommt und in mittleren Tablet die Spule von weiß auf schwarz ändert.


<video width="100%" controls>
  <source src="docs/images/Video1.mp4" type="video/mp4">
  Dein Browser unterstützt dieses Video nicht.
</video>


## Funktionen

- Automatische RFID-Tag-Erkennung nach Ankunft des Tags.
- Einstellbare Zeiten für „Abwesend“ und „Gleichen Tag erneut prüfen“.
- Weboberfläche mit Anzeige der aktiven Spule:
  - Füllstand in Prozent
  - Restmenge in Gramm und Metern
  - SKU
  - Tag-UIDs
  - Hervorhebung der aktuell erkannten UID
- WLAN-Einrichtung über den Hotspot `Spulen-RFID-Setup` unter `192.168.4.1`.
- Kommunikation mit Moonraker; Spoolman wird über den Moonraker-Proxy angesprochen oder optional direkt über eine eingetragene Spoolman-IP und Port.
- Zuweisung einer Tag-UID zu einer Spoolman-Spule über das native Feld `tags`.
- Schreiben von RFID-Tags im **Anycubic-ACE-RFID-Format**.
- Lesen und Erkennen verschiedener RFID-Tag-Formate, auch von bereits beschriebenen OpenSpool-Tags.
- Die Erkennungsfunktion dient auch dazu, bei neu gekauften Filamentrollen festzustellen, welches RFID-Chip- beziehungsweise Datenformat verwendet wird.
- Tag-Lese-Seite unter `/tag`: zeigt den Speicherinhalt, das erkannte Format und den Schreibschutz.
- ACE-Funktion: Spulenwechsel nur, wenn kein Druck läuft und der ACE-/Externspulen-Status passt.
- Firmware-Updates über die integrierte Update-Seite unter `/update`.


**Hinweis zu OpenSpool:** Das Schreiben von RFID-Tags im OpenSpool-Format ist nicht Bestandteil dieser Version. Die Erkennung und Anzeige bereits vorhandener OpenSpool-Tags bleibt erhalten.

## Screenshots

### Hauptansicht


<p align="center">
<img src="docs/images/01-main-print-running.png" width="45%">
<img src="docs/images/02-main-ace-active.png" width="45%">
</p>

<p align="center">
<img src="docs/images/03-main-printer-off.png" width="45%">
<img src="docs/images/04-settings.png" width="45%">
</p>


[RFID-Tag schreiben und lesen](./docs/de/RFID-schreiben.md)

## Hardware

- ESP32-Board (ESP32 Dev Module)
- PN532-NFC-Modul im Software-SPI-Modus
- RGB-Status-LED (optional)
- NTAG213 / NTAG215 / NTAG216
- MIFARE Classic: nur UID-Erkennung

### Anschlussbelegung


Alles am ESP32 und PN532 **ohne Strom** (USB abgezogen) verkabeln. Am PN532 den Modus-Schalter bzw. die Jumper auf **SPI** stellen (die richtige Stellung steht als Tabelle auf der Platine oder im Datenblatt deines Moduls; bei vielen Modulen sind es zwei Schalter). Die Software nutzt „Software-SPI“, daher sind diese Pins frei gewählt:

|   |   |   |
|---|---|---|
|PN532|ESP32|Kabelfarbe im Bild|
|SCK|GPIO 25|orange|
|MISO|GPIO 26|grün|
|MOSI|GPIO 27|blau|
|SS / CS|GPIO 14|violett|
|RST|GPIO 13|rot|
|VCC|3V3|orange|
|GND|GND|schwarz|

<p align="center">
<img src="docs/images/pin.png" width="80%">
</p>


## Installation

### Erstinstallation

1. Öffne das [ESPBoards Online Flash Tool](https://www.espboards.dev/tools/program/).
2. Verbinde den ESP32 über USB mit deinem Computer.
3. Wähle die Firmware-Datei aus dem Ordner `firmware/first_installation/`.
4. Folge den Anweisungen des Online-Flash-Tools.

Wenn noch keine Konfiguration gespeichert ist, startet der ESP32 anschließend seinen WLAN-Setup-Hotspot.
### Ersteinrichtung

1. Verbinde dich mit dem WLAN-Hotspot **`Spulen-RFID-Setup`**.
2. Öffne im Browser `http://192.168.4.1`.
3. Trage WLAN-Name und Passwort sowie die IP-Adresse des Druckers (Moonraker) ein. Optional kannst du auch die IP-Adresse und den Port von Spoolman eintragen.
4. Speichere die Einstellungen.
5. Öffne anschließend die IP-Adresse des ESP32 im Browser. Die Statuskacheln zeigen, ob Moonraker und Spoolman erreichbar sind.
6. In Spoolman sollte jede Spule ihre Tag-UID im nativen Feld `tags` haben. Alternativ kannst du den Tag über die Weboberfläche zuweisen.

### Firmware-Updates

[Firmware-Updates](./docs/de/Update.md)


## 1.Anycubic ACE-RFID und Spoolman

[Anycubic ACE-RFID und Spoolman](./docs/de/ACE.md)


## 2. Erkennung im Anycubic Next Slicer

[Erkennung im Anycubic Next Slicer](./docs/de/Next.md)


## 3.ACE-Funktion

[ACE-Funktion](./docs/de/Funktion.md)


## 4.RFID-Tag-Formate

[RFID-Tag-Formate](./docs/de/RFID.md)



## Einschränkungen und Sicherheit



- Die Weboberfläche und administrative Funktionen wie `/update`, `/config` und `/assign` besitzen keine Authentifizierung. Verwende das Gerät deshalb nur in vertrauenswürdigen Netzwerken.
- Die Kommunikation erfolgt über unverschlüsseltes HTTP.
- MIFARE-Classic-Tags werden nur über ihre UID erkannt.
- Die Zuordnung im echten Anycubic-Slicer ist von den entsprechenden Rinkhals- und Moonraker-Einstellungen abhängig.
- Das Anycubic-Tag-Layout wurde nicht gegen sämtliche Original-Anycubic-Tags verifiziert.
- Andere Druckermodelle und Firmware-Versionen wurden nicht getestet.

Die Screenshots zeigen erfundene Beispieldaten.


## Danksagung

Vielen Dank an die Entwickler und Community-Mitglieder, deren Arbeit und Dokumentationen bei diesem Projekt geholfen haben:

- [DnG-Crafts / ACE-RFID](https://github.com/DnG-Crafts/ACE-RFID) – Informationen zum Anycubic ACE-RFID-Tag-Layout.
- [Rinkhals – Spoolman Support](https://rinkhals-community.github.io/Rinkhals/guides/spoolman-support/) – Anleitung zur Spoolman-Integration und zu eigenen RFID-Tags.
- [Drucktipps3D-Forum – Anycubic ACE RFID und Fremdfilamente](https://forum.drucktipps3d.de/forum/thread/49001-anycubic-ace-rfid-und-fremdelemente/) – Hintergrundinformationen zur Erkennung von Fremdfilamenten.
- [Datei zur Anycubic-RFID-Zuordnung](https://forum.drucktipps3d.de/file-download/170525/) – ergänzende Informationen zur Seriennummernzuordnung.
- [Spoolman](https://github.com/Donkie/Spoolman) – Verwaltung der Filamentrollen.
- [Moonraker](https://github.com/Arksine/moonraker) – API und Kommunikation mit Klipper.
- Rinkhals, Adafruit PN532 und ArduinoJson.



## Lizenz



MIT – siehe [LICENSE](LICENSE).

