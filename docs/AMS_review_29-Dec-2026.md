# AMS board Rev C: independent review, 29 December 2026

Method: every IC pin was compared with its datasheet starting from the netlist, not from the earlier review. Then each
system connection, the MCU pin map, part sources, copper and vias. Changes were made, and all checks were run again.

## Result

| Check | Before | After |
|---|---|---|
| ERC | 0 | 0 |
| DRC errors / unconnected / schematic mismatches | 0 / 0 / 0 | 0 / 0 / 0 |
| DRC warnings | 24 | 23 (22 connector outlines at the board edge, 1 header pad size, explained below) |
| Signal vias | 133 | 76 |
| All vias | 470 | 308 |
| TS to LV copper, smallest gap | 10.1 mm | 10.1 mm |
| Shutdown tracks to other copper, smallest gap | 0.54 mm | 0.56 mm |

## Faults found and fixed

1. **eFuse had almost no cooling copper.** TI's layout puts the TPS26625 on RTN copper on both sides, joined by vias. The
   board had 15 mm of thin track. It now has RTN areas on top and bottom with 6 vias.
2. **The whole 5 V rail went through one via.** The regulator now has 3 vias into the 5 V plane.
3. **Watchdog input WDI could float.** TI says it must not float while the watchdog is disabled, which is the case whenever
   the MCU is in reset. Added R86, 10k to ground (team stock).
4. **Shunt CAN could be held dominant in reset.** On the STM32G474, PB6 (CAN2_TX) gets a 5.1k pull-down if PA9 floats high.
   AMS_OK is now on PA9, where its gate resistors hold it low.
5. **Bridge BAT capacitor.** TI asks for 0.22 uF when running from 5 V. C25 changed from 100 nF to 220 nF (team stock).
6. **3.3 V regulator was fed by about 60 mm of thin 5 V track.** Moved, and the 5 V plane now reaches it.
7. **EEPROM capacitor** is 2.3 mm from its pin.

## Requested changes

* **Programming header** is now the 14-pin Samtec FTSH-107 with the same wiring as J15 on charger-distribution. Pads are
  1.02 mm (charger-distribution uses 1.0 mm, the library 1.15 mm): 1.0 mm just fails this board's 0.15 mm ring rule.
* **Fewer layer changes.** Parts were reordered to match the MCU pins, and MCU pins were moved (table below). Both CAN buses,
  the daisy chain and the shutdown path have no vias.
* **The 12 V power and car CAN plugs swapped places** so that the 12 V feed stays on the top layer. Pinouts did not change.

## Every IC

| IC | Pins | Result |
|---|---|---|
| U1 TPS26625 eFuse | 11 | Correct. See "eFuse operation" |
| U2 TPS7B88 5 V | 3 | Correct. 10 uF output is inside the 2.2 to 220 uF range |
| U3 MCP1700 3.3 V | 3 | Correct. 1 uF in and out as specified |
| U4 STM32G474RET6 | 64 | Correct. All supplies connected, each function checked in ST's tables |
| U5 TPS3851 watchdog | 9 | WDI fixed. Timeout about 152 ms. Off until firmware sets WDS high |
| U6 M24C64 EEPROM | 8 | Correct. Write protected until firmware drives WC low |
| U7 BQ79600-Q1 bridge | 16 | Correct for SPI, 5 V supply and ring. C25 fixed |
| U8, U9 TCAN1051HG | 8 each | Correct. Silent pin grounded, RXD goes to 5 V tolerant pins |
| T1 74942302 | 12 | Polarity is consistent with the segment pinout. **Datasheet not re-read:** Wurth's site asks for a CAPTCHA |

MOSFETs, diodes and ESD parts were checked for pin order and voltage. All correct.

### eFuse operation

| Setting | Value | Note |
|---|---|---|
| Switches on above | 8.4 V | off again below 7.7 V |
| Switches off above | 16.7 V | above a full 14.6 V battery |
| Current limit | 0.80 A | expected load is about 0.4 A |
| Overload | limits for about 0.5 s, then retries every 0.5 s | "auto-retry" version |
| Inrush | about 0.12 A over 2.5 ms | |
| SHDN and FLT pins | unconnected | allowed: SHDN pulls itself up |

Both relays drop when 12 V goes. **Changed 30 December 2026:** a startup pulse closes each latch at power-up if its OK signal
is high. Power losses up to about 0.5 s, including eFuse retries, do not restart the pulse, so they cannot clear a trip
(simulated). Turning the power off for about 1 s or more does restart it. Before this change the relays stayed off until reset.

