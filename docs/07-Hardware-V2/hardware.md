---
title: Hardware V2.0
---

## Proposed Hardware Improvements

  If I were to create a version two based on what I have learned, one of the first improvements I would make would be to simplify the connection between the sensor board and the motor board. In the original schematic, J3 and J5 were included as alternative ribbon cable connectors, and pins 3 and 5 on J3 were included as backup signal paths in case there were issues with pin 4. Since pin 4 worked as intended during final testing, I would remove J5 and the unnecessary backup signal paths while keeping J3. This would reduce the number of components, simplify PCB routing, and free up board space for additional hardware features.
 
  Another improvement would be to incorporate a weight sensor. The current design uses three photoresistors and an MCP6004 op-amp to detect different food levels. However, the photoresistors depend on sufficient lighting to operate reliably. If the feeder were placed in a dark room, it might require an overhead light source. Adding a weight sensor would let the system measure the amount of food dispensed regardless of lighting conditions. I t would also allow the user to save a desired food weight and dispense that same amount during future feedings.

I would also add an LCD or OLED display to provide more information to the user. The current design uses two indicator LEDs to communicate the selected setting. A display would allow the user to view the selected food portion, feeding schedule, and current operating state without relying solely on the LEDs.

Finally, I would improve the customization of feeding portions and add a timer or real-time clock module. Instead of being limited to predetermined high and low fill levels, the user could select specific food amounts and feeding intervals throughout the day. The system could stop dispensing food once the selected amount has been reached and prevent additional food from being released until the next scheduled feeding time. This would help prevent overfeeding and reduce the risk of pet obesity. 

Overall, these improvements would make the next version of the automatic pet feeder more reliable, efficient, customizable, and user-friendly.
