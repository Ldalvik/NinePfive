| mode/header | Full name | shortname | Layer | Request payload (hex) |
| --- | --- | --- | --- | --- |
| AD/F1 | StopComm | `FW_HABS_ENTS.sub12E15(StopComm)` | HONDA | `AD 04 F1 5E` |
| AD/F0 | STOPCOM | `STOPCOM` | HONDA | `AD 04 F0 5F` |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
| Parameter | `q[2]`: unsigned byte; operation/session dependent. |
