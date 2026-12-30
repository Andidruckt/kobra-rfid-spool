## ACE-Funktion

Die ACE-Funktion kann in den Einstellungen aktiviert und angepasst werden.

Verfügbare Einstellungen:

- Aktivieren / Deaktivieren
- Abfrageintervall
- Klipper-Objekt
- Feldname
- Wert für externe Spule

Standardmäßig wird das Klipper-Objekt `filament_hub` mit dem Feld `ext_spool` abgefragt.

Die Abfrage erfolgt über `printer/objects/query`.

Eine Spule wird nur dann an Moonraker übermittelt, wenn kein Druck läuft, der ACE-Status bekannt ist und die Bedingungen für die externe Spule erfüllt sind.

- `ext_spool = 1`: ACE aus, externe Spule aktiv
- `ext_spool = 0`: ACE aktiv

Bei aktivem ACE kann nicht von der externen Spule gedruckt werden, da der PTFE-Schlauch gemeinsam genutzt wird.


[Home](../../README.md)
