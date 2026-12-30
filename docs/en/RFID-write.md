🇩🇪 [Deutsch](../de/RFID-schreiben.md) | 🇬🇧 English

On the main page, you can assign a new RFID chip's UUID to a spool by clicking the blue **Assign** button next to the right spool.

The detected ID (e.g., in the red box) is then assigned to the spool (highlighted in green in this example) and forwarded to Spoolman. Next to the spool, it will then show `1 Tag`, just like Spool 17.

<p align="center">
<img src="../images/UUID1e.png" width="100%">
</p>

If you click the green button, you can write the RFID chip in the Anycubic format. The program pulls the additional SKU data from Spoolman—manufacturer, color, and material—and appends the ID, in this case `"PETG 1"`.

You can still adjust values in the upper fields, then click **Apply** at the bottom, and once everything looks right, click the green **Write** button and wait briefly until writing is complete.

![Write tag Anycubic](../images/05e-write-dialog-anycubic.jpeg)

### Read RFID Tag and Detect Write Protection & Format

When you click **Read Tag** (highlighted in green):

<p align="center">
<img src="../images/tage-lesen.jpeg" width="100%">
</p>


You can inspect existing RFID chips to see which format they were written in or whether they are write-protected by clicking **Read Tag** at the top.

![Anycubic tag](../images/07e-tag-read-anycubic.jpeg) |
**Example of a write-protected RFID tag**

![Write protected](../images/09-tag-read-protected.png) |

[Home](./README.en.md)
