| mode/header | Full name | shortname | Layer | Request payload (hex) |
| --- | --- | --- | --- | --- |
| FE/91 | CallUpCode | `FW_HABS_ENTS.sub12DD9(CallUpCode)` | HONDA | `FE 04 91 6D` |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