## MCU pin map

Firmware must use this map, not the one in the plan.

| Function | Pin | Change |
|---|---|---|
| Car CAN RX, TX | PA11, PA12 (FDCAN1) | |
| Shunt CAN RX, TX | PB5, PB6 (FDCAN2) | |
| Bridge CS, SCK, MISO, MOSI, FAULT | PA4, PA5, PA6, PA7, PB1 | |
| Bridge ready | PA3 | was PB0 |
| 12 V, hall +, hall -, 5 V sense | PC0, PC1, PC2, PC3 | hall and 12 V order changed |
| Hall overcurrent +, - | PA1, PA2 | were PC8, PC9 |
| IMD PWM | PC6 (TIM3 channel 1) | |
| EEPROM SCL, SDA, WC | PC8, PC9 (I2C3), PB14 | were PA15, PB7, PB2 |
| AMS_OK | PA9 | was PB10 |
| Shutdown in, mid, out | PC7, PA8, PA10 | were PC10, PC11, PC12 |
| IMD OK | PC10 | was PC7 |
| AMS latch, IMD latch | PC11, PC12 | were PD2, PB9 |
| IMD reset, AMS reset | PD2, PB9 | were PC14, PC13 |
| Watchdog WDI, WDS | PB11, PB12 | |
| Status LED | PB13 | was PA0 |
| Programming | PA13, PA14, PB3 | |

Every input that comes from a divided 12 V signal is on a 5 V tolerant pin.

## Current sensors

**Hall sensors: LEM HO 250-S.** The firmware's 3.2 mV/A and 2.5 V zero match this part.

* Pin order matches J5 and J6: 1 supply, 2 ground, 3 output, 4 reference (not used), 5 overcurrent.
* 0.5 to 4.5 V (+/-625 A) becomes 0.3 to 2.7 V at the MCU. An unplugged sensor reads 0 V, so it can be detected.
* **Its overcurrent output trips at about 730 A** (660 to 805 A). The normal limit must come from firmware.
* **A DHAB S/134 will not work here.** It has four pins, no overcurrent output, and stops at +/-200 A.

**IVT-S shunt.** J3 matches its connector: 1 ground, 2 CANH, 3 CANL, 4 supply.

* Supply 5.5 to 40 V, up to 80 mA: fine from the 12 V rail.
* 500 kbit/s by default. Order the **CAN1** version, which has the second 120 ohm resistor inside.

## High current paths

| Path | Copper |
|---|---|
| Shutdown circuit | 1.5 mm, bottom layer, no vias. Thinner only to test points and sense resistors |
| 12 V input to eFuse | 2 mm, top layer, no vias, then a copper area |
| 12 V rail | copper area, 3 vias, plane |
| 5 V rail | copper area, 3 vias, plane |
| Relay coils (33 mA) | 0.4 mm |

No plane is narrower than 0.8 mm anywhere along its path.

## Parts

192 parts: 160 in team stock, 10 on the team list but not stocked, 22 not on the list.
Not on the list: 8 Vishay resistors, 3 Wurth LEDs, SMAJ24CA, TI ESD562 (2), TI BQ79600, Wurth 74942302,
Molex plugs (4), Samtec header, crystal. The full list is in AMS_parts_list.csv.

Mistakes in the team sheet:

* SMAJ18A has LCSC code C148223. That code is the SMAJ24CA, which is the part this board needs.
* 200k and 1k5 have the same Wurth number as 1M.
* 22 pF is listed as 885012006095. This board uses 885012006053. Check which one is in the drawer.

## Accepted as they are

* **Crystal.** Changed on 30 December to the 16 MHz Wurth 830107878109 (12 pF load), the same part as on
  charger-distribution, with 15 pF capacitors. The capacitors are not in stock. Firmware must be set for 16 MHz.
* **Hall reference pin** is not used. Firmware must zero the sensors at start-up, as it does today.
* **Watchdog capacitor.** TI prefers C0G. 47 nF in stock is X7R, so allow for about 130 to 185 ms.

## Not verified

* Nothing has been built or measured.
* Transformer datasheet (above), and whether "functional insulation only" is acceptable.
* The 1x5 hall connector footprint against Molex's drawing.
* Which IMD you have. This board needs the **IR155-3204** (high side PWM). The 3203 would give no PWM reading.
* The daisy chain plugs not fitting any LV connector.
