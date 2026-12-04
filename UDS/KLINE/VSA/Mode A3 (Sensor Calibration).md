| mode/header | Full name | shortname | Layer | Request payload (hex) |
| --- | --- | --- | --- | --- |
| A3/03 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABSE_01_01` | HONDA | `A3 04 03 56` |
| A3/04 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABSE_01_01` | HONDA | `A3 04 04 55` |
| A3/01 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABAL_02_02` | HONDA | `A3 04 01 58` |
| A3/01 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABAL_01_01` | HONDA | `A3 04 01 58` |
| A3/05 | Neutral Memorization Procedure | `FW_HABS_ENTS.ABBR_01_01` | HONDA | `A3 04 05 54` |
| A3/07 | Pulser reset | `PULSER_TEST.sub188F1` | HONDA | `A3 04 07 52` |
| A3/01 | VSA Sensor Neutral Position Memorization | `FW_HABS_ENTS.ABSASCA_01_01 -&gt;sub_11E7C` | HONDA | `A3 04 01 58` |
| A3/01 | UNKNOWN | `ABSCLR.sub_17BE5 -&gt; sub_17B1A / SensorCalMsg` | HONDA | `A3 04 01 58` |
| A3/06 | HONDA_ABS_SENSOR_CAL | `HONDA_ABS_SENSOR_CAL` | HONDA | `A3 04 06 53` |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
| Reply | `03 04 status cc` |
| Status | `11` = complete; `31` = executing; `51` = failed. |
| Parameter | `q[2]`: unsigned byte; operation/session dependent. |
