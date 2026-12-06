---
Title: Submodule Schematic
---

## Overview

The schematic shown below is for the Dohicky device. It uses two inputs from the partner boards. The first is a digital signal representation of the ambient temperature around the device. This signal is used to output a set of LEDs. The other signal is the light intensity around the device. This input allows the device to turn on an array of LEDs for ambient lighting. Thus the sensor, processing, and communication to the partner boards requirements for this project are satisfied. This board modulates its outputs to MOSFET devices with LED strings illuminating in various fequencies and light intensity. Push buttons offer preselected patterns and color options. These outputs satisfy the remaining requirements for the project. Though it should be noted that the output was not a motor driver or actuator, the level of complexity was enough to earn a special expemtion from the professor. 

![](Schematic4.png)

**Figure 1** Showing my schematic.

## Block Diagram Product Requirement Explanation

Each element of the block diagram contributes to meeting one or more of the Team 207 Dorm Room Relaxing Light product requirements. The Main Controller combines environmental inputs, user controls, PWM lighting outputs, status indicators, and power management to provide the required system functionality.

### PIC18F57Q43 Curiosity Nano

The **Microchip PIC18F57Q43 Curiosity Nano** serves as the Main Controller for the lighting system. It processes the digital signals received from the Ambient-Light and Microphone Boards, monitors the three user push buttons, and generates the PWM signals used to control the RGB LED arrays. Using a programmable microcontroller allows the lighting behavior, brightness levels, color combinations, environmental response, and test functions to be implemented in software.

### Red, Green, and Blue LED Arrays

The five LED strings provide the primary lighting output of the product. Two red strings, two green strings, and one blue string are used so that the system can generate multiple colors by varying the output of the three color channels.

The Red, Green, and Blue LED arrays allow the system to meet the requirement for **adjustable ambient lighting and multiple selectable colors**. Combining the three colors allows the Main Controller to produce Red, Green, Blue, Yellow, Cyan, Magenta, and White.

### PWM LED Control

The PIC18F57Q43 hardware PWM peripherals control the five MOSFET-driven LED strings.

- **PWM1** controls Red LED Strings 1 and 2.
- **PWM2** controls Green LED Strings 1 and 2.
- **PWM3** controls the Blue LED String.

PWM allows the Main Controller to change LED brightness without requiring variable analog power supplies. The software provides selectable brightness levels of **0%, 25%, 50%, 75%, and 100%**.

This allows the system to meet the requirement for **user-adjustable light intensity**.

### Brightness Push Button

The brightness push button is connected to the Main Controller as a digital input. Each valid button press advances the RGB LED array through the available brightness levels:

`0% -> 25% -> 50% -> 75% -> 100% -> repeat`

This provides the user with direct control over the intensity of the relaxing light.

### Color Push Button

The color push button allows the user to select the desired RGB color. Each button press advances through the available static colors:

`Red -> Green -> Blue -> Yellow -> Cyan -> Magenta -> White -> repeat`

This allows the system to meet the requirement for **user-selectable ambient-light colors**.

### Mode / Test Push Button

The third push button provides access to the Main Controller's built-in test mode. Pressing the button toggles the controller between **Normal Mode** and **Test Mode**.

Normal Mode allows the Main Controller to respond to signals from the external sensor boards. Test Mode allows the Main Controller's lighting and microphone-indicator functions to be demonstrated independently.

This feature supports system integration, troubleshooting, and verification of the Main Controller before or without the other team boards being connected.

### Ambient-Light Board Connection

The Ambient-Light Board provides a digital HIGH/LOW signal to the Main Controller. The signal is received by **RC3 (`Light_Coms_RX`)**.

The Main Controller interprets the signal as:

| Ambient-Light Input | Condition | RGB Response |
| --- | --- | --- |
| LOW | Dark | RGB LED arrays permitted |
| HIGH | Bright | RGB LED arrays disabled |
| No signal | Internal pull-up produces HIGH | RGB LED arrays disabled |

