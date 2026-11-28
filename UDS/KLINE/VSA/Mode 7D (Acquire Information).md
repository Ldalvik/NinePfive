| mode/header | Full name | shortname | Layer | Request payload (hex) | Byte layout |
| --- | --- | --- | --- | --- | --- |
| 7D/* | ACQUIRE_INFO_A | `ACQUIRE_INFO_A` | HONDA | `7D 06 addressHi 01 addressLo cc` | q[2] = address high byte; q[4] = address low byte; unsigned BE16. |
| 7D/9100 | Program ID | `ACQUIRE_INFO_A` | HONDA | `7D 06 91 01 00 EB` | Address `9100`; reply layout UNKNOWN. |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
| Reply | UNKNOWN. |
