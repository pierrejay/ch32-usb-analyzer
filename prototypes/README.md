# B1 - CH32H417 bench prototype

Before finalizing the production stick, we want to verify that the CH32H417 can capture the USB3250’s 60 MHz output and stream it over SuperSpeed USB without losing samples at buffer boundaries.

B1 lets us compare **16-bit UHSIF** (the primary capture path) with **12-bit DVP** (the fallback) by configuring one board for each. Separate HOST and MON ports let us test capture and streaming independently.

[Analyzer](../README.md) - [B1 schematic](b1-schematic.pdf) - [UHSIF pin map](../docs/capture.csv) - [DVP pin map](b1-dvp.csv)

## Before first power-up

**Disconnect all cables and the probe. Open CAPTURE on J4 pins 5–6.** B1 ships with both capture paths populated. Choose one per board, remove the indicated resistors and label the board. Keep R47 and R48 on both.

| Capture path | Remove | Keep | Clock input |
|---|---|---|---|
| UHSIF (primary) | R60–R64 | R22, R23, R28, R32 | PC0 via R32 |
| DVP (fallback) | R22, R23, R28, R32 | R60–R64 | PB12 via R63 |

**Never start UHSIF with R63 fitted.** The PHY clock would drive the MCU’s output-enable input and could cause bus contention. Opening CAPTURE only gates writes. On the DVP board, keep UHSIF disabled and start PD10 low.

![B1 capture resistors, viewed from the component side with MON at the bottom](b1-links.png)

The CLK arrow points to R32. The lower labels RX7, RX2, RX1, PCLK and VSYNC identify R62, R61, R60, R63 and R64 respectively. See block 09 of the schematic.

## Bench connections

<p align="center"><img src="b1.png" width="320" alt="B1 with HOST at the upper right, DUT at the upper left and MON at the bottom"></p>

- **MON** powers the analyzer. Check the rails with MON alone before connecting HOST. R20 measures the PHY branch.
- **HOST** supplies the DUT through R19. Both shunts are 20 mΩ.
- **CAPTURE** connects PB0 to the write gate. Check the PHY clock, reset polarity and bus states before arming.

<details>
<summary>Firmware differences between B1 and the stick</summary>

| Signal | B1 | Stick |
|---|---|---|
| Monitor | SuperSpeed or USB 2.0 via R58/R59 | SuperSpeed only |
| VBUS sample, bit 2 | HOST supply | Switched DUT supply |
| Capture control | PB0 through CAPTURE | PB0 directly |
| Fallback | 12-bit DVP after rework | UHSIF only |

DVP retains the receive byte, RXVALID, RXACTIVE, RXERROR and host VBUS status. It drops the line states, MARK and AUX.

</details>

The CH32H417QEU6-R0 evaluation board captured 32,833,536 words in 624 sessions with no mismatches. Only D0 toggled, with a nominal 60 MHz SPI clock on PF14. B1 still needs testing with the real PHY clock on PC0, especially across buffer boundaries.
