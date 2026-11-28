| mode/header | Full name | shortname | Layer | Request payload (hex) | Byte layout | Conversion | Unit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A0/75 | AREA_ST | `AREA_ST` | ABSNK12 | `A0 05 75 01 E5` | `75`; r[2] mask `FF` | `x`<br>{0..169}=Normal; 170=EXTEND; {171..255}=Normal | — |
| A0/7C | INSTALLED STATE OF SAS | `ASAS_EQP` | ABSNK12 | `A0 05 7C 01 DE` | `7C`; r[2] mask `01` | `x`<br>0=Not Support; 1=Support | — |
| A0/41 | VSA/TCS ACTIVE LIGHT | `ASCAL` | ABSNK12 | `A0 05 41 01 19` | `41`; r[2] mask `04` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/A1 | VSA/TCS ACTIVE LIGHT | `ASCAL` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `80`; PID `VSWSNP` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/42 | VSA RELAY | `ASCRSTS` | ABSNK12 | `A0 05 42 01 18` | `42`; r[2] mask `02` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/41 | VSA/TCS INDICATOR | `ASCWL` | ABSNK12 | `A0 05 41 01 19` | `41`; r[2] mask `02` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/50 | Gear Position | `ATSFTP` | ABSNK12 | `A0 05 50 01 0A` | `50`; r[2] mask `FF` | `x`<br>0=P; 1=R; 2=N; 3=1st; 4=2nd; 5=3rd; 6=4th; 7=5th; 8=6th; [9..255]=N | — |
| A0/50 | Gear Position | `ATSFTP` | ABSNK12 | `A0 05 50 01 0A` | `50`; r[2] mask `FF` | `x`<br>0=P; 1=R; 2=N; 3=1st; 4=2nd; 5=3rd; 6=4th; 7=5th; 8=6th; [9..255]=N | — |
| A0/E9 | Gear Position | `ATSFTP` | ABSNK12 | `A0 05 E9 01 71` | `E9`; r[2] mask `3F`; PID `ATPOS` | `x`<br>0=P; 1=R; 2=N; 3=1st; 4=2nd; 5=3rd; 6=4th; 7=5th; 8=6th; [9..255]=N | — |
| A0/E9 | Gear Position | `ATSFTP` | ABSNK12 | `A0 05 E9 01 71` | `E9`; r[2] mask `3F`; PID `ATPOS` | `x`<br>0=P; 1=R; 2=N; 3=D; 4=S; 5=L | — |
| A0/B4 | RIGHT FRONT TCS NORMALLY CLOSE SOLENOID | `AV1` | ABSNK12 | `A0 05 B4 01 A6` | `B4`; r[2] mask `04` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/B4 | LEFT FRONT TCS NORMALLY CLOSE SOLENOID | `AV2` | ABSNK12 | `A0 05 B4 01 A6` | `B4`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3A | Battery | `BAT` | ABSNK12 | `A0 05 3A 01 20` | `3A`; r[2] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A0/9A | Battery | `BAT` | ABSNK12 | `A0 05 9A 01 C0` | `9A`; r[2] mask `FF` | `0.078125*x`<br>output: `v*1000` | V |
| A0/56 | BRAKE FLUID LEVEL SWITCH | `BFLST` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `40` | `x`<br>0=LOW; {1..2}=ENOUGH; 4=ENOUGH; 8=ENOUGH; 16=ENOUGH; 32=ENOUGH; 64=ENOUGH; 128=ENOUGH; 255=ENOUGH | — |
| A0/A1 | BRAKE FLUID LEVEL SWITCH | `BFLST` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `10`; PID `BFLSTAT` | `x`<br>0=ENOUGH; {1..2}=LOW; 4=LOW; 8=LOW; 16=LOW; 32=LOW; 64=LOW; 128=LOW; 255=LOW | — |
| A0/3B | BRAKE SWITCH | `BLSSTS` | ABSNK12 | `A0 05 3B 01 1F` | `3B`; r[2] mask `FF` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/A1 | BRAKE SWITCH | `BLSSTS` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `02`; PID `BLSSTAT` | `x`<br>0=OFF; {1..2}=ON; 4=ON; 8=ON; 16=ON; 32=ON; 64=ON; 128=ON; 255=ON | — |
| A0/5F | MONITORING STATUS BETWEEN TSA RELAY AND BRAKE LAMP | `BRKDIAG` | ABSNK12 | `A0 05 5F 01 FB` | `5F`; r[2] mask `80` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A0/42 | COMMANDING STATUS TO TSA RELAY | `BRKSTS` | ABSNK12 | `A0 05 42 01 18` | `42`; r[2] mask `20` | `x`<br>0=OFF; 1=ON | — |
| A0/7F | COMMU ACC | `CANER_ACC` | ABSNK12 | `A0 05 7F 01 DB` | `7F`; r[2] mask `10` | `x`<br>0=RUN; {1..2}=BAN; 4=BAN; 8=BAN; 16=BAN; 32=BAN; 64=BAN; 128=BAN; 255=BAN | — |
| A0/7F | COMMU A/T | `CANER_AT` | ABSNK12 | `A0 05 7F 01 DB` | `7F`; r[2] mask `02` | `x`<br>0=RUN; {1..2}=BAN; 4=BAN; 8=BAN; 16=BAN; 32=BAN; 64=BAN; 128=BAN; 255=BAN | — |
| A0/7F | COMMU VTM-4 | `CANER_E4WD` | ABSNK12 | `A0 05 7F 01 DB` | `7F`; r[2] mask `08` | `x`<br>0=RUN; {1..2}=BAN; 4=BAN; 8=BAN; 16=BAN; 32=BAN; 64=BAN; 128=BAN; 255=BAN | — |
| A0/7F | COMMU ECM | `CANER_ENG` | ABSNK12 | `A0 05 7F 01 DB` | `7F`; r[2] mask `01` | `x`<br>0=RUN; {1..2}=BAN; 4=BAN; 8=BAN; 16=BAN; 32=BAN; 64=BAN; 128=BAN; 255=BAN | — |
| A0/7F | COMMU GAUGE | `CANER_METER` | ABSNK12 | `A0 05 7F 01 DB` | `7F`; r[2] mask `04` | `x`<br>0=RUN; {1..2}=BAN; 4=BAN; 8=BAN; 16=BAN; 32=BAN; 64=BAN; 128=BAN; 255=BAN | — |
| A0/7F | CAN COMMUNICATION STATSUS for SAS | `CANER_SAS` | ABSNK12 | `A0 05 7F 01 DB` | `7F`; r[2] mask `20` | `x`<br>0=RUN; {1..2}=BAN; 4=BAN; 8=BAN; 16=BAN; 32=BAN; 64=BAN; 128=BAN; 255=BAN | — |
| A0/7F | COMMU TPMS | `CANER_TPMS` | ABSNK12 | `A0 05 7F 01 DB` | `7F`; r[2] mask `80` | `x`<br>0=RUN; {1..2}=BAN; 4=BAN; 8=BAN; 16=BAN; 32=BAN; 64=BAN; 128=BAN; 255=BAN | — |
| A0/5F | CLUSTER DIAGNOSIS | `CLUDIAG` | ABSNK12 | `A0 05 5F 01 FB` | `5F`; r[2] mask `04` | `x`<br>0=NONE; {1..2}=DETECT; 4=DETECT; 8=DETECT; 16=DETECT; 32=DETECT; 64=DETECT; 128=DETECT; 255=DETECT | — |
| A0/65 | CNTPLSFL | `CNTPLSFL` | ABSNK12 | `A0 05 65 01 F5` | `65`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/64 | CNTPLSFR | `CNTPLSFR` | ABSNK12 | `A0 05 64 01 F6` | `64`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/67 | CNTPLSRL | `CNTPLSRL` | ABSNK12 | `A0 05 67 01 F3` | `67`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/66 | CNTPLSRR | `CNTPLSRR` | ABSNK12 | `A0 05 66 01 F4` | `66`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/A0 | CTRLMOD1 | `CTRLMOD1` | ABSNK12 | `A0 05 A0 01 BA` | `A0`; r[2] mask `01` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A0 | CTRLMOD2 | `CTRLMOD2` | ABSNK12 | `A0 05 A0 01 BA` | `A0`; r[2] mask `02` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A0 | CTRLMOD3 | `CTRLMOD3` | ABSNK12 | `A0 05 A0 01 BA` | `A0`; r[2] mask `04` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A0 | CTRLMOD4 | `CTRLMOD4` | ABSNK12 | `A0 05 A0 01 BA` | `A0`; r[2] mask `08` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A0 | CTRLMOD5 | `CTRLMOD5` | ABSNK12 | `A0 05 A0 01 BA` | `A0`; r[2] mask `10` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/5E | TCS DEACTIVATE | `DACTST` | ABSNK12 | `A0 05 5E 01 FC` | `5E`; r[2] mask `01` | `x`<br>0=OFF; 1=ON | — |
| A0/D1 | DETAIL DTC(HIGH BYTE) | `DDTDCH` | ABSNK12 | `A0 05 D1 01 89` | `D1`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/D0 | DETAIL DTC(LOW BYTE) | `DDTDCL` | ABSNK12 | `A0 05 D0 01 8A` | `D0`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/56 | DEACTIVATION MODE | `DEACTF` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `04` | `x`<br>0=NONE; {1..2}=DETECT; 4=DETECT; 8=DETECT; 16=DETECT; 32=DETECT; 64=DETECT; 128=DETECT; 255=DETECT | — |
| A0/11 | MAIN-CODE OF LATEST DTC | `DETAILC0H` | ABSNK12 | `A0 05 11 01 49` | `11`; r[2] mask `FF`; PID `DETAILC0(H)` | ordered map `17:11, 18:12, 19:13, 20:14, 21:15, 22:16, 23:17, 24:18, 33:21, 34:22, 35:23, 36:24, 37:25, 38:26, 39:27, 40:28, 49:31, 50:32, 51:33, 52:34, 53:35, 54:36, 55:37, 56:38, 65:41, 66:42, 67:43, 68:44, 81:51, 82:52, 83:53, 84:54, 86:56, 97:61, 98:62, 100:64, 101:65, 102:66, 104:68, 113:71, 129:81, 131:83, 132:84, 134:86, 167:107, 168:108, 180:112, 193:121, 194:122, 195:123, 196:124` | — |
| A0/91 | MAIN-CODE OF LATEST DTC | `DETAILC0H` | ABSNK12 | `A0 05 91 01 C9` | `91`; r[2] mask `FF`; PID `DETAILC0(H)` | ordered map `17:11, 18:12, 19:13, 20:14, 21:15, 22:16, 23:17, 24:18, 33:21, 34:22, 35:23, 36:24, 37:25, 38:26, 39:27, 40:28, 49:31, 50:32, 51:33, 52:34, 53:35, 54:36, 55:37, 56:38, 65:41, 66:42, 67:43, 68:44, 81:51, 82:52, 83:53, 84:54, 86:56, 97:61, 98:62, 100:64, 101:65, 102:66, 104:68, 113:71, 129:81, 131:83, 132:84, 134:86, 167:107, 168:108, 180:112, 193:121, 194:122, 195:123, 196:124` | — |
| A0/10 | SUB-CODE OF LATEST DTC | `DETAILC0L` | ABSNK12 | `A0 05 10 01 4A` | `10`; r[2] mask `FF`; PID `DETAILC0(L)` | `x` | — |
| A0/90 | SUB-CODE OF LATEST DTC | `DETAILC0L` | ABSNK12 | `A0 05 90 01 CA` | `90`; r[2] mask `FF`; PID `DETAILC0(L)` | `x` | — |
| A0/12<br>A0/13 | DETAILC1 | `DETAILC1` | ABSNK12 | `A0 05 12 01 48`<br>`A0 05 13 01 47` | set 1: `12`; r[2] mask `FF`; PID `DETAILC1(L)`<br>set 1: `13`; r[2] mask `FF`; PID `DETAILC1(H)` | `x` | — |
| A0/14<br>A0/15 | DETAILC2 | `DETAILC2` | ABSNK12 | `A0 05 14 01 46`<br>`A0 05 15 01 45` | set 1: `14`; r[2] mask `FF`; PID `DETAILC2(L)`<br>set 1: `15`; r[2] mask `FF`; PID `DETAILC2(H)` | `x` | — |
| A0/16<br>A0/17 | DETAILC3 | `DETAILC3` | ABSNK12 | `A0 05 16 01 44`<br>`A0 05 17 01 43` | set 1: `16`; r[2] mask `FF`; PID `DETAILC3(L)`<br>set 1: `17`; r[2] mask `FF`; PID `DETAILC3(H)` | `x` | — |
| A0/C0 | 1st BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM1` | ABSNK12 | `A0 05 C0 01 9A` | `C0`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C9 | 10th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM10` | ABSNK12 | `A0 05 C9 01 91` | `C9`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/CA | 11th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM11` | ABSNK12 | `A0 05 CA 01 90` | `CA`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/CB | 12th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM12` | ABSNK12 | `A0 05 CB 01 8F` | `CB`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/CC | 13th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM13` | ABSNK12 | `A0 05 CC 01 8E` | `CC`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/CD | 14th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM14` | ABSNK12 | `A0 05 CD 01 8D` | `CD`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C1 | 2nd BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM2` | ABSNK12 | `A0 05 C1 01 99` | `C1`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C2 | 3rd BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM3` | ABSNK12 | `A0 05 C2 01 98` | `C2`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C3 | 4th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM4` | ABSNK12 | `A0 05 C3 01 97` | `C3`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C4 | 5th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM5` | ABSNK12 | `A0 05 C4 01 96` | `C4`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C5 | 6th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM6` | ABSNK12 | `A0 05 C5 01 95` | `C5`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C6 | 7th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM7` | ABSNK12 | `A0 05 C6 01 94` | `C6`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C7 | 8th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM8` | ABSNK12 | `A0 05 C7 01 93` | `C7`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/C8 | 9th BYTE OF THE DRAWING NUMBER(ASCII CODE) | `DRWNUM9` | ABSNK12 | `A0 05 C8 01 92` | `C8`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/A0 | DTCTABS | `DTCTABS` | ABSNK12 | `A0 05 A0 01 BA` | `A0`; r[2] mask `20` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A2 | DTCTACC | `DTCTACC` | ABSNK12 | `A0 05 A2 01 B8` | `A2`; r[2] mask `08` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A2 | DTCTBA | `DTCTBA` | ABSNK12 | `A0 05 A2 01 B8` | `A2`; r[2] mask `04` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A2 | DTCTCAS | `DTCTCAS` | ABSNK12 | `A0 05 A2 01 B8` | `A2`; r[2] mask `20` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A2 | DTCTCMS | `DTCTCMS` | ABSNK12 | `A0 05 A2 01 B8` | `A2`; r[2] mask `10` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A0 | DTCTEBD | `DTCTEBD` | ABSNK12 | `A0 05 A0 01 BA` | `A0`; r[2] mask `40` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A2 | DTCTTCS | `DTCTTCS` | ABSNK12 | `A0 05 A2 01 B8` | `A2`; r[2] mask `02` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/A2 | DTCTVSA | `DTCTVSA` | ABSNK12 | `A0 05 A2 01 B8` | `A2`; r[2] mask `01` | `x`<br>0=FALSE; {1..2}=TRUE; 4=TRUE; 8=TRUE; 16=TRUE; 32=TRUE; 64=TRUE; 128=TRUE; 255=TRUE | — |
| A0/7E | DTDCSPRT | `DTDCSPRT` | ABSNK12 | `A0 05 7E 01 DC` | `7E`; r[2] mask `01` | `x` | — |
| A0/41 | BRAKE INDICATOR | `EBDWL` | ABSNK12 | `A0 05 41 01 19` | `41`; r[2] mask `20` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/70 | ECUID1 | `ECUID1` | ABSNK12 | `A0 05 70 01 EA` | `70`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/71 | ECUID2 | `ECUID2` | ABSNK12 | `A0 05 71 01 E9` | `71`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/72 | ECUID3 | `ECUID3` | ABSNK12 | `A0 05 72 01 E8` | `72`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/73 | ECUID4 | `ECUID4` | ABSNK12 | `A0 05 73 01 E7` | `73`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/74 | ECUID5 | `ECUID5` | ABSNK12 | `A0 05 74 01 E6` | `74`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/A9 | ECUTMP1 | `ECUTMP1` | ABSNK12 | `A0 05 A9 01 B1` | `A9`; r[2] mask `FF` | ordered map `0:0, 127:63.5, 128:-63.5, 255:-0.5` | degC |
| A0/AA | ECUTMP2 | `ECUTMP2` | ABSNK12 | `A0 05 AA 01 B0` | `AA`; r[2] mask `FF` | ordered map `0:0, 127:63.5, 128:-63.5, 255:-0.5` | degC |
| A0/5D | ENGINE TORQUE | `ENGTRQ` | ABSNK12 | `A0 05 5D 01 FD` | `5D`; r[2] mask `FF` | ordered map `0:0, 127:249.08891, 128:-251.05025, 255:-1.96133`<br>output: `v*1000` | N_m |
| A0/5D | ENGINE TORQUE | `ENGTRQ` | ABSNK12 | `A0 05 5D 01 FD` | `5D`; r[2] mask `FF` | ordered map `0:0, 127:253.9997, 128:-255.9997, 255:-1.9999976`<br>output: `v*1000` | N_m |
| A0/9C<br>A0/9D | FPERIOD FROM IG TO OPRATION | `FPERIOD` | ABSNK12 | `A0 05 9C 01 BE`<br>`A0 05 9D 01 BD` | set 1: `9C`; r[2] mask `FF`; PID `FPERIOD(L)`<br>set 1: `9D`; r[2] mask `FF`; PID `FPERIOD(H)` | ordered map `0:0, 0:0, 1:2.56, 255:652.8, 65535:167769.6`<br>output: `v*1000000` | s |
| A0/7E | FRZDEXST | `FRZDEXST` | ABSNK12 | `A0 05 7E 01 DC` | `7E`; r[2] mask `04` | `x` | — |
| A0/7E | FRZDSPRT | `FRZDSPRT` | ABSNK12 | `A0 05 7E 01 DC` | `7E`; r[2] mask `02` | `x` | — |
| A0/42 | FAIL-SAFE RELAY | `FSRSTS` | ABSNK12 | `A0 05 42 01 18` | `42`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/44<br>A0/4D | LATERAL ACCELERATION SENSOR | `GLAT` | ABSNK12 | `A0 05 44 01 16`<br>`A0 05 4D 01 0D` | set 1: `44`; r[2] mask `FF`<br>set 2: `4D`; r[2] mask `FF`; PID `GLATOFS` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.0195313*x+(-0.0195313)*y+(0); y=0`<br>output: `v*1000000` | 1: V<br>2: G |
| A0/44<br>A0/4D | LATERAL ACCELERATION SENSOR | `GLAT` | ABSNK12 | `A0 05 44 01 16`<br>`A0 05 4D 01 0D` | set 1: `44`; r[2] mask `FF`<br>set 2: `4D`; r[2] mask `FF`; PID `GLATOFS` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `-0.0195313*x+(0.0195313)*y+(0); y=0`<br>output: `v*1000000` | 1: V<br>2: G |
| A0/44<br>A0/4D | LATERAL ACCELERATION SENSOR | `GLAT` | ABSNK12 | `A0 05 44 01 16`<br>`A0 05 4D 01 0D` | set 1: `44`; r[2] mask `FF`<br>set 2: `4D`; r[2] mask `FF`; PID `GLATOFS` | `0.01*x+(-0.01)*y+(0); y=0`<br>output: `v*1000000` | G |
| A0/A5 | LATERAL ACCELERATION SENSOR | `GLAT` | ABSNK12 | `A0 05 A5 01 B5` | `A5`; r[2] mask `FF`; PID `GLATAD` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/EE | GLANTCNT | `GLATCNT` | ABSNK12 | `A0 05 EE 01 6C` | `EE`; r[2] mask `FF` | ordered map `0:0, 1:0.0390625, 100:3.90625, 127:4.9609375, 128:-4.9609375, 255:-0.0390625`<br>output: `v*1000000` | G |
| A0/4D | LATERAL ACCELERATION SENSOR OFFSET VALUE | `GLATOFS` | ABSNK12 | `A0 05 4D 01 0D` | `4D`; r[2] mask `FF` | `0.0195*x`<br>output: `v*1000` | V |
| A0/EA | GLOCALLV | `GLOCALLV` | ABSNK12 | `A0 05 EA 01 70` | `EA`; r[2] mask `78` | ordered map `0:0, 1:1, 2:2, 3:3` | — |
| A0/5B | LONGITUDINAL ACCELERATION | `GLON` | ABSNK12 | `A0 05 5B 01 FF` | `5B`; r[2] mask `FF` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.0195313*x+(-2.5)`<br>output: `v*1000000` | 1: V<br>2: G |
| A0/5B<br>A0/6B | LONGITUDINAL ACCELERATION | `GLON` | ABSNK12 | `A0 05 5B 01 FF`<br>`A0 05 6B 01 EF` | set 1: `5B`; r[2] mask `FF`<br>set 2: `6B`; r[2] mask `FF`; PID `GLONOFS` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.02*x+(-0.02)*y+(0); y=0`<br>output: `v*1000000` | 1: V<br>2: G |
| A0/5B<br>A0/6B | LONGITUDINAL ACCELERATION | `GLON` | ABSNK12 | `A0 05 5B 01 FF`<br>`A0 05 6B 01 EF` | set 1: `5B`; r[2] mask `FF`<br>set 2: `6B`; r[2] mask `FF`; PID `GLONOFS` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.0195313*x+(-0.0195313)*y+(0); y=0`<br>output: `v*1000000` | 1: V<br>2: G |
| A0/5B<br>A0/6B | LONGITUDINAL ACCELERATION | `GLON` | ABSNK12 | `A0 05 5B 01 FF`<br>`A0 05 6B 01 EF` | set 1: `5B`; r[2] mask `FF`<br>set 2: `6B`; r[2] mask `FF`; PID `GLONOFS` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `-0.0195313*x+(0.0195313)*y+(0); y=0`<br>output: `v*1000000` | 1: V<br>2: G |
| A0/A8 | LONGITUDINAL ACCELERATION | `GLON` | ABSNK12 | `A0 05 A8 01 B2` | `A8`; r[2] mask `FF`; PID `GLONAD` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/EF | GLONCNT | `GLONCNT` | ABSNK12 | `A0 05 EF 01 6B` | `EF`; r[2] mask `FF` | ordered map `0:0, 1:0.0390625, 100:3.90625, 127:4.9609375, 128:-4.9609375, 255:-0.0390625`<br>output: `v*1000000` | G |
| A0/6B | LONGITUDINAL ACCELERATION SENSOR OFFSET | `GLONOFS` | ABSNK12 | `A0 05 6B 01 EF` | `6B`; r[2] mask `FF` | `0.0195*x`<br>output: `v*1000` | V |
| A0/EA | GLTCALLV | `GLTCALLV` | ABSNK12 | `A0 05 EA 01 70` | `EA`; r[2] mask `1E` | ordered map `0:0, 1:1, 2:2, 3:3` | — |
| A0/B8 | HUTEMP | `HUTEMP` | ABSNK12 | `A0 05 B8 01 A2` | `B8`; r[2] mask `FF` | `x` | degC |
| A0/3A | IG1 | `IG1` | ABSNK12 | `A0 05 3A 01 20` | `3A`; r[2] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A0/9A | IG1 | `IG1` | ABSNK12 | `A0 05 9A 01 C0` | `9A`; r[2] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A0/A1 | IG1 STATUS | `IG1STAT` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `40` | `x`<br>0=OFF; {1..2}=ON; 4=ON; 8=ON; 16=ON; 32=ON; 64=ON; 128=ON; 255=ON | — |
| A0/5E | TCS INHIBIT | `INHST` | ABSNK12 | `A0 05 5E 01 FC` | `5E`; r[2] mask `02` | `x`<br>0=OFF; 1=ON | — |
| A0/A1 | INHST | `INHST` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `08`; PID `INITCHK` | `x`<br>0=OFF; 1=ON | — |
| A0/62 | SUB THROTTLE MOTOR | `ITHM` | ABSNK12 | `A0 05 62 01 F8` | `62`; r[2] mask `FF` | `0.0781*x`<br>output: `v*1000` | A |
| A0/BC | LINE-END FUNCTIONAL CHECK(MODE-B) PARAMETER1 | `LECBPRM1` | ABSNK12 | `A0 05 BC 01 9E` | `BC`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/BD | LINE-END FUNCTIONAL CHECK(MODE-B) PARAMETER2 | `LECBPRM2` | ABSNK12 | `A0 05 BD 01 9D` | `BD`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/BE | LINE-END FUNCTIONAL CHECK(MODE-B) PARAMETER3 | `LECBPRM3` | ABSNK12 | `A0 05 BE 01 9C` | `BE`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/BF | LINE-END FUNCTIONAL CHECK(MODE-B) PARAMETER4 | `LECBPRM4` | ABSNK12 | `A0 05 BF 01 9B` | `BF`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/78 | LINE-END FUNCTIONAL CHECK PARAMETER1 | `LECPRM1` | ABSNK12 | `A0 05 78 01 E2` | `78`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/79 | LINE-END FUNCTIONAL CHECK PARAMETER2 | `LECPRM2` | ABSNK12 | `A0 05 79 01 E1` | `79`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/7A | LINE-END FUNCTIONAL CHECK PARAMETER3 | `LECPRM3` | ABSNK12 | `A0 05 7A 01 E0` | `7A`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/7B | LINE-END FUNCTIONAL CHECK PARAMETER4 | `LECPRM4` | ABSNK12 | `A0 05 7B 01 DF` | `7B`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/D2 | INSPECTION STATUS OF BRAKE LAMP SWITCH STICKING | `LECST1_bit0` | ABSNK12 | `A0 05 D2 01 88` | `D2`; r[2] mask `01` | UNKNOWN | UNKNOWN |
| A0/D2 | INSPECTION STATUS OF WRONG ASSEMBLY OF WHEEL SPEED SENSOR | `LECST1_bit1` | ABSNK12 | `A0 05 D2 01 88` | `D2`; r[2] mask `02` | UNKNOWN | UNKNOWN |
| A0/D2 | INSPECTION STATUS OF ADHESION OF IRON PIECE ON LF WHEEL SPEED SENSOR | `LECST1_bit2` | ABSNK12 | `A0 05 D2 01 88` | `D2`; r[2] mask `04` | UNKNOWN | UNKNOWN |
| A0/D2 | INSPECTION STATUS OF ADHESION OF IRON PIECE ON RF WHEEL SPEED SENSOR | `LECST1_bit3` | ABSNK12 | `A0 05 D2 01 88` | `D2`; r[2] mask `08` | UNKNOWN | UNKNOWN |
| A0/D2 | INSPECTION STATUS OF ADHESION OF IRON PIECE ON LR WHEEL SPEED SENSOR | `LECST1_bit4` | ABSNK12 | `A0 05 D2 01 88` | `D2`; r[2] mask `10` | UNKNOWN | UNKNOWN |
| A0/D2 | INSPECTION STATUS OF ADHESION OF IRON PIECE ON RR WHEEL SPEED SENSOR | `LECST1_bit5` | ABSNK12 | `A0 05 D2 01 88` | `D2`; r[2] mask `20` | UNKNOWN | UNKNOWN |
| A0/D2 | EXECUTION STATUS OF SPECIAL LINE-END FUNCTIONAL CHECK MODE | `LECST1_bit7` | ABSNK12 | `A0 05 D2 01 88` | `D2`; r[2] mask `80` | UNKNOWN | UNKNOWN |
| A0/D3 | INSPECTION STATUS OF YAW RATE SENSOR STICKING | `LECST2_bit0` | ABSNK12 | `A0 05 D3 01 87` | `D3`; r[2] mask `01` | UNKNOWN | UNKNOWN |
| A0/D3 | INSPECTION STATUS OF LATERAL ACCELERATION SENSOR STICKING | `LECST2_bit1` | ABSNK12 | `A0 05 D3 01 87` | `D3`; r[2] mask `02` | UNKNOWN | UNKNOWN |
| A0/D3 | INSPECTION STATUS OF LONGITUDINAL ACCELERATION SENSOR STICKING | `LECST2_bit2` | ABSNK12 | `A0 05 D3 01 87` | `D3`; r[2] mask `04` | UNKNOWN | UNKNOWN |
| A0/D3 | INSPECTION STATUS OF REVERSE ASSEMBLY OF YAW RATE/LATERAL ACCELERATION COMBINE SENSOR | `LECST2_bit3` | ABSNK12 | `A0 05 D3 01 87` | `D3`; r[2] mask `08` | UNKNOWN | UNKNOWN |
| A0/D3 | INSPECTION STATUS OF YAW RATE OFFSET ERROR | `LECST2_bit4` | ABSNK12 | `A0 05 D3 01 87` | `D3`; r[2] mask `10` | UNKNOWN | UNKNOWN |
| A0/D3 | INSPECTION STATUS OF PARKING BRAKE SWITCH STICKING | `LECST2_bit5` | ABSNK12 | `A0 05 D3 01 87` | `D3`; r[2] mask `20` | UNKNOWN | UNKNOWN |
| A0/D3 | INSPECTION STATUS OF TSA BRAKE LAMP RELAY STICKING | `LECST2_bit6` | ABSNK12 | `A0 05 D3 01 87` | `D3`; r[2] mask `40` | UNKNOWN | UNKNOWN |
| A0/D4 | INSPECTION RESULT OF TSA BRAKE LAMP SWITCH STICKING | `LECST3_bit0` | ABSNK12 | `A0 05 D4 01 86` | `D4`; r[2] mask `01` | UNKNOWN | UNKNOWN |
| A0/D4 | INSPECTION RESULT OF WRONG ASSEMBLY OF WHEEL SPEED SENSOR | `LECST3_bit1` | ABSNK12 | `A0 05 D4 01 86` | `D4`; r[2] mask `02` | UNKNOWN | UNKNOWN |
| A0/D4 | INSPECTION RESULT OF ADHESION OF IRON PIECE ON LF WHEEL SPEED SENSOR | `LECST3_bit2` | ABSNK12 | `A0 05 D4 01 86` | `D4`; r[2] mask `04` | UNKNOWN | UNKNOWN |
| A0/D4 | INSPECTION RESULT OF ADHESION OF IRON PIECE ON RF WHEEL SPEED SENSOR | `LECST3_bit3` | ABSNK12 | `A0 05 D4 01 86` | `D4`; r[2] mask `08` | UNKNOWN | UNKNOWN |
| A0/D4 | INSPECTION RESULT OF ADHESION OF IRON PIECE ON LR WHEEL SPEED SENSOR | `LECST3_bit4` | ABSNK12 | `A0 05 D4 01 86` | `D4`; r[2] mask `10` | UNKNOWN | UNKNOWN |
| A0/D4 | INSPECTION RESULT OF ADHESION OF IRON PIECE ON RR WHEEL SPEED SENSOR | `LECST3_bit5` | ABSNK12 | `A0 05 D4 01 86` | `D4`; r[2] mask `20` | UNKNOWN | UNKNOWN |
| A0/D5 | INSPECTION RESULT OF YAW RATE SENSOR STICKING | `LECST4_bit0` | ABSNK12 | `A0 05 D5 01 85` | `D5`; r[2] mask `01` | UNKNOWN | UNKNOWN |
| A0/D5 | INSPECTION RESULT OF LATERAL ACCELERATION SENSOR STICKING | `LECST4_bit1` | ABSNK12 | `A0 05 D5 01 85` | `D5`; r[2] mask `02` | UNKNOWN | UNKNOWN |
| A0/D5 | INSPECTION RESULT OF LONGITUDINAL ACCELERATION SENSOR STICKING | `LECST4_bit2` | ABSNK12 | `A0 05 D5 01 85` | `D5`; r[2] mask `04` | UNKNOWN | UNKNOWN |
| A0/D5 | INSPECTION RESULT OF REVERSE ASSEMBLY OF YAW RATE/LATERAL ACCELERATION COMBINE SENSOR | `LECST4_bit3` | ABSNK12 | `A0 05 D5 01 85` | `D5`; r[2] mask `08` | UNKNOWN | UNKNOWN |
| A0/D5 | INSPECTION RESULT OF YAW RATE OFFSET ERROR | `LECST4_bit4` | ABSNK12 | `A0 05 D5 01 85` | `D5`; r[2] mask `10` | UNKNOWN | UNKNOWN |
| A0/D5 | INSPECTION RESULT OF PARKING BRAKE SWITCH STICKING | `LECST4_bit5` | ABSNK12 | `A0 05 D5 01 85` | `D5`; r[2] mask `20` | UNKNOWN | UNKNOWN |
| A0/D5 | INSPECTION RESULT OF TSA BRAKE LAMP RELAY STICKING | `LECST4_bit6` | ABSNK12 | `A0 05 D5 01 85` | `D5`; r[2] mask `40` | UNKNOWN | UNKNOWN |
| A0/3E | LEFT FRONT INLET SOLENOID VALVE | `LFIFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | LEFT FRONT INLET SOLENOID | `LFIVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3E | LEFT FRONT OUTLET SOLENOID VALVE | `LFOFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `02` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | LEFT FRONT OUTLET SOLENOID | `LFOVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `02` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/97 | LFWSAD | `LFWSAD` | ABSNK12 | `A0 05 97 01 C3` | `97`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/30 | LEFT FRONT WHEEL SPEED | `LFWSDAT` | ABSNK12 | `A0 05 30 01 2A` | `30`; r[2] mask `FF` | ordered map `0:0, 5:0, 6:6, 255:255`<br>output: `v*100000` | km/h |
| A0/93 | LEFT FRONT WHEEL SPEED | `LFWSDAT` | ABSNK12 | `A0 05 93 01 C7` | `93`; r[2] mask `FF` | ordered map `0:0, 4:0, 5:5, 255:255`<br>output: `v*100000` | km/h |
| A0/34 | LEFT FRONT WHEEL SPEED SENSOR | `LFWSSTS` | ABSNK12 | `A0 05 34 01 26` | `34`; r[2] mask `FF` | `x`<br>0=NORMAL; 255=FAILED | — |
| A0/55 | LEFT FRONT NORMALLY OPEN VALVE | `LNCFB` | ABSNK12 | `A0 05 55 01 05` | `55`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/54 | LEFT FRONT TCS NORMALLY CLOSE SOLENOID | `LNCVLV` | ABSNK12 | `A0 05 54 01 06` | `54`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/55 | LEFT FRONT NORMALLY CLOSED VALVE | `LNOFB` | ABSNK12 | `A0 05 55 01 05` | `55`; r[2] mask `02` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/54 | LEFT FRONT TCS NORMALLY OPEN SOLENOID | `LNOVLV` | ABSNK12 | `A0 05 54 01 06` | `54`; r[2] mask `02` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3E | LEFT REAR INLET SOLENOID VALVE | `LRIFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `10` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | LEFT REAR INLET SOLENOID | `LRIVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `10` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3E | LEFT REAR OUTLET SOLENOID VALVE | `LROFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `20` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | LEFT REAR OUTLET SOLENOID | `LROVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `20` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/99 | LRWSAD | `LRWSAD` | ABSNK12 | `A0 05 99 01 C1` | `99`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/32 | LEFT REAR WHEEL SPEED | `LRWSDAT` | ABSNK12 | `A0 05 32 01 28` | `32`; r[2] mask `FF` | ordered map `0:0, 5:0, 6:6, 255:255`<br>output: `v*100000` | km/h |
| A0/95 | LEFT REAR WHEEL SPEED | `LRWSDAT` | ABSNK12 | `A0 05 95 01 C5` | `95`; r[2] mask `FF` | ordered map `0:0, 4:0, 5:5, 255:255`<br>output: `v*100000` | km/h |
| A0/36 | LEFT REAR WHEEL SPEED SENSOR | `LRWSSTS` | ABSNK12 | `A0 05 36 01 24` | `36`; r[2] mask `FF` | `x`<br>0=NORMAL; 255=FAILED | — |
| A0/39 | ABS PUMP MOTOR | `MCK` | ABSNK12 | `A0 05 39 01 21` | `39`; r[2] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A0/9B | ABS PUMP MOTOR | `MCK` | ABSNK12 | `A0 05 9B 01 BF` | `9B`; r[2] mask `FF` | `0.078125*x`<br>output: `v*1000` | V |
| A0/AF | MCKMIN | `MCKMIN` | ABSNK12 | `A0 05 AF 01 AB` | `AF`; r[2] mask `FF` | `0.078125*x`<br>output: `v*1000` | V |
| A0/9E | MILEAGE | `MILEAGE` | ABSNK12 | `A0 05 9E 01 BC` | `9E`; r[2] mask `FF` | `x`<br>output: `v*1000` | Km |
| A0/E0 | MOTDTY | `MOTDTY` | ABSNK12 | `A0 05 E0 01 7A` | `E0`; r[2] mask `FF` | `x`<br>output: `v*1000` | % |
| A0/63 | SUB THROTTLE VALVE | `MTRDIR` | ABSNK12 | `A0 05 63 01 F7` | `63`; r[2] mask `01` | `x`<br>0=OPEN; {1..2}=CLOSED; 4=CLOSED; 8=CLOSED; 16=CLOSED; 32=CLOSED; 64=CLOSED; 128=CLOSED; 255=CLOSED | — |
| A0/3C | PUMP MOTOR RELAY | `MTRRELSTS` | ABSNK12 | `A0 05 3C 01 1E` | `3C`; r[2] mask `FF` | `x`<br>0=ON; 255=OFF | — |
| A0/A1 | PUMP MOTOR RELAY | `MTRRELSTS` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `04`; PID `MTRSTAT` | `x`<br>0=OFF; {1..2}=ON; 4=ON; 8=ON; 16=ON; 32=ON; 64=ON; 128=ON; 255=ON | — |
| A0/48 | ENGINE SPEED | `NE` | ABSNK12 | `A0 05 48 01 12` | `48`; r[2] mask `FF` | `64*x`<br>output: `v*1000` | RPM |
| A0/E8 | ENGINE SPEED | `NE` | ABSNK12 | `A0 05 E8 01 72` | `E8`; r[2] mask `FF` | `64*x`<br>output: `v*1000` | RPM |
| A0/56 | VSA OFF SWITCH | `OFFSW` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `80` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/56 | PAD TEMPERATURE | `PADF` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `02` | `x`<br>0=Normal; {1..2}=TOO HIGH; 4=TOO HIGH; 8=TOO HIGH; 16=TOO HIGH; 32=TOO HIGH; 64=TOO HIGH; 128=TOO HIGH; 255=TOO HIGH | — |
| A0/40 | PARKING BRAKE | `PARKING` | ABSNK12 | `A0 05 40 01 1A` | `40`; r[2] mask `FF` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/A1 | PARKING BRAKE | `PARKING` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `20`; PID `PARKSTAT` | `x`<br>0=OFF; {1..2}=ON; 4=ON; 8=ON; 16=ON; 32=ON; 64=ON; 128=ON; 255=ON | — |
| A0/61 | MAP Sensor | `PB` | ABSNK12 | `A0 05 61 01 F9` | `61`; r[2] mask `FF` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.7183*x+(-106.66)`<br>output: `v*1000` | 1: V<br>2: kPa |
| A0/5C<br>A0/B0 | BRAKE PRESSURE | `PMC` | ABSNK12 | `A0 05 5C 01 FE`<br>`A0 05 B0 01 AA` | set 1: `5C`; r[2] mask `FF`<br>set 2: `B0`; r[2] mask `FF`; PID `PMCOFS` | 1: `0.0957681*x+(-0.0957681)*y+(0); y=0`<br>output: `v*1000000`<br>2: `0.0195*x`<br>output: `v*1000` | 1: MPa<br>2: V |
| A0/A3 | BRAKE PRESSURE | `PMC` | ABSNK12 | `A0 05 A3 01 B7` | `A3`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/B1<br>A0/B2 | BRAKE PRESSURE 2 | `PMC2` | ABSNK12 | `A0 05 B1 01 A9`<br>`A0 05 B2 01 A8` | set 1: `B1`; r[2] mask `FF`<br>set 2: `B2`; r[2] mask `FF`; PID `PMC2OFS` | 1: `0.1*x+(-0.1)*y+(0); y=0`<br>output: `v*1000000`<br>2: `0.0195*x`<br>output: `v*1000` | 1: MPa<br>2: V |
| A0/B2 | PMC2OFS | `PMC2OFS` | ABSNK12 | `A0 05 B2 01 A8` | `B2`; r[2] mask `FF` | `0.0195*x`<br>output: `v*1000` | V |
| A0/EB | PMCALLV | `PMCALLV` | ABSNK12 | `A0 05 EB 01 6F` | `EB`; r[2] mask `03` | ordered map `0:0, 1:1, 2:2, 3:3` | — |
| A0/EC | PMCCNT | `PMCCNT` | ABSNK12 | `A0 05 EC 01 6E` | `EC`; r[2] mask `FF` | `x`<br>unit normalization: identity (unsupported) | kgf/cm2 |
| A0/B0 | MASTER CYLINDER PRESSURE SENSOR OFFSET | `PMCOFS` | ABSNK12 | `A0 05 B0 01 AA` | `B0`; r[2] mask `FF` | `0.0195*x`<br>output: `v*1000` | V |
| A0/9F | POSTIGN | `POSTIGN` | ABSNK12 | `A0 05 9F 01 BB` | `9F`; r[2] mask `FF` | `x` | TIMES |
| A0/56 | PRESSURE SWITCH | `PSWST` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `20` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/46 | ATTS CONTROL UNIT | `REF` | ABSNK12 | `A0 05 46 01 14` | `46`; r[2] mask `FF` | `0.0195*x`<br>output: `v*1000` | V |
| A0/38 | SOLENOID VALVE | `REFAD1` | ABSNK12 | `A0 05 38 01 22` | `38`; r[2] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A0/69 | REFERENCE PULSER COUNTER OF FRONT | `REFPLSFR` | ABSNK12 | `A0 05 69 01 F1` | `69`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/6A | REFERENCE PULSER COUNTER OF REAR | `REFPLSRR` | ABSNK12 | `A0 05 6A 01 F0` | `6A`; r[2] mask `FF` | UNKNOWN | UNKNOWN |
| A0/E3 | REG1CM | `REG1CM` | ABSNK12 | `A0 05 E3 01 77` | `E3`; r[2] mask `FF` | `0.015625*x`<br>output: `v*1000` | A |
| A0/E1 | REG1CR | `REG1CR` | ABSNK12 | `A0 05 E1 01 79` | `E1`; r[2] mask `FF` | `0.015625*x`<br>output: `v*1000` | A |
| A0/E5 | REG1DTY | `REG1DTY` | ABSNK12 | `A0 05 E5 01 75` | `E5`; r[2] mask `FF` | `x`<br>output: `v*1000` | % |
| A0/AB | REG1VF | `REG1VF` | ABSNK12 | `A0 05 AB 01 AF` | `AB`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/E4 | REG2CM | `REG2CM` | ABSNK12 | `A0 05 E4 01 76` | `E4`; r[2] mask `FF` | `0.015625*x`<br>output: `v*1000` | A |
| A0/E2 | REG2CR | `REG2CR` | ABSNK12 | `A0 05 E2 01 78` | `E2`; r[2] mask `FF` | `0.015625*x`<br>output: `v*1000` | A |
| A0/E6 | REG2DTY | `REG2DTY` | ABSNK12 | `A0 05 E6 01 74` | `E6`; r[2] mask `FF` | `x`<br>output: `v*1000` | % |
| A0/AC | REG2VF | `REG2VF` | ABSNK12 | `A0 05 AC 01 AE` | `AC`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/B5 | REQUEST ENGINE TORQUE | `REQTRQ` | ABSNK12 | `A0 05 B5 01 A5` | `B5`; r[2] mask `FF` | ordered map `0:0, 127:253.9997, 128:-255.9997, 255:-1.9999976`<br>output: `v*1000` | N_m |
| A0/3E | RIGHT FRONT INLET SOLENOID VALVE | `RFIFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `04` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | RIGHT FRONT INLET SOLENOID | `RFIVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `04` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3E | RIGHT FRONT OUTLET SOLENOID VALVE | `RFOFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | RIGHT FRONT OUTLET SOLENOID | `RFOVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/96 | RFWSAD | `RFWSAD` | ABSNK12 | `A0 05 96 01 C4` | `96`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/31 | RIGHT FRONT WHEEL SPEED | `RFWSDAT` | ABSNK12 | `A0 05 31 01 29` | `31`; r[2] mask `FF` | ordered map `0:0, 5:0, 6:6, 255:255`<br>output: `v*100000` | km/h |
| A0/92 | RIGHT FRONT WHEEL SPEED | `RFWSDAT` | ABSNK12 | `A0 05 92 01 C8` | `92`; r[2] mask `FF` | ordered map `0:0, 4:0, 5:5, 255:255`<br>output: `v*100000` | km/h |
| A0/35 | RIGHT FRONT WHEEL SPEED SENSOR | `RFWSSTS` | ABSNK12 | `A0 05 35 01 25` | `35`; r[2] mask `FF` | `x`<br>0=NORMAL; 255=FAILED | — |
| A0/55 | RIGHT FRONT NORMALLY OPEN VALVE | `RNCFB` | ABSNK12 | `A0 05 55 01 05` | `55`; r[2] mask `04` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/54 | RIGHT FRONT TCS NORMALLY CLOSE SOLENOID | `RNCVLV` | ABSNK12 | `A0 05 54 01 06` | `54`; r[2] mask `04` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/55 | RIGHT FRONT NORMALLY CLOSED VALVE | `RNOFB` | ABSNK12 | `A0 05 55 01 05` | `55`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/54 | RIGHT FRONT TCS NORMALLY OPEN SOLENOID | `RNOVLV` | ABSNK12 | `A0 05 54 01 06` | `54`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3E | RIGHT REAR INLET SOLENOID VALVE | `RRIFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `40` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | RIGHT REAR INLET SOLENOID | `RRIVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `40` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3E | RIGHT REAR OUTLET SOLENOID VALVE | `RROFB` | ABSNK12 | `A0 05 3E 01 1C` | `3E`; r[2] mask `80` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/3D | RIGHT REAR OUTLET SOLENOID | `RROVLV` | ABSNK12 | `A0 05 3D 01 1D` | `3D`; r[2] mask `80` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/98 | RRWSAD | `RRWSAD` | ABSNK12 | `A0 05 98 01 C2` | `98`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/33 | RIGHT REAR WHEEL SPEED | `RRWSDAT` | ABSNK12 | `A0 05 33 01 27` | `33`; r[2] mask `FF` | ordered map `0:0, 5:0, 6:6, 255:255`<br>output: `v*100000` | km/h |
| A0/94 | RIGHT REAR WHEEL SPEED | `RRWSDAT` | ABSNK12 | `A0 05 94 01 C6` | `94`; r[2] mask `FF` | ordered map `0:0, 4:0, 5:5, 255:255`<br>output: `v*100000` | km/h |
| A0/37 | RIGHT REAR WHEEL SPEED SENSOR | `RRWSSTS` | ABSNK12 | `A0 05 37 01 23` | `37`; r[2] mask `FF` | `x`<br>0=NORMAL; 255=FAILED | — |
| A0/45<br>A0/4E | YAW RATE SENSOR | `RYAW` | ABSNK12 | `A0 05 45 01 15`<br>`A0 05 4E 01 0C` | set 1: `45`; r[2] mask `FF`<br>set 2: `4E`; r[2] mask `FF`; PID `RYAWOFS` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.9765625*x+(-0.9765625)*y+(0); y=0`<br>output: `v*1000` | 1: V<br>2: deg/s |
| A0/45<br>A0/4E | YAW RATE SENSOR | `RYAW` | ABSNK12 | `A0 05 45 01 15`<br>`A0 05 4E 01 0C` | set 1: `45`; r[2] mask `FF`<br>set 2: `4E`; r[2] mask `FF`; PID `RYAWOFS` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `-0.9765625*x+(0.9765625)*y+(0); y=0`<br>output: `v*1000` | 1: V<br>2: deg/s |
| A0/45<br>A0/46 | YAW RATE SENSOR | `RYAW` | ABSNK12 | `A0 05 45 01 15`<br>`A0 05 46 01 14` | set 1: `45`; r[2] mask `FF`<br>set 2: `46`; r[2] mask `FF`; PID `REF` | 1: `0.0195313*x+(-0.0390625)*y+(5); y=0`<br>output: `v*1000`<br>2: `0.9765625*x+(-1.953125)*y+(125); y=0`<br>output: `v*1000` | 1: V<br>2: deg/s |
| A0/45<br>A0/4E | YAW RATE SENSOR | `RYAW` | ABSNK12 | `A0 05 45 01 15`<br>`A0 05 4E 01 0C` | set 1: `45`; r[2] mask `FF`<br>set 2: `4E`; r[2] mask `FF`; PID `RYAWOFS` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | deg/s |
| A0/A4 | YAW RATE SENSOR | `RYAW` | ABSNK12 | `A0 05 A4 01 B6` | `A4`; r[2] mask `FF`; PID `RYAWAD` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/ED | RYAWCNT | `RYAWCNT` | ABSNK12 | `A0 05 ED 01 6D` | `ED`; r[2] mask `FF` | ordered map `0:0, 1:0.9765625, 127:124.02344, 128:-124.02344, 255:-0.9765625`<br>output: `v*1000` | deg/s |
| A0/4E | YAW RATE SENSOR OFFSET | `RYAWOFS` | ABSNK12 | `A0 05 4E 01 0C` | `4E`; r[2] mask `FF` | `0.0195*x`<br>output: `v*1000` | V |
| A0/76 | ADJUSTMENT STATUS OF LATERAL ACCELERATION SENSOR | `SCALGLAT` | ABSNK12 | `A0 05 76 01 E4` | `76`; r[2] mask `04` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A0/76 | ADJUSTMENT STATUS OF LONGITUDINAL ACCELERATION SENSOR | `SCALGLON` | ABSNK12 | `A0 05 76 01 E4` | `76`; r[2] mask `08` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A0/76 | ADJUSTMENT STATUS OF BRAKE PRESSURE SENSOR | `SCALPMC` | ABSNK12 | `A0 05 76 01 E4` | `76`; r[2] mask `20` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A0/76 | ADJUSTMENT STATUS OF SAS | `SCALSTR` | ABSNK12 | `A0 05 76 01 E4` | `76`; r[2] mask `10` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A0/76 | ADJUSTMENT STATUS OF YAW RATE SENSOR | `SCALYAW` | ABSNK12 | `A0 05 76 01 E4` | `76`; r[2] mask `02` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A0/3F | SCS | `SCSSTS` | ABSNK12 | `A0 05 3F 01 1B` | `3F`; r[2] mask `FF` | `x`<br>0=SHORT; {1..2}=OPEN; 4=OPEN; 8=OPEN; 16=OPEN; 32=OPEN; 64=OPEN; 128=OPEN; 255=OPEN | — |
| A0/A1 | SCS | `SCSSTS` | ABSNK12 | `A0 05 A1 01 B9` | `A1`; r[2] mask `01`; PID `SCSSTAT` | `x`<br>0=OPEN; {1..2}=SHORT; 4=SHORT; 8=SHORT; 16=SHORT; 32=SHORT; 64=SHORT; 128=SHORT; 255=SHORT | — |
| A0/5F | STEERING DIAGNOSIS | `SDIAG` | ABSNK12 | `A0 05 5F 01 FB` | `5F`; r[2] mask `01` | `x`<br>0=NONE; {1..2}=DETECT; 4=DETECT; 8=DETECT; 16=DETECT; 32=DETECT; 64=DETECT; 128=DETECT; 255=DETECT | — |
| A0/42 | FAIL-SAFE RELAY2 | `SFSRSTS` | ABSNK12 | `A0 05 42 01 18` | `42`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/7E | INSTALLED STATE OF CAS | `SFTCASSP` | ABSNK12 | `A0 05 7E 01 DC` | `7E`; r[2] mask `80` | `x`<br>0=Not Support; 1=Support | — |
| A0/43 | SFTSTS | `SFTSTS` | ABSNK12 | `A0 05 43 01 17` | `43`; r[2] mask `FF` | `x`<br>0=AVAILABLE; 255=IMPOSSIBLE | — |
| A0/56 | STROKE SWITCH 1 | `SS1ST` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/56 | STROKE SWITCH 2 | `SS2ST` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `10` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/5E | ENGINE STALL | `STALLST` | ABSNK12 | `A0 05 5E 01 FC` | `5E`; r[2] mask `04` | `x`<br>0=OFF; {1..2}=ON; 4=ON; 8=ON; 16=ON; 32=ON; 64=ON; 128=ON; 255=ON | — |
| A0/EA | STCALLV | `STCALLV` | ABSNK12 | `A0 05 EA 01 70` | `EA`; r[2] mask `03` | ordered map `0:0, 1:1, 2:2, 3:3` | — |
| A0/47 | STEERING ANGLE | `STRCNT` | ABSNK12 | `A0 05 47 01 13` | `47`; r[2] mask `FF` | ordered map `0:0, 127:508, 128:-512, 255:-4`<br>output: `v*1000` | deg |
| A0/A6<br>A0/A7 | STEERING ANGLE | `STRCNT` | ABSNK12 | `A0 05 A6 01 B4`<br>`A0 05 A7 01 B3` | set 1: `A6`; r[2] mask `FF`; PID `STRCNT(L)`<br>set 1: `A7`; r[2] mask `FF`; PID `STRCNT(H)` | ordered map `0:0, 32767:32767, 32768:-32768, 65535:-1`<br>output: `v*1000` | deg |
| A0/D8<br>A0/D9 | STEERING ANGLE | `STRCNT2` | ABSNK12 | `A0 05 D8 01 82`<br>`A0 05 D9 01 81` | set 1: `D8`; r[2] mask `FF`<br>set 1: `D9`; r[2] mask `FF` | ordered map `0:0, 32767:32767, 32768:-32768, 65535:-1`<br>output: `v*1000` | deg |
| A0/68 | STSPLSFL | `STSPLSFL` | ABSNK12 | `A0 05 68 01 F2` | `68`; r[2] mask `02` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A0/68 | STSPLSFR | `STSPLSFR` | ABSNK12 | `A0 05 68 01 F2` | `68`; r[2] mask `01` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A0/68 | STSPLSRL | `STSPLSRL` | ABSNK12 | `A0 05 68 01 F2` | `68`; r[2] mask `08` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A0/68 | STSPLSRR | `STSPLSRR` | ABSNK12 | `A0 05 68 01 F2` | `68`; r[2] mask `04` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A0/B4 | RIGHT FRONT TCS NORMALLY OPEN SOLENOID | `SV1` | ABSNK12 | `A0 05 B4 01 A6` | `B4`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/B4 | LEFT FRONT TCS NORMALLY OPEN SOLENOID | `SV2` | ABSNK12 | `A0 05 B4 01 A6` | `B4`; r[2] mask `02` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/4F | SENSOR SUPPLY | `SVCC` | ABSNK12 | `A0 05 4F 01 0B` | `4F`; r[2] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A0/AE | SENSOR SUPPLY | `SVCC` | ABSNK12 | `A0 05 AE 01 AC` | `AE`; r[2] mask `FF` | `0.0193125*x`<br>output: `v*1000` | V |
| A0/49 | TCFC | `TCFC` | ABSNK12 | `A0 05 49 01 11` | `49`; r[2] mask `FF` | `x`<br>0=Normal; 1=RETARD; 2=ALL Cut; {3..255}=/N/ | — |
| A0/4A | INHIBIT FLAG STATUS FROM PCM | `TCINH` | ABSNK12 | `A0 05 4A 01 10` | `4A`; r[2] mask `FF` | `x`<br>0=ALLOWED; {1..254}=/N/; 255=INHIBITED | — |
| A0/41 | TCS OFF LIGHT | `TCSOFF` | ABSNK12 | `A0 05 41 01 19` | `41`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/42 | TCS RELAY | `TCSRSTS` | ABSNK12 | `A0 05 42 01 18` | `42`; r[2] mask `04` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/56 | TCS SWITCH | `TCSSW` | ABSNK12 | `A0 05 56 01 04` | `56`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/41 | TCS INDICATOR | `TCSWL` | ABSNK12 | `A0 05 41 01 19` | `41`; r[2] mask `08` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/60 | SUB THROTTLE POSITION SENSOR | `TH2SNS` | ABSNK12 | `A0 05 60 01 FA` | `60`; r[2] mask `FF` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.4393*x+(-11.203)`<br>output: `v*1000` | 1: V<br>2: deg |
| A0/53 | TP OFFSET | `THOFS` | ABSNK12 | `A0 05 53 01 07` | `53`; r[2] mask `FF` | 1: `2*x`<br>output: `v*1000`<br>2: `0.1*x`<br>output: `v*1000` | 1: deg<br>2: V |
| A0/42 | THROTTLE MOTOR RELAY | `THRSTS` | ABSNK12 | `A0 05 42 01 18` | `42`; r[2] mask `10` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/5E | THROTTLE | `THRTLST` | ABSNK12 | `A0 05 5E 01 FC` | `5E`; r[2] mask `08` | `x`<br>0=OPEN; {1..2}=CLOSED; 4=CLOSED; 8=CLOSED; 16=CLOSED; 32=CLOSED; 64=CLOSED; 128=CLOSED; 255=CLOSED | — |
| A0/52<br>A0/53 | THROTTLE ANGLE SENSOR | `THSNS` | ABSNK12 | `A0 05 52 01 08`<br>`A0 05 53 01 07` | set 1: `52`; r[2] mask `FF`<br>set 2: `53`; r[2] mask `FF`; PID `THOFS` | 1: `0.1*x`<br>output: `v*1000`<br>2: `2*x+(2)*y+(0); y=0`<br>output: `v*1000` | 1: V<br>2: deg |
| A0/52 | THROTTLE ANGLE SENSOR | `THSNS` | ABSNK12 | `A0 05 52 01 08` | `52`; r[2] mask `FF` | 1: `0.0195*x`<br>output: `v*1000`<br>2: `0.3906*x+(-9.375)`<br>output: `v*1000` | 1: V<br>2: deg |
| A0/E7 | THROTTLE ANGLE SENSOR | `THSNS` | ABSNK12 | `A0 05 E7 01 73` | `E7`; r[2] mask `FF` | ordered map `0:0, 0:0, 0:0, 1:1, 127:127, 128:-127, 255:-1`<br>output: `v*1000` | deg |
| A0/57 | TPADLF | `TPADLF` | ABSNK12 | `A0 05 57 01 03` | `57`; r[2] mask `FF` | `4*x` | degC |
| A0/B6 | TPADLR | `TPADLR` | ABSNK12 | `A0 05 B6 01 A4` | `B6`; r[2] mask `FF` | `3.584*x` | degC |
| A0/B6 | TPADLR | `TPADLR` | ABSNK12 | `A0 05 B6 01 A4` | `B6`; r[2] mask `FF` | `4*x` | degC |
| A0/58 | TPADRF | `TPADRF` | ABSNK12 | `A0 05 58 01 02` | `58`; r[2] mask `FF` | `4*x` | degC |
| A0/B7 | TPADRR | `TPADRR` | ABSNK12 | `A0 05 B7 01 A3` | `B7`; r[2] mask `FF` | `3.584*x` | degC |
| A0/B7 | TPADRR | `TPADRR` | ABSNK12 | `A0 05 B7 01 A3` | `B7`; r[2] mask `FF` | `4*x` | degC |
| A0/41 | TSA INDICATOR | `TSAWL` | ABSNK12 | `A0 05 41 01 19` | `41`; r[2] mask `40` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/AD | VIG | `VIG` | ABSNK12 | `A0 05 AD 01 AD` | `AD`; r[2] mask `FF` | `0.078125*x`<br>output: `v*1000` | V |
| A0/51 | THROTTLE POSITION SENSOR REFERENCE | `VREFFI` | ABSNK12 | `A0 05 51 01 09` | `51`; r[2] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A0/63 | WEN TERMINAL STATUS | `WENSTS` | ABSNK12 | `A0 05 63 01 F7` | `63`; r[2] mask `04` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A0/41 | ABS INDICATOR | `W_LSTS` | ABSNK12 | `A0 05 41 01 19` | `41`; r[2] mask `01` | `x`<br>0=ON; {1..2}=OFF; 4=OFF; 8=OFF; 16=OFF; 32=OFF; 64=OFF; 128=OFF; 255=OFF | — |
| A0/EA | YAWCALLV | `YAWCALLV` | ABSNK12 | `A0 05 EA 01 70` | `EA`; r[2] mask `0C` | ordered map `0:0, 1:1, 2:2, 3:3` | — |
| A0/5F | YAW RATE DIAGNOSIS | `YDIAG` | ABSNK12 | `A0 05 5F 01 FB` | `5F`; r[2] mask `02` | `x`<br>0=NONE; {1..2}=DETECT; 4=DETECT; 8=DETECT; 16=DETECT; 32=DETECT; 64=DETECT; 128=DETECT; 255=DETECT | — |

