| mode/header | Full name | shortname | Layer | Request payload (hex) |
| --- | --- | --- | --- | --- |
| A1/06 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABSE_01_01` | HONDA | `A1 04 06 55` |
| A1/07 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABSE_01_01` | HONDA | `A1 04 07 54` |
| A1/03 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABAL_02_02` | HONDA | `A1 04 03 58` |
| A1/03 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABAL_01_01` | HONDA | `A1 04 03 58` |
| A1/08 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABBR_01_01` | HONDA | `A1 04 08 53` |
| A1/03 | VSA Sensor Neutral Position Memorization | `FW_HABS_ENTS.ABSASCA_01_01 -&gt;sub_11ECA` | HONDA | `A1 04 03 58` |
| A1/01 | VSA Sensor Neutral Position Memorization | `FW_HABS_ENTS.ABSASCA_01_01 -&gt;sub_11F18` | HONDA | `A1 04 01 5A` |
| A1/03 | UNKNOWN | `ABSCLR.sub_175B0 -&gt; sub_17BE5 / COMMS.ClearCMData` | HONDA | `A1 04 03 58` |
| A1/01 | ClearDtcs | `ABSCLR.ClearDtcs` | HONDA | `A1 04 01 5A` |
| A1/04 | ModeClear | `ABSCLR.ModeClear` | HONDA | `A1 04 04 57` |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
| Reply | `01 04 status cc` |
| Status | `11` = complete; `31` = executing; `51` = failed. |
| Parameter | `q[2]`: unsigned byte; operation/session dependent. |
