| mode/header | Full name | shortname | Layer | Request payload (hex) |
| --- | --- | --- | --- | --- |
| A4/01 | ChangeNotSupported | `FT_HABS_DWS.sub1C5A3(ChangeNotSupported)` | HONDA | `A4 05 01 pp cc` |
| A4/01 | WheelChaSizeCall | `FT_HABS_DWS.sub1D574(WheelChaSizeCall)` | HONDA | `A4 05 01 pp cc` |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
| Wheel size | `pp & 0x1F`; HDS choices 13..23 inch. |
| Tyre type | `(pp >> 5) & 3`: `1` = Mud and Snow; `2` = Summer; `3` = NON OE. |
| Packed value | `pp = wheel_size + (tyre_type << 5)`; `cc = (0x56 - pp) & 0xFF`. |
