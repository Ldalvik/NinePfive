# VTEC Solenoid Override

Override the VTEC solenoid command. This bypasses ordinary RPM/load branches.

`0 = off`, `1 = on` 

VTEC solenoid on: `2F 01 11 03 00 01`

VTEC solenoid off: `2F 01 11 03 00 00`

Return control: `2F 01 11 00`
