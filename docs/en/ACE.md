🇩🇪 [Deutsch](../de/ACE_2.md) | 🇬🇧 English

## Anycubic ACE-RFID and Spoolman

[Anycubic ACE-RFID and Spoolman](./ACE.md)

For Anycubic Next Slicer or the ACE system to map written RFID tags properly, additional settings in Rinkhals and Moonraker are required.

This is based on the Rinkhals guide:

[Rinkhals – Spoolman Support and Custom RFID Tags](https://rinkhals-community.github.io/Rinkhals/guides/spoolman-support/)

### 1. Settings in moonraker.custom.conf

The `[mmu_ace]` section is used to map vendor prefixes.

Example:


```ini

[mmu_ace]
sku_spool_id: anycubic_style
sku_vendor_prefixes: AT=Atomic, T=Tinmorry, V=Verbantin

```

The vendor prefixes must match the SKU identifiers you use.


### 2. SKU in Spoolman

For generating the Anycubic RFID data correctly, the **SKU** field in Spoolman is also used.

![Spoolman-SKU-Feld](../images/11e-spoolman-sku.png)



![Spoolman-Filamentdaten](../images/10e-spoolman-filament.png)


Example:

- Manufacturer: Verbantin
    
- Material: PLA
    
- Color: Red
    
- Spoolman Spool ID: 13
    

This results in the following SKU:


```text

VHPLRD-13

```

The components stand for:

- V = Vendor prefix for Verbantin
- H = Vendor/identifier part according to the Rinkhals schema
- PL = Material PLA
- RD = Color Red
- 13 = Spoolman Spool ID

The exact SKU schema and mapping must match the Rinkhals documentation.
The printer also recognizes the correct filament.

<p align="center">
<img src="../images/12-spoolman-sku.png" width="100%">
</p>

The printer also recognizes the correct filament.

<p align="center">
<img src="../images/31-ace.webp" width="100%">
</p>

[Home](./README.en.md)