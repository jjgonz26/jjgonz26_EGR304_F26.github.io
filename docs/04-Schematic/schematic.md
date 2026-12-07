---
title: Schematic
---

## Overview

This schematic represents the light sensor system for our automatic pet feeder. The design uses a PIC18F57Q43 Curiosity Nano microcontroller to monitor three photoresistors that detect different food levels. An MCP6004 operational amplifier (op-amp) acts as a non-inverting amplifier with a gain of 2, sending the signal to the microcontroller. The system also includes two push-button switches to select the desired fill level, two indicator LEDs, and an output to the motor board that signals when to start and stop adding food. The board can be powered by a 9V DC input with a voltage regulator (regulated to 5V) or by an external regulated 5V supply. Additional GPIO connections are also available for testing and troubleshooting. The design includes two 8-contact ribbon cable connectors, with J5 serving as an alternative to J3. Pins 3 and 5 on J3 were included as backup signal routes but were not needed because pin 4 worked as intended during final testing. Spare GPIO connections were also included for potential troubleshooting. The LEDs and pushbuttons can also be utilized for debugging.

**Figure 1:** Automated Pet Feeder Light Sensor Schematic


<img width="900" height="901" alt="image" src="https://github.com/user-attachments/assets/bbb228aa-0eae-45c9-a1b0-e8b77af5ade6" />




## Resources

The schematic as a PDF download is available [here](./JJG_Sensor_Design_FINAL.pdf), and the Zip folder of the project [*here*](JJG_Sensor_Design_206final.zip).
