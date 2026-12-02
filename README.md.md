# [ESP smart dustbin]

## Overview 
[ ESP smart dustbin is a smart dustbin's motherboard that is made to make simple dustbins look cool and smart. This pcb include plug and play pins for the components so that they can be replaced easily. It has a buzzer and an OLED display for the real time status of the dustbin , a servo motor that lifts the lid of the dustbin automatically when the ultrasonic sensor dectects the hand infront of it. It also connect with WIFI and has cool neopixel leds. It works on 5v dc power supply only. ]

## Features
- [Feature 1, e.g. , Can be powered by two 3.7 v lithium batteries]
- [Feature 2, e.g. , Uses an Esp32 for Wifi connection of pcb to phone]
- [Feature 3, e.g. , Uses Neopixel leds for the status]
- [Feature 4, e.g. , Uses a servo motor to lift the lid of dustbin]
- [Feature 5, e.g. , Damaged components can be replaced easily]

## Schematic 
![Schematic](images/schematic.png)
  This circuit uses ESP32 as the brain of the PCB.the ultrasonic sensor detects the hand near the dustbin and sends the signal to Esp. Esp the controls the servo motor to lift the lid of the dustbin and then closes it after a short delay. The Esp also controls the RGB leds, OLED display, and a buzzer to the system status and provides alerts. ESP's WIFI Dashboard lets the user check system status through phone. 

## PCB Layout & 3D View

| 2D PCB Layout | 3D Board Render |
|   :---:   |   :---:   |
|   ![PCB Layout](images/pcb-layout.png)

- **Dimensions:** [e.g. , 66.5mm * 55mm]
- **Layers:** [e.g. , 2-layer PCB]

## Bill of Materials (BOM)
The full components list with links and pricing is in [ 'BOM.csv' ](BOM.csv).
- **Estimated Total Cost: ** [e.g. , ₹3,690.73 / $39.94 USD including PCB fabrication and shipping]

## How to use / Setup
1. [step 1, e.g. , solder all the pinsockets and pinheaders onto the board.]
2. [step 2, e.g. , Flash the code in the Firmware/' folder and connect to 5v power supply through screw terminal.]
3. [step 3, e.g. , Ready to be fixed in dustbin.]