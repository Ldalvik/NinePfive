| mode/header | Full name | shortname | Layer | Request payload (hex) | Byte layout | Conversion | Unit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A2/72/11:06 | LEFT FRONT INLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD2_LFIVLV` | ABI | `A2 07 72 11 06 01 CD` | `11:06`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:06 | LEFT FRONT OUTLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD2_LFOVLV` | ABI | `A2 07 72 11 06 01 CD` | `11:06`; r[5] mask `02` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:06 | RIGHT FRONT INLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD2_RFIVLV` | ABI | `A2 07 72 11 06 01 CD` | `11:06`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:06 | RIGHT FRONT OUTLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD2_RFOVLV` | ABI | `A2 07 72 11 06 01 CD` | `11:06`; r[5] mask `08` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:06 | REAR INLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD2_RIVLV` | ABI | `A2 07 72 11 06 01 CD` | `11:06`; r[5] mask `10` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:06 | REAR OUTLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD2_ROVLV` | ABI | `A2 07 72 11 06 01 CD` | `11:06`; r[5] mask `20` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | LEFT FRONT INLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_LFIVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | LEFT FRONT OUTLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_LFOVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `02` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | LEFT REAR INLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_LRIVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `10` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | LEFT REAR OUTLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_LROVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `20` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | RIGHT FRONT INLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_RFIVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | RIGHT FRONT OUTLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_RFOVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `08` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | RIGHT REAR INLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_RRIVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `40` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:06 | RIGHT REAR OUTLET SOLENOID ACTIVATION COMMAND STATUS | `ABSVCMD_RROVLV` | ABI | `A2 07 72 10 06 01 CE` | `10:06`; r[5] mask `80` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:07 | LEFT FRONT INLET SOLENOID VALVE | `ABSVFB2_LFIFB` | ABI | `A2 07 72 11 07 01 CC` | `11:07`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:07 | LEFT FRONT OUTLET SOLENOID VALVE | `ABSVFB2_LFOFB` | ABI | `A2 07 72 11 07 01 CC` | `11:07`; r[5] mask `02` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:07 | RIGHT FRONT INLET SOLENOID VALVE | `ABSVFB2_RFIFB` | ABI | `A2 07 72 11 07 01 CC` | `11:07`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:07 | RIGHT FRONT OUTLET SOLENOID VALVE | `ABSVFB2_RFOFB` | ABI | `A2 07 72 11 07 01 CC` | `11:07`; r[5] mask `08` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:07 | REAR INLET SOLENOID VALVE | `ABSVFB2_RIVLV` | ABI | `A2 07 72 11 07 01 CC` | `11:07`; r[5] mask `10` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:07 | REAR OUTLET SOLENOID VALVE | `ABSVFB2_ROVLV` | ABI | `A2 07 72 11 07 01 CC` | `11:07`; r[5] mask `20` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | LEFT FRONT INLET SOLENOID VALVE | `ABSVFB_LFIFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | LEFT FRONT OUTLET SOLENOID VALVE | `ABSVFB_LFOFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `02` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | LEFT REAR INLET SOLENOID VALVE | `ABSVFB_LRIFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `10` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | LEFT REAR OUTLET SOLENOID VALVE | `ABSVFB_LROFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `20` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | RIGHT FRONT INLET SOLENOID VALVE | `ABSVFB_RFIFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | RIGHT FRONT OUTLET SOLENOID VALVE | `ABSVFB_RFOFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `08` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | RIGHT REAR INLET SOLENOID VALVE | `ABSVFB_RRIFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `40` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:07 | RIGHT REAR OUTLET SOLENOID VALVE | `ABSVFB_RROFB` | ABI | `A2 07 72 10 07 01 CD` | `10:07`; r[5] mask `80` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:0B<br>A2/72/31:0B<br>A2/72/32:0B | AT SHIFT POSITION | `ATSFTP` | ABI | `A2 07 72 30 0B 01 A9`<br>`A2 07 72 31 0B 01 A8`<br>`A2 07 72 32 0B 01 A7` | set 1: `30:0B`; r[5] mask `FF`<br>set 1: `31:0B`; r[5] mask `FF`<br>set 1: `32:0B`; r[5] mask `FF` | `x`<br>0=P; 1=R; 2=N; 3=1st; 4=2nd; 5=3rd; 6=4th; 7=5th; 8=6th; 9=7th; 10=8th; [11..255]=N/A | — |
| A2/72/01:02 | CALBSPRT_1 | `CALBSPRT_1` | ABI | `A2 07 72 01 02 01 E1` | `01:02`; r[5] mask `01` | UNKNOWN | UNKNOWN |
| A2/72/01:02 | CALBSPRT_10 | `CALBSPRT_10` | ABI | `A2 07 72 01 02 01 E1` | `01:02`; r[5] mask `10` | UNKNOWN | UNKNOWN |
| A2/72/01:02 | CALBSPRT_2 | `CALBSPRT_2` | ABI | `A2 07 72 01 02 01 E1` | `01:02`; r[5] mask `02` | UNKNOWN | UNKNOWN |
| A2/72/01:02 | CALBSPRT_4 | `CALBSPRT_4` | ABI | `A2 07 72 01 02 01 E1` | `01:02`; r[5] mask `04` | UNKNOWN | UNKNOWN |
| A2/72/01:02 | CALBSPRT_8 | `CALBSPRT_8` | ABI | `A2 07 72 01 02 01 E1` | `01:02`; r[5] mask `08` | UNKNOWN | UNKNOWN |
| A2/72/1F:04 | COMMU_VTM-4 (SUPPORT INFO) | `CAN_4WD_1` | ABI | `A2 07 72 1F 04 01 C1` | `1F:04`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:04 | COMMU_VTM-4 (CONNECTION) | `CAN_4WD_2` | ABI | `A2 07 72 1F 04 01 C1` | `1F:04`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:04 | COMMU_VTM-4 (COMMUNICATION STATUS) | `CAN_4WD_4` | ABI | `A2 07 72 1F 04 01 C1` | `1F:04`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:05 | COMMU_ACC (SUPPORT INFO) | `CAN_ACC_1` | ABI | `A2 07 72 1F 05 01 C0` | `1F:05`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:05 | COMMU_ACC (CONNECTION) | `CAN_ACC_2` | ABI | `A2 07 72 1F 05 01 C0` | `1F:05`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:05 | COMMU_ACC (COMMUNICATION STATUS) | `CAN_ACC_4` | ABI | `A2 07 72 1F 05 01 C0` | `1F:05`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:08 | COMMU_AHB (SUPPORT INFO) | `CAN_AHB_1` | ABI | `A2 07 72 1F 08 01 BD` | `1F:08`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:08 | COMMU_AHB (CONNECTION) | `CAN_AHB_2` | ABI | `A2 07 72 1F 08 01 BD` | `1F:08`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:08 | COMMU_AHB (COMMUNICATION STATUS) | `CAN_AHB_4` | ABI | `A2 07 72 1F 08 01 BD` | `1F:08`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:07 | COMMU_EPB (SUPPORT INFO) | `CAN_EPB_1` | ABI | `A2 07 72 1F 07 01 BE` | `1F:07`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:07 | COMMU_EPB (CONNECTION) | `CAN_EPB_2` | ABI | `A2 07 72 1F 07 01 BE` | `1F:07`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:07 | COMMU_EPB (COMMUNICATION STATUS) | `CAN_EPB_4` | ABI | `A2 07 72 1F 07 01 BE` | `1F:07`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:01 | COMMU_GAUGE (SUPPORT INFO) | `CAN_MET_1` | ABI | `A2 07 72 1F 01 01 C4` | `1F:01`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:01 | COMMU_GAUGE (CONNECTION) | `CAN_MET_2` | ABI | `A2 07 72 1F 01 01 C4` | `1F:01`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:01 | COMMU_GAUGE (COMMUNICATION STATUS) | `CAN_MET_4` | ABI | `A2 07 72 1F 01 01 C4` | `1F:01`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:00 | COMMU_PCM ( SUPPORT INFO ) | `CAN_PCM_1` | ABI | `A2 07 72 1F 00 01 C5` | `1F:00`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:00 | COMMU_PCM (CONNECTION) | `CAN_PCM_2` | ABI | `A2 07 72 1F 00 01 C5` | `1F:00`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:00 | COMMU_PCM (COMMUNICATION STATUS) | `CAN_PCM_4` | ABI | `A2 07 72 1F 00 01 C5` | `1F:00`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:06 | COMMU_STEERING ANGLE S (SUPPORT INFO) | `CAN_SAS_1` | ABI | `A2 07 72 1F 06 01 BF` | `1F:06`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:06 | COMMU_STEERING ANGLE S (CONNECTION) | `CAN_SAS_2` | ABI | `A2 07 72 1F 06 01 BF` | `1F:06`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:06 | COMMU_STEERING ANGLE S (COMMUNICATION STATUS) | `CAN_SAS_4` | ABI | `A2 07 72 1F 06 01 BF` | `1F:06`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:02 | COMMU_AT (SUPPORT INFO) | `CAN_TCM_1` | ABI | `A2 07 72 1F 02 01 C3` | `1F:02`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:02 | COMMU_AT (CONNECTION) | `CAN_TCM_2` | ABI | `A2 07 72 1F 02 01 C3` | `1F:02`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:02 | COMMU_AT (COMMUNICATION STATUS) | `CAN_TCM_4` | ABI | `A2 07 72 1F 02 01 C3` | `1F:02`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/1F:03 | COMMU_YAW RATE/G (SUPPORT INFO) | `CAN_YGS_1` | ABI | `A2 07 72 1F 03 01 C2` | `1F:03`; r[5] mask `01` | `x`<br>0=Not supported; {1..2}=Supported; 4=Supported; 8=Supported; 16=Supported; 32=Supported; 64=Supported; 128=Supported | — |
| A2/72/1F:03 | COMMU_YAW RATE/G (CONNECTION) | `CAN_YGS_2` | ABI | `A2 07 72 1F 03 01 C2` | `1F:03`; r[5] mask `02` | `x`<br>0=NOT CONNECTED; {1..2}=CONNECTED; 4=CONNECTED; 8=CONNECTED; 16=CONNECTED; 32=CONNECTED; 64=CONNECTED; 128=CONNECTED | — |
| A2/72/1F:03 | COMMU_YAW RATE/G (COMMUNICATION STATUS) | `CAN_YGS_4` | ABI | `A2 07 72 1F 03 01 C2` | `1F:03`; r[5] mask `07` | `x`<br>0=N/A; 1=Normal; 2=N/A; 3=Normal; 4=N/A; 5=Failed; 6=N/A; 7=Failed | — |
| A2/72/40:04<br>A2/72/41:04<br>A2/72/42:04<br>A2/72/43:04<br>A2/72/40:05<br>A2/72/41:05<br>A2/72/42:05<br>A2/72/43:05 | LATERAL ACCELERATION SENSOR | `CGLAT` | ABI | `A2 07 72 40 04 01 A0`<br>`A2 07 72 41 04 01 9F`<br>`A2 07 72 42 04 01 9E`<br>`A2 07 72 43 04 01 9D`<br>`A2 07 72 40 05 01 9F`<br>`A2 07 72 41 05 01 9E`<br>`A2 07 72 42 05 01 9D`<br>`A2 07 72 43 05 01 9C` | set 1: `40:04`; r[5] mask `FF`<br>set 1: `41:04`; r[5] mask `FF`<br>set 1: `42:04`; r[5] mask `FF`<br>set 1: `43:04`; r[5] mask `FF`<br>set 2: `40:05`; r[5] mask `FF`; PID `GLATOFS`<br>set 2: `41:05`; r[5] mask `FF`; PID `GLATOFS`<br>set 2: `42:05`; r[5] mask `FF`; PID `GLATOFS`<br>set 2: `43:05`; r[5] mask `FF`; PID `GLATOFS` | `0.02*x+(-0.02)*y+(0); y=0`<br>output: `v*1000000` | G |
| A2/72/40:04<br>A2/72/41:04<br>A2/72/42:04<br>A2/72/43:04 | LATERAL ACCELERATION SENSOR STATUS | `CGLAT_SS` | ABI | `A2 07 72 40 04 01 A0`<br>`A2 07 72 41 04 01 9F`<br>`A2 07 72 42 04 01 9E`<br>`A2 07 72 43 04 01 9D` | set 1: `40:04`; r[5] mask `FF`; PID `CGLAT`<br>set 1: `41:04`; r[5] mask `FF`; PID `CGLAT`<br>set 1: `42:04`; r[5] mask `FF`; PID `CGLAT`<br>set 1: `43:04`; r[5] mask `FF`; PID `CGLAT` | `x`<br>[0..250]=Normal; 254=Sensor Failure; 255=Not Installed | — |
| A2/72/40:08<br>A2/72/41:08<br>A2/72/42:08<br>A2/72/43:08<br>A2/72/40:09<br>A2/72/41:09<br>A2/72/42:09<br>A2/72/43:09 | LONGITUDINAL ACCELERATION SENSOR | `CGLON` | ABI | `A2 07 72 40 08 01 9C`<br>`A2 07 72 41 08 01 9B`<br>`A2 07 72 42 08 01 9A`<br>`A2 07 72 43 08 01 99`<br>`A2 07 72 40 09 01 9B`<br>`A2 07 72 41 09 01 9A`<br>`A2 07 72 42 09 01 99`<br>`A2 07 72 43 09 01 98` | set 1: `40:08`; r[5] mask `FF`<br>set 1: `41:08`; r[5] mask `FF`<br>set 1: `42:08`; r[5] mask `FF`<br>set 1: `43:08`; r[5] mask `FF`<br>set 2: `40:09`; r[5] mask `FF`; PID `GLONOFS`<br>set 2: `41:09`; r[5] mask `FF`; PID `GLONOFS`<br>set 2: `42:09`; r[5] mask `FF`; PID `GLONOFS`<br>set 2: `43:09`; r[5] mask `FF`; PID `GLONOFS` | `0.02*x+(-0.02)*y+(0); y=0`<br>output: `v*1000000` | G |
| A2/72/40:08<br>A2/72/41:08<br>A2/72/42:08<br>A2/72/43:08 | LONGITUDINAL ACCELERATION SENSOR STATUS | `CGLON_SS` | ABI | `A2 07 72 40 08 01 9C`<br>`A2 07 72 41 08 01 9B`<br>`A2 07 72 42 08 01 9A`<br>`A2 07 72 43 08 01 99` | set 1: `40:08`; r[5] mask `FF`; PID `CGLON`<br>set 1: `41:08`; r[5] mask `FF`; PID `CGLON`<br>set 1: `42:08`; r[5] mask `FF`; PID `CGLON`<br>set 1: `43:08`; r[5] mask `FF`; PID `CGLON` | `x`<br>[0..250]=Normal; 254=Sensor Failure; 255=Not Installed | — |
| A2/72/01:00 | CLRSPRT_1 | `CLRSPRT_1` | ABI | `A2 07 72 01 00 01 E3` | `01:00`; r[5] mask `01` | UNKNOWN | UNKNOWN |
| A2/72/01:00 | CLRSPRT_10 | `CLRSPRT_10` | ABI | `A2 07 72 01 00 01 E3` | `01:00`; r[5] mask `10` | UNKNOWN | UNKNOWN |
| A2/72/01:00 | CLRSPRT_2 | `CLRSPRT_2` | ABI | `A2 07 72 01 00 01 E3` | `01:00`; r[5] mask `02` | UNKNOWN | UNKNOWN |
| A2/72/01:00 | CLRSPRT_20 | `CLRSPRT_20` | ABI | `A2 07 72 01 00 01 E3` | `01:00`; r[5] mask `20` | UNKNOWN | UNKNOWN |
| A2/72/01:00 | CLRSPRT_4 | `CLRSPRT_4` | ABI | `A2 07 72 01 00 01 E3` | `01:00`; r[5] mask `04` | UNKNOWN | UNKNOWN |
| A2/72/01:00 | CLRSPRT_40 | `CLRSPRT_40` | ABI | `A2 07 72 01 00 01 E3` | `01:00`; r[5] mask `40` | UNKNOWN | UNKNOWN |
| A2/72/01:00 | CLRSPRT_8 | `CLRSPRT_8` | ABI | `A2 07 72 01 00 01 E3` | `01:00`; r[5] mask `08` | UNKNOWN | UNKNOWN |
| A2/72/50:01 | CRUISE CANCEL CLUTCH SWITCH STATUS | `CLUTCHSW` | ABI | `A2 07 72 50 01 01 93` | `50:01`; r[5] mask `18` | `x`<br>0=N/A; 1=OFF; 2=N/A; 3=ON | — |
| A2/72/50:01 | SUPPORT INFORMATION OF CRUISE CANCEL CLUTCH SWITCH STATUS | `CLUTCHSW_SP` | ABI | `A2 07 72 50 01 01 93` | `50:01`; r[5] mask `08` | `x`<br>0=Not supported; 1=Supported | — |
| A2/72/10:0C<br>A2/72/11:0C | LEFT FRONT WHEEL SPEED PULSE COUNTER | `CNTPLSLF` | ABI | `A2 07 72 10 0C 01 C8`<br>`A2 07 72 11 0C 01 C7` | set 1: `10:0C`; r[5] mask `FF`<br>set 1: `11:0C`; r[5] mask `FF` | `x` | — |
| A2/72/10:0E<br>A2/72/11:0E | LEFT REAR WHEEL SPEED PULSE COUNTER | `CNTPLSLR` | ABI | `A2 07 72 10 0E 01 C6`<br>`A2 07 72 11 0E 01 C5` | set 1: `10:0E`; r[5] mask `FF`<br>set 1: `11:0E`; r[5] mask `FF` | `x` | — |
| A2/72/10:0D<br>A2/72/11:0D | RIGHT FRONT WHEEL SPEED PULSE COUNTER | `CNTPLSRF` | ABI | `A2 07 72 10 0D 01 C7`<br>`A2 07 72 11 0D 01 C6` | set 1: `10:0D`; r[5] mask `FF`<br>set 1: `11:0D`; r[5] mask `FF` | `x` | — |
| A2/72/10:0F<br>A2/72/11:0F | RIGHT REAR WHEEL SPEED PULSE COUNTER | `CNTPLSRR` | ABI | `A2 07 72 10 0F 01 C5`<br>`A2 07 72 11 0F 01 C4` | set 1: `10:0F`; r[5] mask `FF`<br>set 1: `11:0F`; r[5] mask `FF` | `x` | — |
| A2/72/40:02<br>A2/72/41:02<br>A2/72/42:02<br>A2/72/43:02<br>A2/72/40:03<br>A2/72/41:03<br>A2/72/42:03<br>A2/72/43:03 | YAW RATE SENSOR | `CRYAW` | ABI | `A2 07 72 40 02 01 A2`<br>`A2 07 72 41 02 01 A1`<br>`A2 07 72 42 02 01 A0`<br>`A2 07 72 43 02 01 9F`<br>`A2 07 72 40 03 01 A1`<br>`A2 07 72 41 03 01 A0`<br>`A2 07 72 42 03 01 9F`<br>`A2 07 72 43 03 01 9E` | set 1: `40:02`; r[5] mask `FF`<br>set 1: `41:02`; r[5] mask `FF`<br>set 1: `42:02`; r[5] mask `FF`<br>set 1: `43:02`; r[5] mask `FF`<br>set 2: `40:03`; r[5] mask `FF`; PID `RYAWOFS`<br>set 2: `41:03`; r[5] mask `FF`; PID `RYAWOFS`<br>set 2: `42:03`; r[5] mask `FF`; PID `RYAWOFS`<br>set 2: `43:03`; r[5] mask `FF`; PID `RYAWOFS` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | deg/s |
| A2/72/40:02<br>A2/72/41:02<br>A2/72/42:02<br>A2/72/43:02 | YAW RATE SENSOR STATUS | `CRYAW_SS` | ABI | `A2 07 72 40 02 01 A2`<br>`A2 07 72 41 02 01 A1`<br>`A2 07 72 42 02 01 A0`<br>`A2 07 72 43 02 01 9F` | set 1: `40:02`; r[5] mask `FF`; PID `CRYAW`<br>set 1: `41:02`; r[5] mask `FF`; PID `CRYAW`<br>set 1: `42:02`; r[5] mask `FF`; PID `CRYAW`<br>set 1: `43:02`; r[5] mask `FF`; PID `CRYAW` | `x`<br>[0..250]=Normal; 254=Sensor Failure; 255=Not Installed | — |
| A2/72/41:06<br>A2/72/41:07 | STEERING ANGLE (CAN) | `CSTRCNT` | ABI | `A2 07 72 41 06 01 9D`<br>`A2 07 72 41 07 01 9C` | set 1: `41:06`; r[5] mask `FF`<br>set 2: `41:07`; r[5] mask `FF`; PID `STROFS` | `9*x+(-9)*y+(0); y=0`<br>output: `v*1000` | deg |
| A2/72/43:0B<br>A2/72/43:0C<br>A2/72/44:0B<br>A2/72/44:0C<br>A2/72/43:0D<br>A2/72/43:0E<br>A2/72/44:0D<br>A2/72/44:0E | STEERING ANGLE (CAN) | `CSTRCNT2` | ABI | `A2 07 72 43 0B 01 96`<br>`A2 07 72 43 0C 01 95`<br>`A2 07 72 44 0B 01 95`<br>`A2 07 72 44 0C 01 94`<br>`A2 07 72 43 0D 01 94`<br>`A2 07 72 43 0E 01 93`<br>`A2 07 72 44 0D 01 93`<br>`A2 07 72 44 0E 01 92` | set 1: `43:0B`; r[5] mask `FF`; PID `CSTRCNT2(H)`<br>set 1: `43:0C`; r[5] mask `FF`; PID `CSTRCNT2(L)`<br>set 1: `44:0B`; r[5] mask `FF`; PID `CSTRCNT2(H)`<br>set 1: `44:0C`; r[5] mask `FF`; PID `CSTRCNT2(L)`<br>set 2: `43:0D`; r[5] mask `FF`; PID `STROFS2(H)`<br>set 2: `43:0E`; r[5] mask `FF`; PID `STROFS2(L)`<br>set 2: `44:0D`; r[5] mask `FF`; PID `STROFS2(H)`<br>set 2: `44:0E`; r[5] mask `FF`; PID `STROFS2(L)` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | deg |
| A2/72/43:0B<br>A2/72/43:0C | STEERING ANGLE SENSOR STATUS(CAN) | `CSTRCNT2_SS` | ABI | `A2 07 72 43 0B 01 96`<br>`A2 07 72 43 0C 01 95` | set 1: `43:0B`; r[5] mask `FF`; PID `CSTRCNT2(H)`<br>set 1: `43:0C`; r[5] mask `FF`; PID `CSTRCNT2(L)` | `x`<br>[0..2250]=Normal; 65534=Sensor Failure; 65535=Not Installed | — |
| A2/72/40:06<br>A2/72/40:07 | STEERING ANGLE (CAN) | `CSTRCNT_1` | ABI | `A2 07 72 40 06 01 9E`<br>`A2 07 72 40 07 01 9D` | set 1: `40:06`; r[5] mask `FF`; PID `STRCNT`<br>set 2: `40:07`; r[5] mask `FF`; PID `STROFS` | `9*x+(-9)*y+(0); y=0`<br>output: `v*1000` | deg |
| A2/72/41:06 | STEERING ANGLE SENSOR STATUS(CAN) | `CSTRCNT_SS` | ABI | `A2 07 72 41 06 01 9D` | `41:06`; r[5] mask `FF`; PID `CSTRCNT` | `x`<br>[0..250]=Normal; 254=Sensor Failure | — |
| A2/72/30:0C<br>A2/72/31:0C<br>A2/72/32:0C | CVT SHIFT POSITION | `CVTSFTP` | ABI | `A2 07 72 30 0C 01 A8`<br>`A2 07 72 31 0C 01 A7`<br>`A2 07 72 32 0C 01 A6` | set 1: `30:0C`; r[5] mask `FF`<br>set 1: `31:0C`; r[5] mask `FF`<br>set 1: `32:0C`; r[5] mask `FF` | `x`<br>0=P; 1=R; 2=N; 3=D; 4=S; 5=L; [6..255]=N/A | — |
| A2/72/53:05<br>A2/72/53:06 | Set Wheel Size | `DWS_INCH` | ABI | `A2 07 72 53 05 01 8C`<br>`A2 07 72 53 06 01 8B` | set 1: `53:05`; r[5] mask `FF`; PID `DWS_INCH(H)`<br>set 1: `53:06`; r[5] mask `FF`; PID `DWS_INCH(L)` | `x` | — |
| A2/72/53:07<br>A2/72/53:08 | Support Wheel Size | `DWS_SPRTINCH` | ABI | `A2 07 72 53 07 01 8A`<br>`A2 07 72 53 08 01 89` | set 1: `53:07`; r[5] mask `FF`; PID `DWS_SPRTINCH(H)`<br>set 1: `53:08`; r[5] mask `FF`; PID `DWS_SPRTINCH(L)` | `x` | — |
| A2/72/30:04<br>A2/72/31:04 | ENGINE TORQUE | `ENGTQ` | ABI | `A2 07 72 30 04 01 B0`<br>`A2 07 72 31 04 01 AF` | set 1: `30:04`; r[5] mask `FF`<br>set 1: `31:04`; r[5] mask `FF` | `0.2*x+(-25.6)`<br>unit normalization: identity (unsupported) | kgf_m |
| A2/72/20:00 | ENGINE TORQUE | `ENGTQA` | ABI | `A2 07 72 20 00 01 C4` | `20:00`; r[5] mask `FF` | `0.2*x+(-25.6)`<br>unit normalization: identity (unsupported) | kgf_m |
| A2/72/40:05<br>A2/72/41:05<br>A2/72/42:05<br>A2/72/43:05<br>A2/72/44:05 | LATERAL G SENSOR OFFSET | `GLATOFS` | ABI | `A2 07 72 40 05 01 9F`<br>`A2 07 72 41 05 01 9E`<br>`A2 07 72 42 05 01 9D`<br>`A2 07 72 43 05 01 9C`<br>`A2 07 72 44 05 01 9B` | set 1: `40:05`; r[5] mask `FF`<br>set 1: `41:05`; r[5] mask `FF`<br>set 1: `42:05`; r[5] mask `FF`<br>set 1: `43:05`; r[5] mask `FF`<br>set 1: `44:05`; r[5] mask `FF` | `0.02*x+(-2.5)`<br>output: `v*1000000` | G |
| A2/72/21:02 | LONGITUDINAL ACCELERATION SENSOR OFFSET | `GLNOFS_A` | ABI | `A2 07 72 21 02 01 C1` | `21:02`; r[5] mask `FF` | `0.02*x+(-2.5)`<br>output: `v*1000000` | G |
| A2/72/21:01<br>A2/72/21:02 | LONGITUDINAL ACCELERATION SENSOR | `GLN_A` | ABI | `A2 07 72 21 01 01 C2`<br>`A2 07 72 21 02 01 C1` | set 1: `21:01`; r[5] mask `FF`<br>set 2: `21:02`; r[5] mask `FF`; PID `GLNOFS_A` | `0.02*x+(-0.02)*y+(0); y=0`<br>output: `v*1000000` | G |
| A2/72/40:09<br>A2/72/41:09<br>A2/72/42:09<br>A2/72/43:09<br>A2/72/44:09 | LONGITUDINAL ACCELERATION SENSOR OFFSET | `GLONOFS` | ABI | `A2 07 72 40 09 01 9B`<br>`A2 07 72 41 09 01 9A`<br>`A2 07 72 42 09 01 99`<br>`A2 07 72 43 09 01 98`<br>`A2 07 72 44 09 01 97` | set 1: `40:09`; r[5] mask `FF`<br>set 1: `41:09`; r[5] mask `FF`<br>set 1: `42:09`; r[5] mask `FF`<br>set 1: `43:09`; r[5] mask `FF`<br>set 1: `44:09`; r[5] mask `FF` | `0.02*x+(-2.5)`<br>output: `v*1000000` | G |
| A2/72/50:01 | SUPPORT INFORMATION OF HILL START ASSIST SYSTEM FUNCTION | `HSA_SP` | ABI | `A2 07 72 50 01 01 93` | `50:01`; r[5] mask `01` | `x`<br>0=Not supported; 1=Supported | — |
| A2/72/44:04<br>A2/72/44:05 | LATERAL ACCELERATION SENSOR | `IGLAT` | ABI | `A2 07 72 44 04 01 9C`<br>`A2 07 72 44 05 01 9B` | set 1: `44:04`; r[5] mask `FF`<br>set 2: `44:05`; r[5] mask `FF`; PID `GLATOFS` | `0.02*x+(-0.02)*y+(0); y=0`<br>output: `v*1000000` | G |
| A2/72/44:04 | LATERAL ACCELERATION SENSOR STATUS | `IGLAT_SS` | ABI | `A2 07 72 44 04 01 9C` | `44:04`; r[5] mask `FF`; PID `IGLAT` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/44:08<br>A2/72/44:09 | LONGITUDINAL ACCELERATION SENSOR | `IGLON` | ABI | `A2 07 72 44 08 01 98`<br>`A2 07 72 44 09 01 97` | set 1: `44:08`; r[5] mask `FF`<br>set 2: `44:09`; r[5] mask `FF`; PID `GLONOFS` | `0.02*x+(-0.02)*y+(0); y=0`<br>output: `v*1000000` | G |
| A2/72/44:08 | LONGITUDINAL ACCELERATION SENSOR STATUS | `IGLON_SS` | ABI | `A2 07 72 44 08 01 98` | `44:08`; r[5] mask `FF`; PID `IGLON` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/50:03 | BACK-UP LIGHT SWITCH (Input from CAN) | `INF_HSA2_REVSW` | ABI | `A2 07 72 50 03 01 91` | `50:03`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/50:00 | SUPPORT INFORMATION OF TSA FUNCTION | `INF_TSA` | ABI | `A2 07 72 50 00 01 94` | `50:00`; r[5] mask `01` | `x`<br>0=Not supported; 1=Supported | — |
| A2/72/50:00 | MONITORING STATUS BETWEEN TSA RELAY AND BRAKE LAMP | `INF_TSA_BRKDIAG` | ABI | `A2 07 72 50 00 01 94` | `50:00`; r[5] mask `09` | `x`<br>0=N/A; 1=LOW; 8=N/A; 9=HIGH | — |
| A2/72/50:00 | COMMANDING STATUS TO TSA RELAY | `INF_TSA_BRKDSTS` | ABI | `A2 07 72 50 00 01 94` | `50:00`; r[5] mask `05` | `x`<br>0=N/A; 1=OFF; 4=N/A; 5=ON | — |
| A2/72/50:00 | TSA  INDICATOR | `INF_TSA_TSAWL` | ABI | `A2 07 72 50 00 01 94` | `50:00`; r[5] mask `03` | `x`<br>0=N/A; 1=OFF; 2=N/A; 3=ON | — |
| A2/72/10:05<br>A2/72/11:05 | ABS INDICATOR | `IOBITS-10_ABSWL` | ABI | `A2 07 72 10 05 01 CF`<br>`A2 07 72 11 05 01 CE` | set 1: `10:05`; r[5] mask `10`<br>set 1: `11:05`; r[5] mask `10` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:05 | BRAKE SWITCH | `IOBITS-10_BLSSTS` | ABI | `A2 07 72 10 05 01 CF` | `10:05`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:05<br>A2/72/11:05 | EBD Warning | `IOBITS-10_EBDWL` | ABI | `A2 07 72 10 05 01 CF`<br>`A2 07 72 11 05 01 CE` | set 1: `10:05`; r[5] mask `20`<br>set 1: `11:05`; r[5] mask `20` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:05<br>A2/72/11:05 | FAIL-SAFE RELAY | `IOBITS-10_FSRSTS` | ABI | `A2 07 72 10 05 01 CF`<br>`A2 07 72 11 05 01 CE` | set 1: `10:05`; r[5] mask `04`<br>set 1: `11:05`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:05<br>A2/72/11:05 | PUMP MOTOR RELAY | `IOBITS-10_MTRLSTS` | ABI | `A2 07 72 10 05 01 CF`<br>`A2 07 72 11 05 01 CE` | set 1: `10:05`; r[5] mask `08`<br>set 1: `11:05`; r[5] mask `08` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:05 | SCS | `IOBITS-10_SCSSTS` | ABI | `A2 07 72 10 05 01 CF` | `10:05`; r[5] mask `02` | `x`<br>0=OPEN; {1..2}=SHORT; 4=SHORT; 8=SHORT; 16=SHORT; 32=SHORT; 64=SHORT; 128=SHORT; 255=SHORT | — |
| A2/72/11:14 | BRAKE SWITCH | `IOBITS-11_BLSSTS` | ABI | `A2 07 72 11 14 01 BF` | `11:14`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:14 | BRAKE SWITCH | `IOBITS-11_BLSSTS_WIRE` | ABI | `A2 07 72 11 14 01 BF` | `11:14`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/11:14 | SCS | `IOBITS-11_SCSSTS` | ABI | `A2 07 72 11 14 01 BF` | `11:14`; r[5] mask `02` | `x`<br>0=OPEN; {1..2}=SHORT; 4=SHORT; 8=SHORT; 16=SHORT; 32=SHORT; 64=SHORT; 128=SHORT; 255=SHORT | — |
| A2/72/11:14 | SCS | `IOBITS-11_SCSSTS_WIRE` | ABI | `A2 07 72 11 14 01 BF` | `11:14`; r[5] mask `08` | `x`<br>0=OPEN; {1..2}=SHORT; 4=SHORT; 8=SHORT; 16=SHORT; 32=SHORT; 64=SHORT; 128=SHORT; 255=SHORT | — |
| A2/72/20:04 | CAN COMMUNICATION FROM PCM | `IOBITS-20_PCMRXER` | ABI | `A2 07 72 20 04 01 C0` | `20:04`; r[5] mask `02` | `x`<br>0=Normal; 1=Failed | — |
| A2/72/20:04 | INHIBIT FLAG STATUS FROM PCM | `IOBITS-20_TCINH` | ABI | `A2 07 72 20 04 01 C0` | `20:04`; r[5] mask `01` | `x`<br>0=Normal; 1=INHIBITED | — |
| A2/72/30:03 | VSA/TCS ACTIVE LIGHT | `IOBITS-30_ACTL` | ABI | `A2 07 72 30 03 01 B1` | `30:03`; r[5] mask `40` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:03<br>A2/72/31:03 | BRAKE FLUID LEVEL | `IOBITS-30_BFLST` | ABI | `A2 07 72 30 03 01 B1`<br>`A2 07 72 31 03 01 B0` | set 1: `30:03`; r[5] mask `02`<br>set 1: `31:03`; r[5] mask `02` | `x`<br>0=ENOUGH; {1..2}=LOW; 4=LOW; 8=LOW; 16=LOW; 32=LOW; 64=LOW; 128=LOW; 255=LOW | — |
| A2/72/30:03<br>A2/72/31:03 | VSA OFF SWITCH | `IOBITS-30_OFFSW` | ABI | `A2 07 72 30 03 01 B1`<br>`A2 07 72 31 03 01 B0` | set 1: `30:03`; r[5] mask `04`<br>set 1: `31:03`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:03<br>A2/72/31:03 | PARKING BRAKE | `IOBITS-30_PARKING` | ABI | `A2 07 72 30 03 01 B1`<br>`A2 07 72 31 03 01 B0` | set 1: `30:03`; r[5] mask `01`<br>set 1: `31:03`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:03<br>A2/72/31:03 | STEERING DIAGNOSIS | `IOBITS-30_SDIAG` | ABI | `A2 07 72 30 03 01 B1`<br>`A2 07 72 31 03 01 B0` | set 1: `30:03`; r[5] mask `08`<br>set 1: `31:03`; r[5] mask `08` | `x`<br>0=Normal; {1..2}=Failed; 4=Failed; 8=Failed; 16=Failed; 32=Failed; 64=Failed; 128=Failed; 255=Failed | — |
| A2/72/30:03 | VSA/TCS INDICATOR | `IOBITS-30_VSAWL` | ABI | `A2 07 72 30 03 01 B1` | `30:03`; r[5] mask `20` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:03<br>A2/72/31:03 | YAW/G COMBINE SENSOR DIAGNOSIS | `IOBITS-30_YGDIAG` | ABI | `A2 07 72 30 03 01 B1`<br>`A2 07 72 31 03 01 B0` | set 1: `30:03`; r[5] mask `10`<br>set 1: `31:03`; r[5] mask `10` | `x`<br>0=Normal; 1=Failed | — |
| A2/72/32:03<br>A2/72/33:03 | BRAKE FLUID LEVEL | `IOBITS-32_BFLST` | ABI | `A2 07 72 32 03 01 AF`<br>`A2 07 72 33 03 01 AE` | set 1: `32:03`; r[5] mask `02`<br>set 1: `33:03`; r[5] mask `02`; PID `IOBITS-33_BFLST` | `x`<br>0=ENOUGH; {1..2}=LOW; 4=LOW; 8=LOW; 16=LOW; 32=LOW; 64=LOW; 128=LOW; 255=LOW | — |
| A2/72/32:03<br>A2/72/33:03 | BRAKE INDICATOR | `IOBITS-32_BRSYSWL` | ABI | `A2 07 72 32 03 01 AF`<br>`A2 07 72 33 03 01 AE` | set 1: `32:03`; r[5] mask `20`<br>set 1: `33:03`; r[5] mask `20`; PID `IOBITS-33_BRSYSWL` | `x`<br>0=OFF,  1=ON | — |
| A2/72/32:03 | PARKING BRAKE | `IOBITS-32_PARKING` | ABI | `A2 07 72 32 03 01 AF` | `32:03`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/44:02<br>A2/72/44:03 | YAW RATE SENSOR | `IRYAW` | ABI | `A2 07 72 44 02 01 9E`<br>`A2 07 72 44 03 01 9D` | set 1: `44:02`; r[5] mask `FF`<br>set 2: `44:03`; r[5] mask `FF`; PID `RYAWOFS` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | deg/s |
| A2/72/44:02 | YAW RATE SENSOR STATUS | `IRYAW_SS` | ABI | `A2 07 72 44 02 01 9E` | `44:02`; r[5] mask `FF`; PID `IRYAW` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/10:00<br>A2/72/11:00 | LEFT FRONT WHEEL SPEED | `LFWSDAT` | ABI | `A2 07 72 10 00 01 D4`<br>`A2 07 72 11 00 01 D3` | set 1: `10:00`; r[5] mask `FF`<br>set 1: `11:00`; r[5] mask `FF` | ordered map `0:0, 1:0, 2:0, 3:4.5, 255:382.5`<br>output: `v*100000` | km/h |
| A2/72/10:02<br>A2/72/11:02 | LEFT REAR WHEEL SPEED | `LRWSDAT` | ABI | `A2 07 72 10 02 01 D2`<br>`A2 07 72 11 02 01 D1` | set 1: `10:02`; r[5] mask `FF`<br>set 1: `11:02`; r[5] mask `FF` | ordered map `0:0, 1:0, 2:0, 3:4.5, 255:382.5`<br>output: `v*100000` | km/h |
| A2/72/10:0A<br>A2/72/11:0A | ABS PUMP MOTOR | `MCK` | ABI | `A2 07 72 10 0A 01 CA`<br>`A2 07 72 11 0A 01 C9` | set 1: `10:0A`; r[5] mask `FF`<br>set 1: `11:0A`; r[5] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A2/72/30:06<br>A2/72/31:06<br>A2/72/32:06 | ENGINE SPEED | `NE` | ABI | `A2 07 72 30 06 01 AE`<br>`A2 07 72 31 06 01 AD`<br>`A2 07 72 32 06 01 AC` | set 1: `30:06`; r[5] mask `FF`<br>set 1: `31:06`; r[5] mask `FF`<br>set 1: `32:06`; r[5] mask `FF` | `48*x`<br>output: `v*1000` | RPM |
| A2/72/33:06 | ENGINE SPEED | `NE` | ABI | `A2 07 72 33 06 01 AB` | `33:06`; r[5] mask `FF`; PID `NM` | `100*x`<br>output: `v*1000` | RPM |
| A2/72/20:02 | ENGINE SPEED | `NE_A` | ABI | `A2 07 72 20 02 01 C2` | `20:02`; r[5] mask `FF` | `48*x`<br>output: `v*1000` | RPM |
| A2/72/50:01 | NEUTRAL SWITCH STATUS | `NTRLSW` | ABI | `A2 07 72 50 01 01 93` | `50:01`; r[5] mask `60`; PID `NRTLSW` | `x`<br>0=N/A; 1=OFF; 2=N/A; 3=ON | — |
| A2/72/50:01 | SUPPORT INFORMATION OF NEUTRAL SWITCH STATUS | `NTRLSW_SP` | ABI | `A2 07 72 50 01 01 93` | `50:01`; r[5] mask `20` | `x`<br>0=Not supported; 1=Supported | — |
| A2/72/52:01 | BRAKE BOOSTER PRESSURE SENSOR A | `P1MP` | ABI | `A2 07 72 52 01 01 91` | `52:01`; r[5] mask `FF` | `-0.5*x+(12.5)`<br>output: `v*1000` | kPa |
| A2/72/52:04 | BRAKE BOOSTER PRESSURE SENSOR B | `P2MP` | ABI | `A2 07 72 52 04 01 8E` | `52:04`; r[5] mask `FF` | `-0.5*x+(12.5)`<br>output: `v*1000` | kPa |
| A2/72/51:00<br>A2/72/51:01 | LF BRAKE CALIPER PRESSURE SENSOR | `PCLLF` | ABI | `A2 07 72 51 00 01 93`<br>`A2 07 72 51 01 01 92` | set 1: `51:00`; r[5] mask `FF`<br>set 2: `51:01`; r[5] mask `FF`; PID `PCLOFSLF` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | bar |
| A2/72/51:00 | LF BRAKE CALIPER PRESSURE SENSOR STATUS | `PCLLF_SS` | ABI | `A2 07 72 51 00 01 93` | `51:00`; r[5] mask `FF`; PID `PCLLF` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/51:04<br>A2/72/51:05 | LR BRAKE CALIPER PRESSURE SENSOR | `PCLLR` | ABI | `A2 07 72 51 04 01 8F`<br>`A2 07 72 51 05 01 8E` | set 1: `51:04`; r[5] mask `FF`<br>set 2: `51:05`; r[5] mask `FF`; PID `PCLOFSLR` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | bar |
| A2/72/51:04 | LR BRAKE CALIPER PRESSURE SENSOR STATUS | `PCLLR_SS` | ABI | `A2 07 72 51 04 01 8F` | `51:04`; r[5] mask `FF`; PID `PCLLR` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/51:01 | LF BRAKE CALIPER PRESSURE SENSOR OFFSET | `PCLOFSLF` | ABI | `A2 07 72 51 01 01 92` | `51:01`; r[5] mask `FF` | `1*x+(-25)`<br>output: `v*1000` | bar |
| A2/72/51:05 | LR BRAKE CALIPER PRESSURE SENSOR OFFSET | `PCLOFSLR` | ABI | `A2 07 72 51 05 01 8E` | `51:05`; r[5] mask `FF` | `1*x+(-25)`<br>output: `v*1000` | bar |
| A2/72/51:03 | RF BRAKE CALIPER PRESSURE SENSOR OFFSET | `PCLOFSRF` | ABI | `A2 07 72 51 03 01 90` | `51:03`; r[5] mask `FF` | `1*x+(-25)`<br>output: `v*1000` | bar |
| A2/72/51:07 | RR BRAKE CALIPER PRESSURE SENSOR OFFSET | `PCLOFSRR` | ABI | `A2 07 72 51 07 01 8C` | `51:07`; r[5] mask `FF` | `1*x+(-25)`<br>output: `v*1000` | bar |
| A2/72/51:02<br>A2/72/51:03 | RF BRAKE CALIPER PRESSURE SENSOR | `PCLRF` | ABI | `A2 07 72 51 02 01 91`<br>`A2 07 72 51 03 01 90` | set 1: `51:02`; r[5] mask `FF`<br>set 2: `51:03`; r[5] mask `FF`; PID `PCLOFSRF` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | bar |
| A2/72/51:02 | RF BRAKE CALIPER PRESSURE SENSOR STATUS | `PCLRF_SS` | ABI | `A2 07 72 51 02 01 91` | `51:02`; r[5] mask `FF`; PID `PCLRF` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/51:06<br>A2/72/51:07 | RR BRAKE CALIPER PRESSURE SENSOR | `PCLRR` | ABI | `A2 07 72 51 06 01 8D`<br>`A2 07 72 51 07 01 8C` | set 1: `51:06`; r[5] mask `FF`<br>set 2: `51:07`; r[5] mask `FF`; PID `PCLOFSRR` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | bar |
| A2/72/51:06 | RR BRAKE CALIPER PRESSURE SENSOR STATUS | `PCLRR_SS` | ABI | `A2 07 72 51 06 01 8D` | `51:06`; r[5] mask `FF`; PID `PCLRR` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/40:00<br>A2/72/41:00<br>A2/72/42:00<br>A2/72/43:00<br>A2/72/44:00<br>A2/72/40:01<br>A2/72/41:01<br>A2/72/42:01<br>A2/72/43:01<br>A2/72/44:01 | BRAKE PRESSURE | `PMC` | ABI | `A2 07 72 40 00 01 A4`<br>`A2 07 72 41 00 01 A3`<br>`A2 07 72 42 00 01 A2`<br>`A2 07 72 43 00 01 A1`<br>`A2 07 72 44 00 01 A0`<br>`A2 07 72 40 01 01 A3`<br>`A2 07 72 41 01 01 A2`<br>`A2 07 72 42 01 01 A1`<br>`A2 07 72 43 01 01 A0`<br>`A2 07 72 44 01 01 9F` | set 1: `40:00`; r[5] mask `FF`<br>set 1: `41:00`; r[5] mask `FF`<br>set 1: `42:00`; r[5] mask `FF`<br>set 1: `43:00`; r[5] mask `FF`<br>set 1: `44:00`; r[5] mask `FF`<br>set 2: `40:01`; r[5] mask `FF`; PID `PMCOFS`<br>set 2: `41:01`; r[5] mask `FF`; PID `PMCOFS`<br>set 2: `42:01`; r[5] mask `FF`; PID `PMCOFS`<br>set 2: `43:01`; r[5] mask `FF`; PID `PMCOFS`<br>set 2: `44:01`; r[5] mask `FF`; PID `PMCOFS` | `1*x+(-1)*y+(0); y=0`<br>output: `v*1000` | bar |
| A2/72/40:01<br>A2/72/41:01<br>A2/72/42:01<br>A2/72/43:01<br>A2/72/44:01 | MASTER CYLINDER PRESSURE SENSOR OFFSET | `PMCOFS` | ABI | `A2 07 72 40 01 01 A3`<br>`A2 07 72 41 01 01 A2`<br>`A2 07 72 42 01 01 A1`<br>`A2 07 72 43 01 01 A0`<br>`A2 07 72 44 01 01 9F` | set 1: `40:01`; r[5] mask `FF`<br>set 1: `41:01`; r[5] mask `FF`<br>set 1: `42:01`; r[5] mask `FF`<br>set 1: `43:01`; r[5] mask `FF`<br>set 1: `44:01`; r[5] mask `FF` | `1*x+(-25)`<br>output: `v*1000` | bar |
| A2/72/40:00<br>A2/72/41:00<br>A2/72/42:00<br>A2/72/43:00<br>A2/72/44:00 | BRAKE PRESSURE SENSOR STATUS | `PMC_SS` | ABI | `A2 07 72 40 00 01 A4`<br>`A2 07 72 41 00 01 A3`<br>`A2 07 72 42 00 01 A2`<br>`A2 07 72 43 00 01 A1`<br>`A2 07 72 44 00 01 A0` | set 1: `40:00`; r[5] mask `FF`; PID `PMC`<br>set 1: `41:00`; r[5] mask `FF`; PID `PMC`<br>set 1: `42:00`; r[5] mask `FF`; PID `PMC`<br>set 1: `43:00`; r[5] mask `FF`; PID `PMC`<br>set 1: `44:00`; r[5] mask `FF`; PID `PMC` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/30:08<br>A2/72/31:08<br>A2/72/32:08 | INHIBIT FLAG FROM TCM | `PTMST_ATINH` | ABI | `A2 07 72 30 08 01 AC`<br>`A2 07 72 31 08 01 AB`<br>`A2 07 72 32 08 01 AA` | set 1: `30:08`; r[5] mask `04`<br>set 1: `31:08`; r[5] mask `04`<br>set 1: `32:08`; r[5] mask `04` | `x`<br>0=Normal; 1=INHIBITED | — |
| A2/72/30:08<br>A2/72/31:08<br>A2/72/32:08 | CAN COMMUNICATION FROM PCM | `PTMST_PCMRXER` | ABI | `A2 07 72 30 08 01 AC`<br>`A2 07 72 31 08 01 AB`<br>`A2 07 72 32 08 01 AA` | set 1: `30:08`; r[5] mask `02`<br>set 1: `31:08`; r[5] mask `02`<br>set 1: `32:08`; r[5] mask `02` | `x`<br>0=Normal; 1=Failed | — |
| A2/72/30:08<br>A2/72/31:08<br>A2/72/32:08 | INHIBIT FLAG STATUS FROM PCM | `PTMST_TCINH` | ABI | `A2 07 72 30 08 01 AC`<br>`A2 07 72 31 08 01 AB`<br>`A2 07 72 32 08 01 AA` | set 1: `30:08`; r[5] mask `01`<br>set 1: `31:08`; r[5] mask `01`<br>set 1: `32:08`; r[5] mask `01` | `x`<br>0=Normal; 1=INHIBITED | — |
| A2/72/10:11<br>A2/72/11:11 | NUMBER OF FRONT WHEEL SPEED SENSOR ENCODER | `REFPLSFR` | ABI | `A2 07 72 10 11 01 C3`<br>`A2 07 72 11 11 01 C2` | set 1: `10:11`; r[5] mask `FF`<br>set 1: `11:11`; r[5] mask `FF` | `x` | — |
| A2/72/10:12<br>A2/72/11:12 | NUMBER OF REAR WHEEL SPEED SENSOR ENCODER | `REFPLSRR` | ABI | `A2 07 72 10 12 01 C2`<br>`A2 07 72 11 12 01 C1` | set 1: `10:12`; r[5] mask `FF`<br>set 1: `11:12`; r[5] mask `FF` | `x` | — |
| A2/72/30:05<br>A2/72/31:05 | REQUEST ENGINE TORQUE | `REQTQ` | ABI | `A2 07 72 30 05 01 AF`<br>`A2 07 72 31 05 01 AE` | set 1: `30:05`; r[5] mask `FF`<br>set 1: `31:05`; r[5] mask `FF` | `0.2*x+(-25.6)`<br>unit normalization: identity (unsupported) | kgf_m |
| A2/72/20:01 | REQUEST ENGINE TORQUE | `REQTQA` | ABI | `A2 07 72 20 01 01 C3` | `20:01`; r[5] mask `FF` | `0.2*x+(-25.6)`<br>unit normalization: identity (unsupported) | kgf_m |
| A2/72/50:01 | BACK-UP LIGHT SWITCH (Direct Input by harness) | `REVSW` | ABI | `A2 07 72 50 01 01 93` | `50:01`; r[5] mask `06` | `x`<br>0=N/A; 1=OFF; 2=N/A; 3=ON | — |
| A2/72/50:01 | SUPPORT INFORMATION OF BACK LIGHT SWITCH | `REVSW_SP` | ABI | `A2 07 72 50 01 01 93` | `50:01`; r[5] mask `02` | `x`<br>0=Not supported; 1=Supported | — |
| A2/72/10:01<br>A2/72/11:01 | RIGHT FRONT WHEEL SPEED | `RFWSDAT` | ABI | `A2 07 72 10 01 01 D3`<br>`A2 07 72 11 01 01 D2` | set 1: `10:01`; r[5] mask `FF`<br>set 1: `11:01`; r[5] mask `FF` | ordered map `0:0, 1:0, 2:0, 3:4.5, 255:382.5`<br>output: `v*100000` | km/h |
| A2/72/10:03<br>A2/72/11:03 | RIGHT REAR WHEEL SPEED | `RRWSDAT` | ABI | `A2 07 72 10 03 01 D1`<br>`A2 07 72 11 03 01 D0` | set 1: `10:03`; r[5] mask `FF`<br>set 1: `11:03`; r[5] mask `FF` | ordered map `0:0, 1:0, 2:0, 3:4.5, 255:382.5`<br>output: `v*100000` | km/h |
| A2/72/40:03<br>A2/72/41:03<br>A2/72/42:03<br>A2/72/43:03<br>A2/72/44:03 | YAW RATE SENSOR OFFSET | `RYAWOFS` | ABI | `A2 07 72 40 03 01 A1`<br>`A2 07 72 41 03 01 A0`<br>`A2 07 72 42 03 01 9F`<br>`A2 07 72 43 03 01 9E`<br>`A2 07 72 44 03 01 9D` | set 1: `40:03`; r[5] mask `FF`<br>set 1: `41:03`; r[5] mask `FF`<br>set 1: `42:03`; r[5] mask `FF`<br>set 1: `43:03`; r[5] mask `FF`<br>set 1: `44:03`; r[5] mask `FF` | `1*x+(-125)`<br>output: `v*1000` | deg/s |
| A2/72/40:0A<br>A2/72/41:0A<br>A2/72/42:0A<br>A2/72/43:0A<br>A2/72/44:0A | ADJUSTMENT STATUS OF LATERAL ACCELERATION SENSOR | `SCALSTS_SCALGLAT` | ABI | `A2 07 72 40 0A 01 9A`<br>`A2 07 72 41 0A 01 99`<br>`A2 07 72 42 0A 01 98`<br>`A2 07 72 43 0A 01 97`<br>`A2 07 72 44 0A 01 96` | set 1: `40:0A`; r[5] mask `04`<br>set 1: `41:0A`; r[5] mask `04`<br>set 1: `42:0A`; r[5] mask `04`<br>set 1: `43:0A`; r[5] mask `04`<br>set 1: `44:0A`; r[5] mask `04` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A2/72/40:0A<br>A2/72/41:0A<br>A2/72/42:0A<br>A2/72/43:0A<br>A2/72/44:0A | ADJUSTMENT STATUS OF LONGITUDINAL ACCELERATION SENSOR | `SCALSTS_SCALGLON` | ABI | `A2 07 72 40 0A 01 9A`<br>`A2 07 72 41 0A 01 99`<br>`A2 07 72 42 0A 01 98`<br>`A2 07 72 43 0A 01 97`<br>`A2 07 72 44 0A 01 96` | set 1: `40:0A`; r[5] mask `08`<br>set 1: `41:0A`; r[5] mask `08`<br>set 1: `42:0A`; r[5] mask `08`<br>set 1: `43:0A`; r[5] mask `08`<br>set 1: `44:0A`; r[5] mask `08` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A2/72/40:0A<br>A2/72/41:0A<br>A2/72/42:0A<br>A2/72/43:0A<br>A2/72/44:0A | ADJUSTMENT STATUS OF BRAKE PRESSURE SENSOR | `SCALSTS_SCALPMC` | ABI | `A2 07 72 40 0A 01 9A`<br>`A2 07 72 41 0A 01 99`<br>`A2 07 72 42 0A 01 98`<br>`A2 07 72 43 0A 01 97`<br>`A2 07 72 44 0A 01 96` | set 1: `40:0A`; r[5] mask `20`<br>set 1: `41:0A`; r[5] mask `20`<br>set 1: `42:0A`; r[5] mask `20`<br>set 1: `43:0A`; r[5] mask `20`<br>set 1: `44:0A`; r[5] mask `20` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A2/72/40:0A<br>A2/72/41:0A<br>A2/72/42:0A<br>A2/72/43:0A<br>A2/72/44:0A | ADJUSTMENT STATUS OF SAS | `SCALSTS_SCALSTR` | ABI | `A2 07 72 40 0A 01 9A`<br>`A2 07 72 41 0A 01 99`<br>`A2 07 72 42 0A 01 98`<br>`A2 07 72 43 0A 01 97`<br>`A2 07 72 44 0A 01 96` | set 1: `40:0A`; r[5] mask `10`<br>set 1: `41:0A`; r[5] mask `10`<br>set 1: `42:0A`; r[5] mask `10`<br>set 1: `43:0A`; r[5] mask `10`<br>set 1: `44:0A`; r[5] mask `10` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A2/72/40:0A<br>A2/72/41:0A<br>A2/72/42:0A<br>A2/72/43:0A<br>A2/72/44:0A | ADJUSTMENT STATUS OF YAW RATE SENSOR | `SCALSTS_SCALYAW` | ABI | `A2 07 72 40 0A 01 9A`<br>`A2 07 72 41 0A 01 99`<br>`A2 07 72 42 0A 01 98`<br>`A2 07 72 43 0A 01 97`<br>`A2 07 72 44 0A 01 96` | set 1: `40:0A`; r[5] mask `02`<br>set 1: `41:0A`; r[5] mask `02`<br>set 1: `42:0A`; r[5] mask `02`<br>set 1: `43:0A`; r[5] mask `02`<br>set 1: `44:0A`; r[5] mask `02` | `x`<br>0=Not Completed; 1=COMPLETED | — |
| A2/72/01:04 | SFTSPRT_04_1 | `SFTSPRT_04_1` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `01` | UNKNOWN | UNKNOWN |
| A2/72/01:04 | SFTSPRT_04_10 | `SFTSPRT_04_10` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `10` | UNKNOWN | UNKNOWN |
| A2/72/01:04 | SFTSPRT_04_2 | `SFTSPRT_04_2` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `02` | UNKNOWN | UNKNOWN |
| A2/72/01:04 | SFTSPRT_04_20 | `SFTSPRT_04_20` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `20` | UNKNOWN | UNKNOWN |
| A2/72/01:04 | SFTSPRT_04_4 | `SFTSPRT_04_4` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `04` | UNKNOWN | UNKNOWN |
| A2/72/01:04 | SFTSPRT_04_40 | `SFTSPRT_04_40` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `40` | UNKNOWN | UNKNOWN |
| A2/72/01:04 | SFTSPRT_04_8 | `SFTSPRT_04_8` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `08` | UNKNOWN | UNKNOWN |
| A2/72/01:04 | SFTSPRT_04_80 | `SFTSPRT_04_80` | ABI | `A2 07 72 01 04 01 DF` | `01:04`; r[5] mask `80` | UNKNOWN | UNKNOWN |
| A2/72/01:05 | SFTSPRT_05_1 | `SFTSPRT_05_1` | ABI | `A2 07 72 01 05 01 DE` | `01:05`; r[5] mask `01` | UNKNOWN | UNKNOWN |
| A2/72/01:05 | SFTSPRT_05_10 | `SFTSPRT_05_10` | ABI | `A2 07 72 01 05 01 DE` | `01:05`; r[5] mask `10` | UNKNOWN | UNKNOWN |
| A2/72/01:05 | SFTSPRT_05_2 | `SFTSPRT_05_2` | ABI | `A2 07 72 01 05 01 DE` | `01:05`; r[5] mask `02` | UNKNOWN | UNKNOWN |
| A2/72/01:05 | UNKNOWN | `SFTSPRT_05_20` | ABI | `A2 07 72 01 05 01 DE` | `01:05`; r[5] mask `20` | UNKNOWN | UNKNOWN |
| A2/72/01:05 | SFTSPRT_05_4 | `SFTSPRT_05_4` | ABI | `A2 07 72 01 05 01 DE` | `01:05`; r[5] mask `04` | UNKNOWN | UNKNOWN |
| A2/72/01:05 | UNKNOWN | `SFTSPRT_05_40` | ABI | `A2 07 72 01 05 01 DE` | `01:05`; r[5] mask `40` | UNKNOWN | UNKNOWN |
| A2/72/01:05 | SFTSPRT_05_8 | `SFTSPRT_05_8` | ABI | `A2 07 72 01 05 01 DE` | `01:05`; r[5] mask `08` | UNKNOWN | UNKNOWN |
| A2/72/01:09 | Steering Wheel angle sensor Type | `SNS_INF_09_1` | ABI | `A2 07 72 01 09 01 DA` | `01:09`; r[5] mask `01` | UNKNOWN | UNKNOWN |
| A2/72/01:09 | Wheel Speed sensor Type | `SNS_INF_09_2` | ABI | `A2 07 72 01 09 01 DA` | `01:09`; r[5] mask `02` | UNKNOWN | UNKNOWN |
| A2/72/01:07 | SPRTFNC_07_1 | `SPRTFNC_07_1` | ABI | `A2 07 72 01 07 01 DC` | `01:07`; r[5] mask `01` | UNKNOWN | UNKNOWN |
| A2/72/40:06<br>A2/72/40:07 | STEERING ANGLE | `STRCNT` | ABI | `A2 07 72 40 06 01 9E`<br>`A2 07 72 40 07 01 9D` | set 1: `40:06`; r[5] mask `FF`<br>set 2: `40:07`; r[5] mask `FF`; PID `STROFS` | `9*x+(-9)*y+(0); y=0`<br>output: `v*1000` | deg |
| A2/72/42:0B<br>A2/72/42:0C<br>A2/72/42:0D<br>A2/72/42:0E | STEERING ANGLE | `STRCNT2` | ABI | `A2 07 72 42 0B 01 97`<br>`A2 07 72 42 0C 01 96`<br>`A2 07 72 42 0D 01 95`<br>`A2 07 72 42 0E 01 94` | set 1: `42:0B`; r[5] mask `FF`; PID `STRCNT2(H)`<br>set 1: `42:0C`; r[5] mask `FF`; PID `STRCNT2(L)`<br>set 2: `42:0D`; r[5] mask `FF`; PID `STROFS2(H)`<br>set 2: `42:0E`; r[5] mask `FF`; PID `STROFS2(L)` | `1*x+(-1125)`<br>output: `v*1000` | deg |
| A2/72/40:06 | STEERING ANGLE SENSOR STATUS | `STRCNT_SS` | ABI | `A2 07 72 40 06 01 9E` | `40:06`; r[5] mask `FF`; PID `STRCNT` | `x`<br>[0..250]=Normal; 255=Not Installed | — |
| A2/72/40:07<br>A2/72/41:07 | STEERING ANGLE SENSOR OFFSET | `STROFS` | ABI | `A2 07 72 40 07 01 9D`<br>`A2 07 72 41 07 01 9C` | set 1: `40:07`; r[5] mask `FF`<br>set 1: `41:07`; r[5] mask `FF` | `9*x+(-1125)`<br>output: `v*1000` | deg |
| A2/72/42:0D<br>A2/72/42:0E<br>A2/72/43:0D<br>A2/72/43:0E<br>A2/72/44:0D<br>A2/72/44:0E | STEERING ANGLE SENSOR OFFSET | `STROFS2` | ABI | `A2 07 72 42 0D 01 95`<br>`A2 07 72 42 0E 01 94`<br>`A2 07 72 43 0D 01 94`<br>`A2 07 72 43 0E 01 93`<br>`A2 07 72 44 0D 01 93`<br>`A2 07 72 44 0E 01 92` | set 1: `42:0D`; r[5] mask `FF`; PID `STROFS2(H)`<br>set 1: `42:0E`; r[5] mask `FF`; PID `STROFS2(L)`<br>set 1: `43:0D`; r[5] mask `FF`; PID `STROFS2(H)`<br>set 1: `43:0E`; r[5] mask `FF`; PID `STROFS2(L)`<br>set 1: `44:0D`; r[5] mask `FF`; PID `STROFS2(H)`<br>set 1: `44:0E`; r[5] mask `FF`; PID `STROFS2(L)` | `1*x+(-1125)`<br>output: `v*1000` | deg |
| A2/72/10:10<br>A2/72/11:10 | LEFT FRONT WHEEL SPEED SENSOR PULSE | `STSPLS_STPLSLF` | ABI | `A2 07 72 10 10 01 C4`<br>`A2 07 72 11 10 01 C3` | set 1: `10:10`; r[5] mask `01`<br>set 1: `11:10`; r[5] mask `01` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A2/72/10:10<br>A2/72/11:10 | LEFT REAR WHEEL SPEED SENSOR PULSE | `STSPLS_STPLSLR` | ABI | `A2 07 72 10 10 01 C4`<br>`A2 07 72 11 10 01 C3` | set 1: `10:10`; r[5] mask `04`<br>set 1: `11:10`; r[5] mask `04` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A2/72/10:10<br>A2/72/11:10 | RIGHT FRONT WHEEL SPEED SENSOR PULSE | `STSPLS_STPLSRF` | ABI | `A2 07 72 10 10 01 C4`<br>`A2 07 72 11 10 01 C3` | set 1: `10:10`; r[5] mask `02`<br>set 1: `11:10`; r[5] mask `02` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A2/72/10:10<br>A2/72/11:10 | RIGHT REAR WHEEL SPEED SENSOR PULSE | `STSPLS_STPLSRR` | ABI | `A2 07 72 10 10 01 C4`<br>`A2 07 72 11 10 01 C3` | set 1: `10:10`; r[5] mask `08`<br>set 1: `11:10`; r[5] mask `08` | `x`<br>0=LOW; {1..2}=HIGH; 4=HIGH; 8=HIGH; 16=HIGH; 32=HIGH; 64=HIGH; 128=HIGH; 255=HIGH | — |
| A2/72/31:0D | SENSOR SUPPLY | `SVCC` | ABI | `A2 07 72 31 0D 01 A6` | `31:0D`; r[5] mask `FF` | `0.025*x`<br>output: `v*1000` | V |
| A2/72/21:00 | SENSOR SUPPLY | `SVCC_A` | ABI | `A2 07 72 21 00 01 C3` | `21:00`; r[5] mask `FF` | `0.025*x`<br>output: `v*1000` | V |
| A2/72/52:00 | BRAKE BOOSTER PRESSURE SENSOR A VOLTAGE | `SVP1MP` | ABI | `A2 07 72 52 00 01 92` | `52:00`; r[5] mask `FF` | `0.025*x`<br>output: `v*1000` | V |
| A2/72/52:03 | BRAKE BOOSTER PRESSURE SENSOR B VOLTAGE | `SVP2MP` | ABI | `A2 07 72 52 03 01 8F` | `52:03`; r[5] mask `FF` | `0.025*x`<br>output: `v*1000` | V |
| A2/72/30:09<br>A2/72/31:09 | VSA COMMAND TO PCM | `TCFC` | ABI | `A2 07 72 30 09 01 AB`<br>`A2 07 72 31 09 01 AA` | set 1: `30:09`; r[5] mask `FF`<br>set 1: `31:09`; r[5] mask `FF` | `x`<br>0=Normal; 1=Retard; 2=ALL Fuel Cut | — |
| A2/72/30:0A<br>A2/72/31:0A<br>A2/72/32:0A | TRANSMISSION TYPE | `TMTYPE` | ABI | `A2 07 72 30 0A 01 AA`<br>`A2 07 72 31 0A 01 A9`<br>`A2 07 72 32 0A 01 A8` | set 1: `30:0A`; r[5] mask `FF`<br>set 1: `31:0A`; r[5] mask `FF`<br>set 1: `32:0A`; r[5] mask `FF` | `x`<br>0=MT; 1=AT(included Automatic MT and DCT); 2=CVT; [3..254]=N/A; 255=Not supported | — |
| A2/72/54:05<br>A2/72/54:06 | Set Wheel Size | `TPMS_INCH` | ABI | `A2 07 72 54 05 01 8B`<br>`A2 07 72 54 06 01 8A` | set 1: `54:05`; r[5] mask `FF`; PID `TPMS_INCH(H)`<br>set 1: `54:06`; r[5] mask `FF`; PID `TPMS_INCH(L)` | `x` | — |
| A2/72/7C:00 | FL wheel speed at warning F1 | `TPMS_LFWS_F1` | ABI | `A2 07 72 7C 00 01 68` | `7C:00`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/7C:10 | FL wheel speed at warning F2 | `TPMS_LFWS_F2` | ABI | `A2 07 72 7C 10 01 58` | `7C:10`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:00 | FL wheel speed at warning 1 | `TPMS_LFWS_L1` | ABI | `A2 07 72 74 00 01 70` | `74:00`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:10 | FL wheel speed at warning 2 | `TPMS_LFWS_L2` | ABI | `A2 07 72 74 10 01 60` | `74:10`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/70:00 | Low pressure warning 1 caused by | `TPMS_LOW_L1` | ABI | `A2 07 72 70 00 01 74` | `70:00`; r[5] mask `FF` | `x`<br>0=NONE; 1=RFM; [2..3]=DEL; [4..7]=DWS; [8..15]=MSI; [16..31]=FTS; [32..63]=DSL; [64..255]=NONE | — |
| A2/72/70:10 | Low pressure warning  2 caused by | `TPMS_LOW_L2` | ABI | `A2 07 72 70 10 01 64` | `70:10`; r[5] mask `FF` | `x`<br>0=NONE; 1=RFM; [2..3]=DEL; [4..7]=DWS; [8..15]=MSI; [16..31]=FTS; [32..63]=DSL; [64..255]=NONE | — |
| A2/72/7C:02 | RL wheel speed at warning F1 | `TPMS_LRWS_F1` | ABI | `A2 07 72 7C 02 01 66` | `7C:02`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/7C:12 | RL wheel speed at warning F2 | `TPMS_LRWS_F2` | ABI | `A2 07 72 7C 12 01 56` | `7C:12`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:02 | RL wheel speed at warning 1 | `TPMS_LRWS_L1` | ABI | `A2 07 72 74 02 01 6E` | `74:02`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:12 | RL wheel speed at warning 2 | `TPMS_LRWS_L2` | ABI | `A2 07 72 74 12 01 5E` | `74:12`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/54:02<br>A2/72/54:03<br>A2/72/54:04 | INITIALIZED ODOMETER | `TPMS_ODOINIU` | ABI | `A2 07 72 54 02 01 8E`<br>`A2 07 72 54 03 01 8D`<br>`A2 07 72 54 04 01 8C` | set 1: `54:02`; r[5] mask `FF`; PID `TPMS_ODOINIU(H)`<br>set 1: `54:03`; r[5] mask `FF`; PID `TPMS_ODOINIU(H)`<br>set 1: `54:04`; r[5] mask `FF`; PID `TPMS_ODOINIU(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/78:05<br>A2/72/78:06<br>A2/72/78:07 | Milage of Initialization F1 | `TPMS_ODOINIU_F1` | ABI | `A2 07 72 78 05 01 67`<br>`A2 07 72 78 06 01 66`<br>`A2 07 72 78 07 01 65` | set 1: `78:05`; r[5] mask `FF`; PID `TPMS_ODOINIU_F1(H)`<br>set 1: `78:06`; r[5] mask `FF`; PID `TPMS_ODOINIU_F1(M)`<br>set 1: `78:07`; r[5] mask `FF`; PID `TPMS_ODOINIU_F1(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/70:04<br>A2/72/70:05<br>A2/72/70:06 | Milage of Initialization 1 | `TPMS_ODOINIU_L1` | ABI | `A2 07 72 70 04 01 70`<br>`A2 07 72 70 05 01 6F`<br>`A2 07 72 70 06 01 6E` | set 1: `70:04`; r[5] mask `FF`; PID `TPMS_ODOINIU_L1(H)`<br>set 1: `70:05`; r[5] mask `FF`; PID `TPMS_ODOINIU_L1(M)`<br>set 1: `70:06`; r[5] mask `FF`; PID `TPMS_ODOINIU_L1(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/70:14<br>A2/72/70:15<br>A2/72/70:16 | Milage of Initialization 2 | `TPMS_ODOINIU_L2` | ABI | `A2 07 72 70 14 01 60`<br>`A2 07 72 70 15 01 5F`<br>`A2 07 72 70 16 01 5E` | set 1: `70:14`; r[5] mask `FF`; PID `TPMS_ODOINIU_L2(H)`<br>set 1: `70:15`; r[5] mask `FF`; PID `TPMS_ODOINIU_L2(M)`<br>set 1: `70:16`; r[5] mask `FF`; PID `TPMS_ODOINIU_L2(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/78:15<br>A2/72/78:16<br>A2/72/78:17 | Milage of Initialization F2 | `TPMS_ODOINI_F2` | ABI | `A2 07 72 78 15 01 57`<br>`A2 07 72 78 16 01 56`<br>`A2 07 72 78 17 01 55` | set 1: `78:15`; r[5] mask `FF`; PID `TPMS_ODOINIU_F2(H)`<br>set 1: `78:16`; r[5] mask `FF`; PID `TPMS_ODOINIU_F2(M)`<br>set 1: `78:17`; r[5] mask `FF`; PID `TPMS_ODOINIU_F2(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/78:02<br>A2/72/78:03<br>A2/72/78:04 | System Malfunction warning milage F1 | `TPMS_ODO_F1` | ABI | `A2 07 72 78 02 01 6A`<br>`A2 07 72 78 03 01 69`<br>`A2 07 72 78 04 01 68` | set 1: `78:02`; r[5] mask `FF`; PID `TPMS_ODO_F1(H)`<br>set 1: `78:03`; r[5] mask `FF`; PID `TPMS_ODO_F1(M)`<br>set 1: `78:04`; r[5] mask `FF`; PID `TPMS_ODO_F1(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/78:12<br>A2/72/78:13<br>A2/72/78:14 | System Malfunction warning milage F2 | `TPMS_ODO_F2` | ABI | `A2 07 72 78 12 01 5A`<br>`A2 07 72 78 13 01 59`<br>`A2 07 72 78 14 01 58` | set 1: `78:12`; r[5] mask `FF`; PID `TPMS_ODO_F2(H)`<br>set 1: `78:13`; r[5] mask `FF`; PID `TPMS_ODO_F2(M)`<br>set 1: `78:14`; r[5] mask `FF`; PID `TPMS_ODO_F2(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/70:01<br>A2/72/70:02<br>A2/72/70:03 | Milage of warning 1 | `TPMS_ODO_L1` | ABI | `A2 07 72 70 01 01 73`<br>`A2 07 72 70 02 01 72`<br>`A2 07 72 70 03 01 71` | set 1: `70:01`; r[5] mask `FF`; PID `TPMS_ODO_L1(H)`<br>set 1: `70:02`; r[5] mask `FF`; PID `TPMS_ODO_L1(M)`<br>set 1: `70:03`; r[5] mask `FF`; PID `TPMS_ODO_L1(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/70:11<br>A2/72/70:12<br>A2/72/70:13 | Milage of warning 2 | `TPMS_ODO_L2` | ABI | `A2 07 72 70 11 01 63`<br>`A2 07 72 70 12 01 62`<br>`A2 07 72 70 13 01 61` | set 1: `70:11`; r[5] mask `FF`; PID `TPMS_ODO_L2(H)`<br>set 1: `70:12`; r[5] mask `FF`; PID `TPMS_ODO_L2(M)`<br>set 1: `70:13`; r[5] mask `FF`; PID `TPMS_ODO_L2(L)` | `x`<br>output: `v*1000` | Km |
| A2/72/54:0B | OUTSIDE TEMPERATURE | `TPMS_OTMP` | ABI | `A2 07 72 54 0B 01 85` | `54:0B`; r[5] mask `FF` | `1*x+(-50)` | degC |
| A2/72/7C:0E | Outside temperature at warning F1 | `TPMS_OTMP_F1` | ABI | `A2 07 72 7C 0E 01 5A` | `7C:0E`; r[5] mask `FF` | `1*x+(-50)` | degC |
| A2/72/7C:1E | Outside temperature at warning F2 | `TPMS_OTMP_F2` | ABI | `A2 07 72 7C 1E 01 4A` | `7C:1E`; r[5] mask `FF` | `1*x+(-50)` | degC |
| A2/72/74:0E | Outside temperature at warning 1 | `TPMS_OTMP_L1` | ABI | `A2 07 72 74 0E 01 62` | `74:0E`; r[5] mask `FF` | `1*x+(-50)` | degC |
| A2/72/74:1E | Outside temperature at warning 2 | `TPMS_OTMP_L2` | ABI | `A2 07 72 74 1E 01 52` | `74:1E`; r[5] mask `FF` | `1*x+(-50)` | degC |
| A2/72/7C:01 | FR wheel speed at warning F1 | `TPMS_RFWS_F1` | ABI | `A2 07 72 7C 01 01 67` | `7C:01`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/7C:11 | FR wheel speed at warning F2 | `TPMS_RFWS_F2` | ABI | `A2 07 72 7C 11 01 57` | `7C:11`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:01 | FR wheel speed at warning 1 | `TPMS_RFWS_L1` | ABI | `A2 07 72 74 01 01 6F` | `74:01`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:11 | FR wheel speed at warning 2 | `TPMS_RFWS_L2` | ABI | `A2 07 72 74 11 01 5F` | `74:11`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/7C:03 | RR wheel speed at warning F1 | `TPMS_RRWS_F1` | ABI | `A2 07 72 7C 03 01 65` | `7C:03`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/7C:13 | RR wheel speed at warning F2 | `TPMS_RRWS_F2` | ABI | `A2 07 72 7C 13 01 55` | `7C:13`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:03 | RR wheel speed at warning 1 | `TPMS_RRWS_L1` | ABI | `A2 07 72 74 03 01 6D` | `74:03`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/74:13 | RR wheel speed at warning 2 | `TPMS_RRWS_L2` | ABI | `A2 07 72 74 13 01 5D` | `74:13`; r[5] mask `FF` | `x`<br>output: `v*100000` | km/h |
| A2/72/54:07<br>A2/72/54:08 | Support Wheel Size | `TPMS_SPRTINCH` | ABI | `A2 07 72 54 07 01 89`<br>`A2 07 72 54 08 01 88` | set 1: `54:07`; r[5] mask `FF`; PID `TPMS_SPRTINCH(H)`<br>set 1: `54:08`; r[5] mask `FF`; PID `TPMS_SPRTINCH(L)` | `x` | — |
| A2/72/10:08<br>A2/72/11:08 | BATTERY VOLTAGE | `VB` | ABI | `A2 07 72 10 08 01 CC`<br>`A2 07 72 11 08 01 CB` | set 1: `10:08`; r[5] mask `FF`<br>set 1: `11:08`; r[5] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A2/72/21:04 | LONGITUDINAL ACCELERATION SENSOR OFFSET | `VGLNOF_A` | ABI | `A2 07 72 21 04 01 BF` | `21:04`; r[5] mask `FF` | `0.02*x`<br>output: `v*1000` | V |
| A2/72/21:03<br>A2/72/21:04 | INPUT VOLTAGE FROM LONGITUDINAL ACCELERATION SENSOR | `VGLN_A` | ABI | `A2 07 72 21 03 01 C0`<br>`A2 07 72 21 04 01 BF` | set 1: `21:03`; r[5] mask `FF`<br>set 2: `21:04`; r[5] mask `FF`; PID `VGLNOF_A` | `0.02*x`<br>output: `v*1000` | V |
| A2/72/10:09<br>A2/72/11:09 | IG1 | `VIG1` | ABI | `A2 07 72 10 09 01 CB`<br>`A2 07 72 11 09 01 CA` | set 1: `10:09`; r[5] mask `FF`<br>set 1: `11:09`; r[5] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A2/72/52:02 | BRAKE BOOSTER PRESSURE SENSOR A VOLTAGE | `VP1MP` | ABI | `A2 07 72 52 02 01 90` | `52:02`; r[5] mask `FF` | `0.0132*x`<br>output: `v*1000` | V |
| A2/72/52:05 | BRAKE BOOSTER PRESSURE SENSOR B VOLTAGE | `VP2MP` | ABI | `A2 07 72 52 05 01 8D` | `52:05`; r[5] mask `FF` | `0.0132*x`<br>output: `v*1000` | V |
| A2/72/30:00<br>A2/72/31:00<br>A2/72/32:00 | LEFT FRONT TCS NORMALLY CLOSE SOLENOID | `VSAVCMD_LNCVLV` | ABI | `A2 07 72 30 00 01 B4`<br>`A2 07 72 31 00 01 B3`<br>`A2 07 72 32 00 01 B2` | set 1: `30:00`; r[5] mask `02`<br>set 1: `31:00`; r[5] mask `02`<br>set 1: `32:00`; r[5] mask `02` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:00<br>A2/72/31:00<br>A2/72/32:00 | LEFT FRONT TCS NORMALLY OPEN SOLENOID | `VSAVCMD_LNOVLV` | ABI | `A2 07 72 30 00 01 B4`<br>`A2 07 72 31 00 01 B3`<br>`A2 07 72 32 00 01 B2` | set 1: `30:00`; r[5] mask `01`<br>set 1: `31:00`; r[5] mask `01`<br>set 1: `32:00`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:00<br>A2/72/31:00<br>A2/72/32:00 | RIGHT FRONT TCS NORMALLY CLOSE SOLENOID | `VSAVCMD_RNCVLV` | ABI | `A2 07 72 30 00 01 B4`<br>`A2 07 72 31 00 01 B3`<br>`A2 07 72 32 00 01 B2` | set 1: `30:00`; r[5] mask `08`<br>set 1: `31:00`; r[5] mask `08`<br>set 1: `32:00`; r[5] mask `08` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:00<br>A2/72/31:00<br>A2/72/32:00 | RIGHT FRONT TCS NORMALLY OPEN SOLENOID | `VSAVCMD_RNOVLV` | ABI | `A2 07 72 30 00 01 B4`<br>`A2 07 72 31 00 01 B3`<br>`A2 07 72 32 00 01 B2` | set 1: `30:00`; r[5] mask `04`<br>set 1: `31:00`; r[5] mask `04`<br>set 1: `32:00`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:01<br>A2/72/31:01<br>A2/72/32:01 | LEFT FRONT NORMALLY CLOSED VALVE | `VSAVFB_LNCFB` | ABI | `A2 07 72 30 01 01 B3`<br>`A2 07 72 31 01 01 B2`<br>`A2 07 72 32 01 01 B1` | set 1: `30:01`; r[5] mask `02`<br>set 1: `31:01`; r[5] mask `02`<br>set 1: `32:01`; r[5] mask `02` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:01<br>A2/72/31:01<br>A2/72/32:01 | LEFT FRONT NORMALLY OPEN VALVE | `VSAVFB_LNOFB` | ABI | `A2 07 72 30 01 01 B3`<br>`A2 07 72 31 01 01 B2`<br>`A2 07 72 32 01 01 B1` | set 1: `30:01`; r[5] mask `01`<br>set 1: `31:01`; r[5] mask `01`<br>set 1: `32:01`; r[5] mask `01` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:01<br>A2/72/31:01<br>A2/72/32:01 | RIGHT FRONT NORMALLY CLOSED VALVE | `VSAVFB_RNCFB` | ABI | `A2 07 72 30 01 01 B3`<br>`A2 07 72 31 01 01 B2`<br>`A2 07 72 32 01 01 B1` | set 1: `30:01`; r[5] mask `08`<br>set 1: `31:01`; r[5] mask `08`<br>set 1: `32:01`; r[5] mask `08` | `x`<br>0=OFF,  1=ON | — |
| A2/72/30:01<br>A2/72/31:01<br>A2/72/32:01 | RIGHT FRONT NORMALLY OPEN VALVE | `VSAVFB_RNOFB` | ABI | `A2 07 72 30 01 01 B3`<br>`A2 07 72 31 01 01 B2`<br>`A2 07 72 32 01 01 B1` | set 1: `30:01`; r[5] mask `04`<br>set 1: `31:01`; r[5] mask `04`<br>set 1: `32:01`; r[5] mask `04` | `x`<br>0=OFF,  1=ON | — |
| A2/72/10:0B<br>A2/72/11:0B | SOLENOID VALVES | `VSOL` | ABI | `A2 07 72 10 0B 01 C9`<br>`A2 07 72 11 0B 01 C8` | set 1: `10:0B`; r[5] mask `FF`<br>set 1: `11:0B`; r[5] mask `FF` | `0.1*x`<br>output: `v*1000` | V |
| A2/72/31:0E | Z-PHASE | `VSTRZ` | ABI | `A2 07 72 31 0E 01 A5` | `31:0E`; r[5] mask `FF` | `0.02*x`<br>output: `v*1000` | V |
| A2/72/10:04<br>A2/72/11:04 | LEFT FRONT WHEEL SPEED SENSOR | `WSSTS_LFWSSTS` | ABI | `A2 07 72 10 04 01 D0`<br>`A2 07 72 11 04 01 CF` | set 1: `10:04`; r[5] mask `01`<br>set 1: `11:04`; r[5] mask `01` | `x`<br>0=Normal; 1=Failed | — |
| A2/72/10:04<br>A2/72/11:04 | LEFT REAR WHEEL SPEED SENSOR | `WSSTS_LRWSSTS` | ABI | `A2 07 72 10 04 01 D0`<br>`A2 07 72 11 04 01 CF` | set 1: `10:04`; r[5] mask `04`<br>set 1: `11:04`; r[5] mask `04` | `x`<br>0=Normal; 1=Failed | — |
| A2/72/10:04<br>A2/72/11:04 | RIGHT FRONT WHEEL SPEED SENSOR | `WSSTS_RFWSSTS` | ABI | `A2 07 72 10 04 01 D0`<br>`A2 07 72 11 04 01 CF` | set 1: `10:04`; r[5] mask `02`<br>set 1: `11:04`; r[5] mask `02` | `x`<br>0=Normal; 1=Failed | — |
| A2/72/10:04<br>A2/72/11:04 | RIGHT REAR WHEEL SPEED SENSOR | `WSSTS_RRWSSTS` | ABI | `A2 07 72 10 04 01 D0`<br>`A2 07 72 11 04 01 CF` | set 1: `10:04`; r[5] mask `08`<br>set 1: `11:04`; r[5] mask `08` | `x`<br>0=Normal; 1=Failed | — |

| mode/header | Full name | shortname | Layer | Request payload (hex) | Byte layout | Conversion | Unit |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A2/72/00:00 | UNKNOWN | `ECUID1` | ABI | `A2 07 72 00 00 01 E4` | r[5], mask FF | Raw byte; validity-gated | — |
| A2/72/00:01 | UNKNOWN | `ECUID2` | ABI | `A2 07 72 00 01 01 E3` | r[5], mask FF | Raw byte; validity-gated | — |
| A2/72/00:02 | UNKNOWN | `ECUID3` | ABI | `A2 07 72 00 02 01 E2` | r[5], mask FF | Raw byte; validity-gated | — |
| A2/72/00:03 | UNKNOWN | `ECUID4` | ABI | `A2 07 72 00 03 01 E1` | r[5], mask FF | Raw byte; validity-gated | — |
| A2/72/00:04 | UNKNOWN | `ECUID5` | ABI | `A2 07 72 00 04 01 E0` | r[5], mask FF | Raw byte; validity-gated | — |

| mode/header | Full name | shortname | Layer | Request payload (hex) |
| --- | --- | --- | --- | --- |
| A2/72/00:00 | KEEP_AWAKE_MSG | `ABI.tblProtocolProperty` | ABI | `A2 07 72 00 00 01 E4` |

| mode/header | Request payload (hex) | Group | Slots | Last offset | Empty flag | Restriction |
| --- | --- | --- | --- | --- | --- | --- |
| A2/71/00 | `A2 05 71 00 E8` | `00` | 10 | `0x09` | `0x00` | `0x00` |
| A2/71/01 | `A2 05 71 01 E7` | `01` | 16 | `0x0F` | `0x00` | `0x00` |
| A2/71/08 | `A2 05 71 08 E0` | `08` | 32 | `0x1F` | `0x00` | `0x00` |
| A2/71/09 | `A2 05 71 09 DF` | `09` | 16 | `0x0F` | `0x00` | `0x00` |
| A2/71/10 | `A2 05 71 10 D8` | `10` | 19 | `0x12` | `0x00` | `0x00` |
| A2/71/1F | `A2 05 71 1F C9` | `1F` | 16 | `0x0F` | `0x00` | `0x00` |
| A2/71/20 | `A2 05 71 20 C8` | `20` | 5 | `0x04` | `0xFF` | `0x00` |
| A2/71/21 | `A2 05 71 21 C7` | `21` | 5 | `0x04` | `0xFF` | `0x00` |
| A2/71/30 | `A2 05 71 30 B8` | `30` | 13 | `0x0C` | `0x00` | `0x00` |
| A2/71/31 | `A2 05 71 31 B7` | `31` | 15 | `0x0E` | `0xFF` | `0x00` |
| A2/71/33 | `A2 05 71 33 B5` | `33` | 15 | `0x0E` | `0xFF` | `0x00` |
| A2/71/40 | `A2 05 71 40 A8` | `40` | 11 | `0x0A` | `0xFF` | `0x00` |
| A2/71/41 | `A2 05 71 41 A7` | `41` | 11 | `0x0A` | `0xFF` | `0x00` |
| A2/71/42 | `A2 05 71 42 A6` | `42` | 15 | `0x0E` | `0xFF` | `0x00` |
| A2/71/43 | `A2 05 71 43 A5` | `43` | 15 | `0x0E` | `0xFF` | `0x00` |
| A2/71/44 | `A2 05 71 44 A4` | `44` | 15 | `0x0E` | `0x00` | `0x00` |
| A2/71/50 | `A2 05 71 50 98` | `50` | 32 | `0x1F` | `0x00` | `0x00` |
| A2/71/51 | `A2 05 71 51 97` | `51` | 8 | `0x07` | `0xFF` | `0x00` |
| A2/71/54 | `A2 05 71 54 94` | `54` | 16 | `0x0F` | `0x00` | `0x00` |
| A2/71/55 | `A2 05 71 55 93` | `55` | 16 | `0x0F` | `0x00` | `0x00` |
| A2/71/70 | `A2 05 71 70 78` | `70` | 32 | `0x1F` | `0x00` | `0x00` |
| A2/71/74 | `A2 05 71 74 74` | `74` | 32 | `0x1F` | `0x00` | `0x00` |
| A2/71/78 | `A2 05 71 78 70` | `78` | 32 | `0x1F` | `0x00` | `0x00` |
| A2/71/7C | `A2 05 71 7C 6C` | `7C` | 32 | `0x1F` | `0x00` | `0x00` |
| A2/71/90 | `A2 05 71 90 58` | `90` | 28 | `0x1B` | `0x00` | `0xFF` |
| A2/71/97 | `A2 05 71 97 51` | `97` | 32 | `0x1F` | `0x00` | `0xFF` |
| A2/71/98 | `A2 05 71 98 50` | `98` | 10 | `0x09` | `0xFF` | `0xFF` |
| A2/71/99 | `A2 05 71 99 4F` | `99` | 6 | `0x05` | `0xFF` | `0xFF` |
| A2/71/A0 | `A2 05 71 A0 48` | `A0` | 18 | `0x11` | `0x00` | `0xFF` |
| A2/71/A2 | `A2 05 71 A2 46` | `A2` | 18 | `0x11` | `0xFF` | `0xFF` |
| A2/71/A8 | `A2 05 71 A8 40` | `A8` | 20 | `0x13` | `0x00` | `0xFF` |
| A2/71/B0 | `A2 05 71 B0 38` | `B0` | 16 | `0x0F` | `0xFF` | `0xFF` |
| A2/71/C0 | `A2 05 71 C0 28` | `C0` | 24 | `0x17` | `0x00` | `0xFF` |
| A2/71/C8 | `A2 05 71 C8 20` | `C8` | 10 | `0x09` | `0xFF` | `0xFF` |
| A2/71/C9 | `A2 05 71 C9 1F` | `C9` | 6 | `0x05` | `0xFF` | `0xFF` |
| A2/71/D0 | `A2 05 71 D0 18` | `D0` | 18 | `0x11` | `0x00` | `0xFF` |
| A2/71/D2 | `A2 05 71 D2 16` | `D2` | 18 | `0x11` | `0xFF` | `0xFF` |
| A2/71/D8 | `A2 05 71 D8 10` | `D8` | 20 | `0x13` | `0x00` | `0xFF` |
| A2/71/E0 | `A2 05 71 E0 08` | `E0` | 16 | `0x0F` | `0xFF` | `0xFF` |
| A2/71/F4 | `A2 05 71 F4 F4` | `F4` | 132 | `0x83` | `0x00` | `0x00` |
| A2/71/F5 | `A2 05 71 F5 F3` | `F5` | 32 | `0x1F` | `0x00` | `0x00` |
| A2/71/FA | `A2 05 71 FA EE` | `FA` | 32 | `0x1F` | `0x00` | `0xFF` |
| A2/71/FD | `A2 05 71 FD EB` | `FD` | 32 | `0x1F` | `0x00` | `0xFF` |

| mode/header | Full name | shortname | Layer | Request payload (hex) | Reply payload (hex) | Conversion |
| --- | --- | --- | --- | --- | --- | --- |
| A2/73/01 | ReadDTCs | `COMMS.ReadDTCs -&gt; V.GetFaultCodes` | ABI | `A2 05 73 01 E5` | `02 0C 73 page more hi0 lo0 hi1 lo1 hi2 lo2 cc` | Pages 1..15: three unsigned BE16 raw DTCs; zero fill; more=1 when a fourth entry exists. Fresh stored queue starts at page 1. |
| A2/73/00 | UNKNOWN | UNKNOWN | ABI | `A2 05 73 00 E6` | `02 07 73 00 hi lo cc` | One unsigned BE16 raw word. |
| A2/74/selector | INFO74 | `INFO74` | ABI | `A2 05 74 selector cc` | — | Reply layout UNKNOWN. |

| Command | Request payload (hex) | Reply payload (hex) | Byte layout | Bounds |
| --- | --- | --- | --- | --- |
| A2/71/* | `A2 05 71 group cc` | `02 length 71 group data... cc` | `r[4..]` = data; maximum 32 bytes. | Empty/restriction flags apply. |
| A2/72/* | `A2 07 72 group offset count cc` | `02 length 72 group offset data... cc` | `r[5..]` = data; one-byte reply `02 07 72 group offset raw cc`. | Count 0..32; offset+count ≤256; beyond-last bytes = 0. |
| A2/73/* | `A2 05 73 page cc` | `02 0C 73 page more hi0 lo0 hi1 lo1 hi2 lo2 cc` | Three unsigned BE16 raw DTCs; `more=1` when a fourth entry exists. | Fresh stored queue starts at page 1; page &gt;15 zero-fills. |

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
