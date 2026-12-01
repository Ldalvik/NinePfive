# EGR Target Override

Select an EGR valve-lift target of `0–4.99 mm`

| Raw target | Nominal requested lift | After rounding |
| --- | --- | --- |
| `0` | `0.00 mm` | `0.00 mm` |
| `1` | `0.01 mm` | `0.00 mm` |
| `100` | `1.00 mm` | `1.00 mm` |
| `250` | `2.50 mm` | `2.50 mm` |
| `499` | `4.99 mm` | `4.95 mm` |

Command: `2F 01 10 03 HH LL`

2.50mm nomimal requested lift: `2F 01 10 03 00 FA`