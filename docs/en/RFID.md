## RFID Tag Formats

### Anycubic ACE-RFID

The Anycubic format uses an NTAG213 layout with 4-byte pages in little-endian order.

Key memory areas:

- Header `7B 00 65 00` on page 4
    
- SKU: pages 5–8
    
- Brand: pages 10–13
    
- Type: pages 15–18
    
- Color: page 20 (A, B, G, R)
    
- Extruder min/max: page 24
    
- Bed min/max: page 29
    
- Diameter/length: page 30
    

The type should match the slicer profile name, for example `PLA 13` (type plus spool ID).

### Detecting Other Formats

The firmware can also detect and display pre-written tags in other supported formats.

This includes, for example, the OpenSpool format with an NDEF MIME record `application/json`.

Detection is used to identify the existing chip and its data format. Writing new tags in the OpenSpool format is not supported in this release.


[Home](../../README.md)