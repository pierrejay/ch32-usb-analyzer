# CH32H417 - USB 2.0 protocol analyzer

Alex Taradov’s USB analyzer has worked well for me. I wanted to see if I could build a simpler, lower-cost analyzer without an FPGA.

The **CH32H417** handles both capture and streaming. It samples 16 bits per clock at 60 MHz over **UHSIF** and sends the trace to the PC over **SuperSpeed USB**. A USB3250 PHY adds the USB 2.0 receiver for a few euros.

[Two-page overview](docs/overview.pdf) - [KiCad 10 project](hardware/USB3250-Stick.kicad_pro) - [Schematic](docs/schematic.pdf) - [Splitter](#optional-splitter) - [Enclosure](#enclosure) - [B1 prototype](prototypes/)

![CH32H417 analyzer with USB-C on the left and the USB-A device port on the right](docs/render-iso.png)

**Engineering preview - December 2026.** The compact stick is the proposed production design. The B1 prototype is on order. End-to-end capture and streaming still need bench testing. Images are CAD renders.

## One PC, one cable

Plug the device under test (DUT) into USB-A. Connect the stick to a SuperSpeed port on your PC with a full-featured USB-C cable. The PC controls the DUT over USB 2.0, receives the trace over SuperSpeed and supplies 5 V.

![One PC exchanges USB 2.0 traffic with the DUT and receives the SuperSpeed trace](docs/direct-path.png)

## Optional splitter

Use the splitter to observe traffic between the DUT and a separate USB host while recording on your PC.

![The external host controls the DUT. The recording PC receives the trace and supplies power.](docs/split-path.png)

**Plug the splitter directly into the stick before connecting either cable. Unplug both cables before removing it.** The custom plug can carry 5 V while exposed. Use it only with this stick, without an extension cable.

| 28 × 20 mm splitter | Connections |
|:---:|:---|
| [![HOST on the left and MONITOR on the right](splitter/docs/ports.png)](splitter/docs/assembly.png) | **HOST - left**<br>USB 2.0 data between the external host and the DUT.<br><br>**MONITOR - right**<br>The recording PC receives the SuperSpeed trace and supplies 5 V to the stick and the DUT. |

The CH32H417 senses host power through the SBU pins. Firmware can mirror the host’s power cycles on USB-A. The two ports share ground and keep their 5 V rails separate.

[Splitter project](splitter/hardware/Splitter.kicad_pro) - [Schematic](splitter/docs/schematic.pdf) - [STEP](splitter/Splitter.step)

The [splitter case](splitter/docs/enclosure.png) uses one 2.5 × 8 mm countersunk screw for plastic, driven from below. [Base STL](splitter/mech/stl/base.stl) - [Lid STL](splitter/mech/stl/lid.stl) - [Case STEP](splitter/mech/enclosure.step)

## Hardware

| Stick | Specification |
|---|---|
| PCB | 26 × 65 × 1.6 mm, four layers, JLC04161H-7628 |
| Capture | CH32H417WEU6, 16-bit UHSIF at 60 MHz, **120 MB/s** of raw samples even at idle |
| USB 2.0 | High Speed and Full Speed. The USB3250 monitors D+ and D− in non-driving mode. |
| Monitor | USB 3.2 Gen 1, 5 Gbit/s via the HD3SS3220 orientation switch |
| Power | TPS25200 input protection, TPS62A01A 3.3 V buck, TPS2553 DUT power switch |

| Top | Bottom |
|:---:|:---:|
| [![Populated side](docs/render-top.png)](docs/render-top.png) | [![Back with test pads](docs/render-bottom.png)](docs/render-bottom.png) |
| [![Top copper, pours hidden](docs/layout-top.png)](docs/layout-top.png) | [![Bottom copper, pours hidden](docs/layout-bottom.png)](docs/layout-bottom.png) |

[![CH32H417, 33 Ω series resistors and USB3250](docs/render-detail.png)](docs/render-detail.png)

[Board](hardware/USB3250-Stick.kicad_pcb) - [16-bit capture map](docs/capture.csv)

<details>
<summary>Debug header and test points</summary>

| Stick | Signal |
|---|---|
| J6, 1.27 mm | GND, CLK (PB8), DIO (PB9), 3V3_MON. Check probe power direction before connecting pin 4. |
| P5, 2.54 mm | Square pad 1 is GND. Round pad 2 is MARK, sampled on bit 1. |
| SW1 | Pulls PD7 low. Boot behavior depends on firmware. |
| TP5 / TP6 | PHY reset / speed select |
| TP16 / TP17 | WRNF / active-low write enable |
| TP22 / TP11 | Protected monitor supply / switched DUT supply |

J6 and P5 are unpopulated. With the splitter, Q2 pulls PA5 low when host power is present. PA5 high can also mean a direct cable. Enable splitter mode explicitly before using PA5 to control DUT power via PD0.

</details>

## Enclosure

Slide the PCB into either sleeve USB-A first. Both use the same [USB-C end cap](mech/stl/end-cap.stl) and two screws. The assembled case measures 28.8 × 66.83 × 14.7 mm.

![End cap, PCB and sleeve](docs/enclosure-exploded.png)

| USB-C end | USB-A end |
|:---:|:---:|
| ![Status and power windows on the cap](docs/enclosure-usb-c.png) | ![DUT power window and optional MARK wire exit](docs/enclosure-usb-a.png) |

**Standard sleeve** - [STL](mech/stl/sleeve.stl) - [STEP](mech/enclosure.step)<br>
**MARK sleeve** (2 × 3.5 mm wire slot) - [STL](mech/stl/sleeve-mark.stl) - [STEP](mech/enclosure-mark.step)

## B1 prototype

B1 has separate HOST and MON ports. **On B1, HOST powers the DUT.** Firmware is still in development.

[Prepare B1 before first power-up](prototypes/) - [B1 schematic](prototypes/b1-schematic.pdf)

## License

Copyright © 2026 Pierre Jay. The original hardware designs, enclosures and accompanying documentation are licensed under [CERN-OHL-P-2.0](LICENSE) and provided without warranty. Third-party files retain their respective licenses.
