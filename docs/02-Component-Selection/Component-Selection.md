---
title: Component Selection
---

**Table 1: Op Amp**

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
|<img width="200" height="200" alt="MCP6004" src="https://github.com/user-attachments/assets/6a7ad8c6-ad99-470a-b112-e7f20242e0b2" /> <br>\* Option 1.<br>\* MCP6004-I/P Quad Operational Amplifier<br>\* $0.60/each<br>\*[Link to product](https://www.digikey.com/en/products/detail/microchip-technology/MCP6004-I-P/523060)                 | \* Operates on 5V<br>\* Four amplifiers in one<br>\* Low supply current (100 μA per amplifier)<br>\* Rail-to-rail inputs and outputs                                               | \* Maximum Supply Voltage 6V needs regulation from 9V power source <br>\* Lower bandwidth (1 MHz) than the TL974IN (12 MHz)<br>\*Input offset voltage can introduce small measurements errors |
| <img width="200" height="200" alt="TL974IN" src="https://github.com/user-attachments/assets/c6fdefa1-d144-4de3-8a11-81a5f1e29387" /> <br>\* Option 2. <br>\* TL974IN Quad Operational Amplifier <br>\* $1.66/each <br>\* [Link to product](https://www.digikey.com/en/products/detail/texas-instruments/TL974IN/1675406) | \* Works with 5V supply<br>\* Four amplifiers in one <br> \* Higher bandwidth (12 MHz) | * More expensive <br>\* Higher power consumption <br>\*Limited input common mode voltage range                                                       |
|<img width="200" height="200" alt="LM324N" src="https://github.com/user-attachments/assets/3b57f81f-bab1-4d46-a6dc-1afbfa9414f0" /> <br>\* Option 3. <br>\* LM324N Quad Operational Amplifier <br>\* $0.58/each <br>\* [Link to product](https://www.digikey.com/en/products/detail/texas-instruments/LM324N/277627) | \* Operates on 5V<br>\* Four amplifiers in one <br> \* Inexpensive | * Not rail-to-rail <br>\* Input common-mode range does not extend to the positive 5V supply rail <br>\*Higher input bias current (45nA) than the MCP6004 (1pA)                                                       |

**Choice:** Option 1:  MCP6004-I/P Quad Operational Amplifier

**Rationale:** The MCP6004 was selected because it can operate on a 5V power supply and has four Op Amps in one chip, which is enough for the three light sensors in our design. Its rail-to-rail input and output capability allows it to work with signals close to the supply voltage. It also has low power consumption and is less expensive than option two.

<br>
<br>

**Table 2: Light Sensor**

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
|<img width="200" height="200" alt="PDV-P8103" src="https://github.com/user-attachments/assets/7b3fc928-6784-40d7-aba1-716108db69dc" /> <br>\* Option 1.<br>\* PDV-P8103 CdS Photoresistor <br>\* $0.72/each<br>\*[Link to product](https://www.digikey.com/en/products/detail/advanced-photonix/PDV-P8103/480610)  | \* Inexpensive<br>\* High dark resistance (500 kOhms minimum)<br>\* Resistance changes with light exposure                                               | \* Requires a voltage-divider circuit <br>\* Lower minimum dark resistance than option 2<br>\*Ambient Lighting may affect readings |
|<img width="200" height="200" alt="NSL-A95013" src="https://github.com/user-attachments/assets/afd7d758-f4bd-4232-9bcf-e6b3622b88fb" /> <br>\* Option 2. <br>\* NSL-A95013 CdS Photoresistor <br>\* $0.88/each <br>\* [Link to product](https://www.digikey.com/en/products/detail/advanced-photonix/NSL-A95013/26316781) | \* High minimum dark resistance (1.2 MOhms)<br>\* Resistance changes with light exposure <br> \* Good at detecting blocked light | * More expensive than Option 1<br>\* requires a voltage divider circuit <br>\*Ambient lighting may affect readings                                                       |
|<img width="200" height="200" alt="161 CDS Photoresistor" src="https://github.com/user-attachments/assets/56e7dd68-b44c-449e-bd7f-2722f7d5b93c" /><br>\* Option 3. <br>\* Adafruit 161 CdS Photoresistor <br>\* $0.95/each <br>\* [Link to product](https://www.digikey.com/en/products/detail/adafruit-industries-llc/161/7244927?s=N4IgTCBcDaIAQEEAmBDAZgJwK4EsAucAjAGyFwDCSAynAAoAWA9noxgKYDOOHLGIAugF8gA) | \* Simple design<br>\* Through hole installation<br> \* Detects changes in light when sensor is blocked| * Most Expensive<br>\* Low Minimum dark resistance (200 kOhms) <br>\*Light resistance is not listed                                                    |

**Choice:** Option 1: PDV-P8103 Photoresistor

**Rationale:** Option 1 was selected because its resistance changes when exposed to light, allowing the system to detect when food blocks light at different levels in the container. It is affordable, uses through-hole mounting, and can be incorporated into a voltage divider circuit. Since our project uses three light sensors, its lower cost is also beneficial. I will also have access to these in the classroom, so I can get spares or replacements if needed.

<br>
<br>

**Table 3: Voltage Regulator**

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
|<img width="200" height="200" alt="NJM7805FA Voltage Regulator" src="https://github.com/user-attachments/assets/725bf1e8-68aa-40c9-9250-528edd75db14" /> <br>\* Option 1.<br>\* NJM7805FA 5V Linear Voltage Regulator <br>\* $1.85/each<br>\*[Link to product](https://www.digikey.com/en/products/detail/nisshinbo-micro-devices-inc/NJM7805FA/805763)  | \* Fixed 5V Output <br>\* Supports up to 1.5A <br>\* Through Hole Mounting                                              | \* Most expensive<br>\*Lower maximum operating temperature (85 °C) <br>\*Less energy efficient than a switching regulator |
|<img width="200" height="200" alt="MC7805ACTG Voltage Regulator" src="https://github.com/user-attachments/assets/55a4bf72-e221-4df9-a0e8-c4d4c207266c" /> <br>\* Option 2. <br>\* MC7805ACTG 5V Linear Voltage Regultor <br>\* $1.07/each <br>\* [Link to product](https://www.digikey.com/en/products/detail/onsemi/MC7805ACTG/1481210) | \* Fixed 5V output<br>\* Built-in overtemperature and short-circuit protection <br> \* Operating temperature up to 125°C |\*Lower rated output current (1A)  <br>\* Produces heat when reducing 9V to 5V <br>\*Requires external capacitors for recommended operation                                                    |
|<img width="200" height="200" alt="L7805ABV Voltage Regulator" src="https://github.com/user-attachments/assets/4cf55124-54a8-4667-86fd-4a6576737602" /><br>\* Option 3. <br>\* L7805ABV-DG 5V Linear Voltage Regulator <br>\* $1.53/each <br>\* [Link to product](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805ABV-DG/3945936?s=N4IgTCBcDaIDIHYAcAGArAQQEIDUC0AIgOIgC6AvkA) | \* Fixed 5V output<br>\* Supports up to 1.5A<br> \* Overtemperature and short-circuit protection| * More expensive than option 2<br>\* Produces heat when reducing 9V to 5V <br>\*Requires external capacitors for recommended operation                                                    |

**Choice:** Option 3: L7805ABV-DG 5V Linear Voltage Regulator

**Rationale:** Option 3 provides the regulated 5V output the circuit needs while accepting the 9V input from the power adapter. It includes overtemperature and short-circuit protection. Its 1.5A output rating matches our planned power requirements, provided the circuit's total current consumption stays within the limit

<br>
<br>

**Table 4: 9V Power Supply**

| **Solution**                                                                                                                                                                                      | **Pros**                                                                                                                                    | **Cons**                                                                                            |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------- |
|<img width="200" height="200" alt="ADafruit power adapter" src="https://github.com/user-attachments/assets/0c229c06-e549-4dbe-9740-07c74e274db6" /> <br>\* Option 1.<br>\* Adafruit 1448 Adjustable Power Adapter<br>\* $14.95/each<br>\*[Link to product](https://www.digikey.com/en/products/detail/adafruit-industries-llc/1448/10670007)  | \* Adjustable output voltage, including 9V <br>\* Include multiple connector tips <br>\* Can change between center-positive and center negative polarity         | \* Most Expensive<br>\*Only supplies 900 mA at 9V,below the 1A requirement  <br>\*Requires a different jack or connector adapter |
|<img width="200" height="200" alt="LCP 9V" src="https://github.com/user-attachments/assets/a954faee-41b7-469b-8e67-f8e98d549ad2" /> <br>\* Option 2. <br>\* GlobTek WR9HD1000LCP-F(R6B) <br>\* $10.35/each <br>\* [Link to product](https://www.digikey.com/en/products/detail/globtek-inc/WR9HD1000LCP-F-R6B/8598260) | \* Fixed 9V output<br>\* Provides 1A output current <br> \* Less expensive than option 1|\*5.5 x 2.5 mm plug does not match the PJ-102AH jack  <br>\* Not adjustable to other voltages <br>\*Requires a different jack or connector adapter                                                    |
|<img width="206" height="364" alt="31UE8SX03rS _AC_" src="https://github.com/user-attachments/assets/290e2dc0-38f6-4811-a703-e713ccd339f5" /> <br>\* Option 3. <br>\* BestCH 9V 3.0A AC Adapter for EDAC EA10302 EDACPOWER 9VDC 3A 3000mA Switching Mode <br>\* $4.52/each <br>\* [Link to product](https://www.amazon.com/gp/product/B09ZTKTLGW/ref=ox_sc_act_title_1?smid=A2RTFKCMY9PDNC&psc=1) | \* Fixed 9V output<br>\* Rated up to 3A<br> \* Most affordable option| * Longterm reliability unknown<br>\* No datasheet available with this vendor<br>                                                |

**Choice:** Option 3:  BestCH 9V 3A AC Adapter

**Rationale:** The power adapter provides the required 9V and 3A output at a lower cost than the adjustable alternative. It also uses a North American wall plug. Connector Compatibility will be verified before final assembly, and a compatible power jack can be selected if necessary. This is like the adapter distributed in class, which I intend to use.

## How Selected Components Meet the Product Requirements

The selected components help meet several of the team's product requirements. The MCP6004 op-amp and PDV-P8103 photoresistors support requirement 5.3 by allowing the system to detect different food levels and control the amount of food dispensed. The L7806ABV voltage regulator and 9V power supply support requirement 1.1.1 by providing the regulated 5 V needed to operate the subsystem. The voltage regulator also supports requirement 7.1 through its overtemperature and short-circuit protection. Additionally, the affordability of the selected components supports requirement 6.1 by helping reduce the pet feeder's overall manufacturing cost.

## Final Major Component Summary
|Component |Selected Part |Quantity |Purpose |
|---|---|---|---|
|Microcontroller |PIC8F57Q43 |1 |Processes sensor readings and generates the motor control signal |
|Operational amplifier |MCP6004-I/P |1 |Amplifies analog sensor signals with a gain of 2 |
| Light Sensor|PDV-P8103 |3 |Detects empty, low-fill, and high-fill food levels |
| Voltage regulator |L7805ABV |1 |Converts the 9V input to a regulated 5 V output |
|Power supply |9 V, 3 A adapter |1 |Provides input power to the subsystem |

## MCC Configuration
| Pin | Configuration | Purpose |
|---|---|---|
|RA0 |Analog input |Empty Sensor |
|RA1 |Analog input |Low-fill Sensor |
|RA2 |Analog input |High-fill Sensor |
|RC0 |Digital input |Button 1 |
|RC1 |Digital input |Button 2 |
|RC2 |Digital output |Motor control signal |
|RB0 |Digital output |Blue LED |
|RB1 |Digital output |Green LED |

*Note: RB2 and RC3 are alternative connections to the ribbon connector. These pins were included as spare routes on the final PCB but were not used because the primary motor control connection through RC2 worked as intended.
