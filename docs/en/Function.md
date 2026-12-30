## ACE-Funktion

ACE Function
The ACE function can be enabled and configured in the settings.

Available settings:

Enable / Disable

Poll interval

Klipper object

Field name

Value for external spool

By default, the Klipper object filament_hub is queried with the field ext_spool.

Queries are made via printer/objects/query.

A spool is only sent to Moonraker if no print is running, the ACE state is known, and the conditions for the external spool are met:

ext_spool = 1: ACE off, external spool active

ext_spool = 0: ACE active

When ACE is active, printing from the external spool is not possible because the PTFE tube is shared.

[Home](../../README.md)
