---
title: Module's Selected Major Components
---

## Module's Selected Major Components

# Components

## Control LED Array

| Solution | Description | Pros | Cons |
|---|---|---|---|
| [SN74HC595](https://www.digikey.com/en/products/detail/texas-instruments/SN74HC595N/277246) | ![](Shift.png) Option 1: SNx4HC595 — $1.83 each | Can turn on each LED individually. Can control a larger array of LEDs. | Limited LED power available. Must be used with other components to meet design needs. |
| [MOSFET 2N7000](https://www.digikey.com/en/products/detail/dcomponents/2N7000/13575174) | ![](MOSFET.png) Option 2: 2N7000 MOSFETs — $1.09 each | Fewer components means less error prone. Very reliable product. Easy to design and implement. | Less control over individual LEDs. |
| [MOSFET BS170](https://www.digikey.com/en/products/detail/onsemi/BS170/244280) | ![](BS170.png) Option 3: BS170 N-Channel MOSFET — $0.45 each | Through-hole TO-92 package is easy to use on the PCB. Rated for up to 60V and 500mA, providing more current capacity than required by the LED banks. | On-resistance is specified with a higher gate-drive voltage than the PIC output, making it less desirable for direct microcontroller control. |
| [MOSFET 2N7000](https://www.digikey.com/en/products/detail/onsemi/2N7000/244278) | ![](2N7000.png) Option 4: onsemi 2N7000 N-Channel MOSFET | Through-hole package. 60V rating provides substantial voltage margin. Simple low-side switching configuration is compatible with the LED-array design. | Limited current capability compared with larger power MOSFETs. |
| **Selection** | **MOSFET 2N7000** | **Rationale** | Individual MOSFETs will allow the control of a string of LEDs and are rated for the current and voltages needed. The PIC has enough control outputs that the register is unnecessary and overly complicated. |

## LED Array

| Solution | Description | Pros | Cons |
|---|---|---|---|
| [C5SMF-RJF-CT0W0BB2](https://www.digikey.com/en/products/detail/cree-led/C5SMF-RJF-CT0W0BB2/4794052) | ![](RedLED.png) Option 1: C5SMF-RJF-CT0W0BB2 — $0.21 each | Correct form and specs for application. Red can simulate the sunrise/sunset desired for the design. Fairly reliable product that is readily available. | Single LED color selection will not provide enough for the ambient lighting design. Low lumen output. |
| [C5SMF-GJE-CX14Q7T2](https://www.digikey.com/en/products/detail/cree-led/C5SMF-GJE-CX14Q7T2/4794039) | ![](GreenLED.png) Option 2: C5SMF-GJE-CX14Q7T2 — $0.36 each | Correct form and specs for application. Can help create a calming earth-tone mood lighting as designed. | Single LED color selection will not provide enough for the ambient lighting design. Voltage needed is slightly higher than other options. |
| [C5SMF-BJF-CR0U0351](https://www.digikey.com/en/products/detail/cree-led/C5SMF-BJF-CR0U0351/4793781) | ![](BlueLED.png) Option 3: C5SMF-BJF-CR0U0351 — $0.23 each | Correct form and specs for application. Blue light can create an underwater or blue-sky effect when indoors. | Single LED color selection will not provide enough for the ambient lighting design. Lumen output is low. |
| [WP154A4SUREQBFZGC](https://www.digikey.com/en/products/detail/kingbright/WP154A4SUREQBFZGC/3084119) | ![](WP15.png) Option 4: Kingbright WP154A4SUREQBFZGC RGB LED | Red, green, and blue LEDs are integrated into one 5mm through-hole package. Common-cathode configuration allows independent control of all three colors. Red, green, and blue can be mixed to produce multiple colors. | More expensive per LED than the individual Cree LEDs. A single RGB package provides less physical separation of the individual colors. |
| [WP154A4SUREQBFZGW](https://www.digikey.com/en/products/detail/kingbright/WP154A4SUREQBFZGW/2261457) | ![](WP154.png) Option 5: Kingbright WP154A4SUREQBFZGW Diffused RGB LED | Combines red, green, and blue in one 5mm through-hole package. Diffused lens provides more even color mixing and a wider viewing angle. Common-cathode design permits independent control of each color. | Higher cost than the individual LEDs. Integrated RGB package would require a different PCB layout from the selected individual LED design. |
| **Selection** | **All three LEDs will be used** | **Rationale** | Each LED will provide a different color. This will allow for more customization of the resulting color output instead of having only a single color. |

### Power Management

| Solution | Description | Pros | Cons |
|---|---|---|---|
| [LM7805CT](https://www.digikey.com/en/products/detail/rochester-electronics-llc/LM7805CT/12600247) | ![](VoltReg.png) Option 1: 2156-LM7805CT-ND — 5V, 1.5A Linear Voltage Regulator | Provides the required regulated 5V output from the 9V external supply. Through-hole TO-220 package is easy to implement. Product was already tested during the power supply design lab. | Linear regulation dissipates the voltage difference as heat and is less efficient than a switching regulator. |
| [L7805CV](https://www.digikey.com/en/products/detail/stmicroelectronics/L7805CV/585964) | ![](L7805CV.png) Option 2: STMicroelectronics L7805CV — $1.08 each | Fixed 5V output with up to 1.5A current capability. Through-hole TO-220 package. Over-temperature and short-circuit protection. | Linear regulator produces heat when reducing 9V to 5V. Requires external capacitors for proper operation. |
| [UA7805CKCS](https://www.digikey.com/en/products/detail/texas-instruments/UA7805CKCS/521612) | ![](UA7805CKCS.png) Option 3: Texas Instruments UA7805CKCS — $2.54 each | Fixed 5V output with 1.5A current capability. Through-hole TO-220-3 package. Provides over-temperature and reverse-polarity protection. | More expensive than the other 7805 options. Linear design is less efficient than a switching regulator. |
| **Selection** | **LM7805CT** | **Rationale** | The LM7805CT provides the required regulated 5V output from the 9V supply and has sufficient current capability for the control circuitry. The component was previously selected, constructed, and tested during the power supply design lab, reducing design risk for the final project. |

### External Power Supply

| Solution | Description | Pros | Cons |
|---|---|---|---|
| [Advan Tech TP02-0502500](https://www.digikey.com/en/products/detail/advantech-corporation/PSA-A45WM-U/14301869?s=N4IgjCBcoCwBxVAYygMwIYBsDOBTANCAPZQDaIATDAJwCsAbAAwgC6hADgC5QgDKnAJwCWAOwDmIAL6EAtBGggUkDDgLEylRnBitJ0yhoAKAeQDqAUQBKAAl4BVQ4YAyATV1A) | ![](ADVANTECH.png) Option 1: Adam Tech External Power Supply — 9V DC, 3A, 27W | Provides the required 9V DC input and up to 3A of available current. Already available for use with the project. Provides sufficient current margin for the controller and LED loads. | Exact connector dimensions and other specifications should be verified from the physical supply label. |
| [SDM24-9-UD-P6](https://www.digikey.com/en/products/detail/bel-power-solutions/SDM24-9-UD-P6/14301627) | ![](SDM24.png) Option 2: Bel Power Solutions SDM24-9-UD-P6 — 9V DC, 3A, 27W | Exact 9V and 3A electrical match for the project. Regulated output. Level VI efficiency. Active commercial product with multiple safety approvals. | More expensive than using the power supply already available for the project. AC input cord is sold separately. |
| [GlobTek RR9KD3000CCPYIMR6B](https://www.ampheo.com/product/rr9ke5410ccp-imr6b-25903599) | ![](RR9K.png) Option 3: GlobTek RR9KD3000CCPYIMR6B — 9V DC, 3A, 27W | Provides the same 9V, 3A, and 27W output capability as the selected supply. Regulated commercial supply with a wide AC input range. | Requires purchase of an additional supply. Barrel connector must be verified for compatibility with the PCB power connector. |
| **Selection** | **Adam Tech 9V 3A Power Supply** | **Rationale** |  The ADVANTECH supply provides the required 9V DC input with up to 3A of available current, giving the system sufficient power and current margin for the Main Controller and RGB LED arrays. The supply was already available for the project, eliminating the cost and lead time of purchasing another external supply. |

## Final Major Component Summary

The following table summarizes the final major components selected for the Main Controller subsystem. Passive components, connectors, pushbuttons, and other supporting components are not included.

| Component | Manufacturer / Part Number | Quantity | Function in Project | Selection Rationale |
| --- | --- | ---: | --- | --- |
| Microcontroller | Microchip PIC18F57Q43 Curiosity Nano | 1 | Main system controller responsible for processing environmental inputs, user controls, PWM generation, RGB lighting control, status indicators, and system test functions | Provides the required GPIO, hardware PWM, timers, and processing capability while supporting development through MPLAB X IDE and MCC Melody |
| Red LED | Cree LED C5SMF-RJF-CT0W0BB2 | Multiple | Provides the red component of the RGB ambient-lighting system | Meets the electrical and physical requirements of the LED array and can be combined with the green and blue channels to generate multiple colors |
| Green LED | Cree LED C5SMF-GJE-CX14Q7T2 | Multiple | Provides the green component of the RGB ambient-lighting system | Meets the electrical and physical requirements of the LED array and allows additional colors to be produced through RGB color mixing |
| Blue LED | Cree LED C5SMF-BJF-CR0U0351 | Multiple | Provides the blue component of the RGB ambient-lighting system | Meets the electrical and physical requirements of the LED array and completes the three-color RGB lighting system |
| N-Channel MOSFET | 2N7000 | 5 | Provides low-side switching of the five LED banks under PWM control from the PIC18F57Q43 | Provides a simple method of controlling the LED strings while allowing the PIC PWM outputs to control brightness independently of the LED load current |
| 5 V Voltage Regulator | LM7805CT | 1 | Converts the external 9 VDC supply to the regulated 5 VDC rail required by the controller circuitry | Provides the required regulated 5 V output and was previously constructed and verified during the power-supply design lab |
| External DC Power Supply | 9 VDC, 3 A Supply | 1 | Provides primary DC power to the Main Controller subsystem and LED circuitry | Provides up to 27 W of available power and sufficient current capacity for the controller and RGB LED loads |