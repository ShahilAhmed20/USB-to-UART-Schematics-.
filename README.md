# USB-to-UART Bridge Module

This repository contains the schematic for a USB-to-UART bridge module based on the CP2102-GMR, USB-C input, UART TX/RX and RTS/CTS headers, USB data ESD protection, and power status indication.

- **Schematic:** [USB to UART Schematics.pdf](USB%20to%20UART%20Schematics.pdf)
- **Board version:** V1.0
- **Schematic version:** Schematic1
- **License:** [MIT License](LICENSE)

## Project Features

- CP2102-GMR USB-to-UART bridge
- USB-C receptacle
- TX and RX UART header
- RTS and CTS control header
- USB 5 V bus power
- USB data-line ESD protection
- Power status LEDs
- 3.3 V logic supply

## Bill of Materials

Values and part numbers are taken from the supplied schematic. **Not specified** means the value was not printed on the schematic. Optional LCSC links are for locating parts with equivalent specifications; confirm footprint, package, electrical ratings, and pinout before ordering.

| Ref(s) | Component | Value / specification | Qty | Schematic / manufacturer part number | Optional LCSC search |
|---|---|---|---:|---|---|
| U1 | USB-to-UART bridge IC | CP2102-GMR | 1 | CP2102-GMR | [Search LCSC](https://www.lcsc.com/search?q=CP2102-GMR) |
| U2 | USB-C receptacle | HRO TYPE-C-31-M-12 family | 1 | USB_C_Receptacle_HRO_TYPE-C-31-M-12 | [Search LCSC](https://www.lcsc.com/search?q=HRO%20TYPE-C-31-M-12) |
| D1 | USB ESD protection IC | USB 2.0 line protection | 1 | USBLC6-2SC6 | [Search LCSC](https://www.lcsc.com/search?q=USBLC6-2SC6) |
| U3 | LED | 0805, red, schematic markings show SF-Red | 1 | GBG-S270KGKT / 0805 SF-Red | [Search LCSC](https://www.lcsc.com/search?q=0805%20red%20LED) |
| LED1 | LED | 0805, green based on PCB markings | 1 | 0805-LED[green] | [Search LCSC](https://www.lcsc.com/search?q=0805%20green%20LED) |
| H1 | TX/RX UART header | 4 positions | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=2.54mm%204%20pin%20header) |
| RTS/CTS | Flow-control header | 2 positions | 1 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=2.54mm%202%20pin%20header) |
| R1, R2 | Resistor | 5.1 kΩ | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=5.1kOhm%20resistor) |
| R3, R4 | Resistor | 1 kΩ | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=1kOhm%20resistor) |
| R7, R8 | Resistor | 0 Ω | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=0Ohm%20resistor) |
| C1, C2 | Capacitor | 4.7 µF | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=4.7uF%20capacitor) |
| C3, C4 | Capacitor | 100 nF | 2 | Not specified | [Search LCSC](https://www.lcsc.com/search?q=100nF%20ceramic%20capacitor) |

### Passive Component Totals

| Value | Quantity placed |
|---|---:|
| 5.1 kΩ resistors | 2 |
| 1 kΩ resistors | 2 |
| 0 Ω resistors | 2 |
| 4.7 µF capacitors | 2 |
| 100 nF capacitors | 2 |

## Recommended Before Assembly

1. Verify the **CP2102-GMR package and footprint** (U1) before PCB fabrication.
2. Confirm the USB-C receptacle footprint and mounting arrangement for U2.
3. Confirm the LED types and exact series resistor values for the 5 V and 3.3 V status indicators.
4. Verify the TX/RX and RTS/CTS header pin spacing and pin assignments.
5. Confirm the voltage ratings and PCB packages for every unmarked capacitor and resistor.

## Source

The original one-page schematic is included in this repository: [USB to UART Schematics.pdf](USB%20to%20UART%20Schematics.pdf).
