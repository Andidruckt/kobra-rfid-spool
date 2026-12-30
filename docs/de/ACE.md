
## Anycubic ACE-RFID und Spoolman



Damit der Anycubic Next Slicer beziehungsweise das ACE-System die beschriebenen RFID-Tags richtig zuordnen kann, sind zusätzliche Einstellungen in Rinkhals und Moonraker notwendig.

Die Grundlage dafür ist die Anleitung von Rinkhals:

[Rinkhals – Spoolman Support und eigene RFID-Tags](https://rinkhals-community.github.io/Rinkhals/guides/spoolman-support/)

### 1. Einstellungen in moonraker.custom.conf

Für die Zuordnung der Herstellerkürzel wird der Abschnitt `[mmu_ace]` verwendet.

Beispiel:

```ini

[mmu_ace]
sku_spool_id: anycubic_style
sku_vendor_prefixes: AT=Atomic, T=Tinmorry, V=Verbantin

```

Die Herstellerkürzel müssen zu den verwendeten SKU-Kennungen passen.

### 2. SKU in Spoolman


Für die korrekte Erstellung der Anycubic-RFID-Daten wird zusätzlich das Feld **SKU** in Spoolman verwendet.

![Spoolman-SKU-Feld](../images/11-spoolman-sku.png)


![Spoolman-Filamentdaten](../images/10-spoolman-filament.png)

Beispiel:

- Hersteller: Verbantin
- Material: PLA
- Farbe: Rot
- Spoolman-Spulen-ID: 13

Daraus ergibt sich folgende SKU:

```text

VHPLRD-13

```

Die Bestandteile stehen dabei für:

- `V` = Herstellerkürzel für Verbantin
    
- `H` = Hersteller-/Kennungsbestandteil gemäß Rinkhals-Schema
    
- `PL` = Material PLA
    
- `RD` = Farbe Rot
    
- `13` = Spoolman-Spulen-ID
    


Das genaue SKU-Schema und die Zuordnung müssen mit den Vorgaben der Rinkhals-Anleitung übereinstimmen.

<p align="center">
<img src="../images/12-spoolman-sku.png" width="100%">
</p>



Auch der Drucker erkennt das richtige Filament
<p align="center">
<img src="../images/31-ace.webp" width="100%">
</p>

[Home](../../README.md)