This connection allows the product to meet the requirement to **respond automatically to ambient room lighting**. The RGB arrays are permitted when the room is dark and disabled when the room is sufficiently bright.

The internal weak pull-up also provides fail-safe operation. If the Ambient-Light Board is disconnected, the RGB arrays remain disabled instead of turning on unintentionally.

### Microphone Board Connection

The Microphone Board provides a digital HIGH/LOW signal to the Main Controller through **RA4 (`Mic_Coms_RX`)**.

The Main Controller interprets the signal as:

| Microphone Input | Condition | Main Controller Response |
| --- | --- | --- |
| HIGH | Quiet / no sound trigger | Microphone status LEDs OFF |
| LOW | Sound threshold exceeded | Microphone status LEDs ON |
| No signal | Internal pull-up produces HIGH | Microphone status LEDs OFF |

The microphone subsystem allows the overall team product to respond to detected sound and provides a visible indication that the microphone subsystem has detected the required acoustic condition.

The microphone input operates independently of the RGB lighting control so that microphone activity does not unintentionally change the selected RGB color or brightness.

### Microphone Status LEDs

The two status LEDs connected to **RA6 and RA7** provide a visible indication of the signal received from the Microphone Board.

When the Microphone Board asserts its active LOW signal, the Main Controller illuminates the status LEDs. When the microphone signal is HIGH, the LEDs remain off.

These indicators provide immediate visual feedback that the microphone subsystem and Main Controller are responding to the detected sound condition.

### Trouble / Status LED

The Trouble LED provides a visual indication that the Main Controller firmware is operating.

During **Normal Mode**, the status LED flashes approximately once per second.

During **Test Mode**, the status LED flashes approximately three times per second.

This provides an easily visible indication of both controller operation and the currently selected operating mode, which assists with system testing and troubleshooting.

### 5 V Voltage Regulator

The **LM7805CT voltage regulator** converts the external 9 VDC supply to the regulated 5 VDC rail required by the Main Controller and associated circuitry.

This allows the project to use a single external 9 V power source while still providing the regulated voltage required by the control electronics.

### 9 V, 3 A External Power Supply

The **9 VDC, 3 A external power supply** provides the primary electrical power for the Main Controller subsystem.

The supply can provide a maximum of:

`P = V x I = 9 V x 3 A = 27 W`

This provides sufficient available power for the Main Controller, regulation circuitry, and LED loads while maintaining additional current capacity for system operation.

### Common Ground Connections

The Main Controller, Ambient-Light Board, and Microphone Board require common ground connections for their digital communication signals.

The common ground establishes the same 0 V reference between the independently powered boards so that HIGH and LOW digital signals can be interpreted correctly.

This connection is necessary for reliable operation of the inter-board digital communication signals.

## Overall Requirement Coverage

The block diagram demonstrates how the Main Controller integrates the major product requirements:

| Product Requirement | Block Diagram Elements |
| --- | --- |
| Adjustable LED brightness | PIC18F57Q43, PWM outputs, Brightness Push Button, RGB LED arrays |
| User-selectable colors | PIC18F57Q43, PWM outputs, Color Push Button, Red/Green/Blue LED arrays |
| Ambient-light response | Ambient-Light Board connection, RC3 input, PIC18F57Q43, RGB LED arrays |
| Sound detection indication | Microphone Board connection, RA4 input, PIC18F57Q43, RA6/RA7 status LEDs |
| System operating indication | RF7 Trouble/Status LED |
| Built-in system testing | Mode/Test Push Button, PIC18F57Q43, self-test firmware |
| Regulated controller power | LM7805CT 5 V regulator |
| Main system power | 9 VDC, 3 A external power supply |
| Reliable inter-board signaling | Digital GPIO connections and common ground |

## Resouces

The schematic as a PDF download is available [*here*](Schematic4.pdf), and the Zip folder of the project [*here*](FINALDESIGN.zip).