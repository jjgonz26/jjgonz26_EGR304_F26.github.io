---
title: Individual Block Diagram
tags:
- tag1
- tag2
---

## Overview
The block diagram below demonstrates the measuring and control subsystem for Team 206's pet feeder. It shows the connections between the three light sensors, push buttons, LEDs, Curiosity Nano board, power supply, and team interface, including signal types, voltage levels, and pin assignments.

## Power Source
The subsystem is powered from a 9 V, 3 A unregulated supply. The 9 V supply passes through a 1 A fuse for overcurrent protection before reaching the voltage regulator which provides a regulated 5V output for the subsystem.

## Power Levels
The PIC18F57Q43 Curiosity Nano and MCP6004 op-amp operate using the regulated 5V supply. The photoresistor voltage dividers, push-button circuits, and LEDs also operate within the 0-5V range. The 9V supply feeds the 5V voltage regulator.

## Sensors
Each photoresistor forms a voltage divider that produces an analog signal. The signal is filtered using a capacitor and amplified using an MCP6004 op-amp configured as a non-inverting amplifier with a gain of 2. The amplified signal is then read by the PIC18F57Q43 ADC to determine the current food level

## Actuators/ Outputs
Two LEDS provide visual indication of the selected fill level. The microcontroller also provides digital output signal to the motor subsystem when filling should begin or stop based on the selected level and sensor reading.

## Team Connections:
This board will be connected to AJ's board to give an input to control the motor. On my individual board I will have two options for connectors one will have 3 potential pin connections the other will only have the one. They are all potential options for the same individual digital signal that will be sent to AJ's board to be the motor control signal.

| Ribbon Pin J3 |Direction |My MCU Pin |Purpose|   
|---|---|---|---|
|1-2|-|-|Unused|
|3,4,5| Justin → AJ| RC2| Motor/Fill control signal|
|7|-|-|Unused|
|8|-|GND|Shared ground|

| Ribbon Pin J5 |Direction |My MCU Pin |Purpose|   
|---|---|---|---|
|1-3|-|-|Unused|
|4| Justin → AJ| RC2| Motor/Fill control signal|
|5-7|-|-|Unused|
|8|-|GND|Shared ground|


## Justin Gonzalez Block Diagram 

<img width="1112" height="1121" alt="image" src="https://github.com/user-attachments/assets/c3deea03-8ff3-4177-bb99-ce5c6ebf752b" />

## How Each Block Meets the Product Requirements

|Block | What it does |Explanation |
|---|---|---|
|9 V, 3A Power Supply |Provides input power to the subsystem |1.1.1: Supplies the 9V needed for voltage regulation |
|L7805 voltage regulator |Converts the 9V input to a regulated 5 V output |1.1.1: Regulates system power from 9 V to 5 V  |
|Photoresistor 1 (Empty Sensor) | Detects when the food level is empty | 2.2: Supports detection of an empty food level |
|Photoresistor 2 (Low-fill sensor) | Detects when the lower selected fill level is reached |5.3: Allows the user to select a larger food amount |
|Photoresistor 3 (High-fill sensor) | Detects when the higher selected fill level is reached |5.3: Allows the user to select a larger food amount |
|MCP6004 op-amp |Amplifies the analog signals from the photoresistors with a gain of 2 before they reach the microcontroller |5.3: Supports reliable detection of the selected food level to control the amount of food dispensed |
|PIC18F57Q43 Curiosity Nano | Processes sensor readings and button inputs and generates the motor control signal | 4.1, 5.3: Makes the feeder easy to use and allows customization of food amounts. |
|1 A fuse | Provides overcurrent protection for the subsystem | 1.1.2, 7.1: Helps protect the subsystem from excessive current and electrical damage |
|Push buttons | Allow the user to select between two food levels. |4.1, 5.3: Makes the feeder easy to use and allows customization of food amounts |
|Green and blue LEDs |Provide visual indication of the selected fill level | 3.1, 4.1: Makes the feeder's operation easy to understand and use|
|Ribbon cable connection | Transfers the digital motor control signal to AJ's board and provides a shared ground | 5.3: Allows the motor to dispense food until the selected fill level is reached |

## Resources

[Link to individual .drawio](https://drive.google.com/file/d/1Y3qVkam38sxITZQeANNHaddejhfWaVvK/view?usp=sharing)

Zip folder of block diagram files is [*here*](304%20Individual%20block%20diagram%20206%20.drawio.zip).