| Command | Request payload (hex) | Reply payload (hex) | Byte layout | Bounds |
| --- | --- | --- | --- | --- |
| A0/* | `A0 05 index count cc` | `00 length data... cc` | `r[2..]` = data; one-byte reply `00 04 raw cc`. | Count 1..16; logical provider index. |

| Field | Parsing |
| --- | --- |
| Bytes / offsets | Packet bytes and masks: hex; `q[n]` / `r[n]`: zero-based complete request/reply offsets. |
| Length | `q[1]` / `r[1]` includes the checksum byte. |
| Checksum | `cc = (-sum(previous bytes)) & 0xFF`; complete-frame SUM8 = 0. |
| Single input | `x = (raw & mask) >> ctz(mask)`; `ctz` = trailing zero-bit count. |
| Multiple inputs | Keep address sets separate; byte assembly, signedness and endian order UNKNOWN. |
| Conversion | Signed32 input → binary32 → input-unit normalization → binary32 → equation/map → binary32 → output-unit normalization → binary32 → add/subtract 0.5 by sign → truncate, retain signed low32. |
| Coefficients | Decimal literals reload the original binary32 values. |
| Ordered map | Points remain in order; piecewise interpolation without extrapolation. |
| State notation | `[a..b]`: inclusive interval; `{a..b}`: consecutive integer singleton states. |
| UNKNOWN | No established conversion or field assembly. |
