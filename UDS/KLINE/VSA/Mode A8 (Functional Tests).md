| mode/header | Full name | shortname | Layer | Request payload (hex) |
| --- | --- | --- | --- | --- |
| A8/50AA | Rear solenoid | `FW_HABS_ENTS.ABFU_15_01` | HONDA | `A8 05 50 AA 59` |
| A8/30AA | VSA-TCS control valve | `FW_HABS_ENTS.ABFU_62_01` | HONDA | `A8 05 30 AA 79` |
| A8/0CAA | LF Apply/Dump Solenoid | `FW_HABS_ENTS.ABFU_19_01` | HONDA | `A8 05 0C AA 9D` |
| A8/03AA | RF Apply/Dump Solenoid | `FW_HABS_ENTS.ABFU_19_06` | HONDA | `A8 05 03 AA A6` |
| A8/09AA | LF TCS Solenoid | `FW_HABS_ENTS.ABFU_22_01` | HONDA | `A8 05 09 AA A0` |
| A8/5AAA | LF TCS Solenoid | `FW_HABS_ENTS.ABFU_22_01` | HONDA | `A8 05 5A AA 4F` |
| A8/06AA | RF TCS Solenoid | `FW_HABS_ENTS.ABFU_28_01` | HONDA | `A8 05 06 AA A3` |
| A8/55AA | RF TCS Solenoid | `FW_HABS_ENTS.ABFU_28_01` | HONDA | `A8 05 55 AA 54` |
| A8/09AA | Left Front VSA | `FW_HABS_ENTS.ABFU_34_01` | HONDA | `A8 05 09 AA A0` |
| A8/06AA | Right Front VSA | `FW_HABS_ENTS.ABFU_41_01` | HONDA | `A8 05 06 AA A3` |
| A8/90AA | Left Rear VSA | `FW_HABS_ENTS.ABFU_48_01` | HONDA | `A8 05 90 AA 19` |
| A8/60AA | Right Rear VSA | `FW_HABS_ENTS.ABFU_55_01` | HONDA | `A8 05 60 AA 49` |
| A8/05AA | Right Front Solenoid | `FW_HABS_ENTS.ABFU_08_01` | HONDA | `A8 05 05 AA A4` |
| A8/A0AA | Left Rear Solenoid | `FW_HABS_ENTS.ABFU_11_01` | HONDA | `A8 05 A0 AA 09` |
| A8/50AA | Right Rear Solenoid | `FW_HABS_ENTS.ABFU_14_01` | HONDA | `A8 05 50 AA 59` |
| A8/0AAA | Left Front Solenoid | `FW_HABS_ENTS.ABFU_03_01` | HONDA | `A8 05 0A AA 9F` |
| A8/07AA | Brake Light Relay/TSA Relay Test | `FW_HABS_ENTS.TsaRlyOn_6417` | HONDA | `A8 05 07 AA A2` |
| A8/C3AA | LF CAS SOL | `FW_HABS_ENTS.ABFU_64_16_0` | HONDA | `A8 05 C3 AA E6` |
| A8/3CAA | RF CAS SOL | `FW_HABS_ENTS.ABFU_64_16_1` | HONDA | `A8 05 3C AA 6D` |
| A8/3CAA | LR CAS SOL | `FW_HABS_ENTS.ABFU_64_16_2` | HONDA | `A8 05 3C AA 6D` |
| A8/C3AA | RR CAS SOL | `FW_HABS_ENTS.ABFU_64_16_3` | HONDA | `A8 05 C3 AA E6` |
| A8/0800 | ESS Activation | `FW_HABS_ENTS.ABFU_64_21 -&gt;130C1` | HONDA | `A8 05 08 00 4B` |
| A8/0801 | ESS Activation | `FW_HABS_ENTS.ABFU_64_21 -&gt;130C1` | HONDA | `A8 05 08 01 4A` |
| A8/09AA | Modulator Bleed | `FW_HABS_ENTS.ABFU_64_19 / LF_BLD_MOD` | HONDA | `A8 05 09 AA A0` |
| A8/06AA | Modulator Bleed | `FW_HABS_ENTS.ABFU_64_19 / RF_BLD_MOD` | HONDA | `A8 05 06 AA A3` |
| A8/FF55 | UNKNOWN | UNKNOWN | HONDA | `A8 05 FF 55 FF` |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
| Reply | `08 04 status cc` |
| Status | `11` = complete; `31` = executing; `51` = failed. |
| Command pair | `q[2]` and `q[3]` are one command selector pair. |
