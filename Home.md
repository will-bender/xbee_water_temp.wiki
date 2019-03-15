# "Welcome to the xbee_water_temp wiki" says github bot!

## TOC:
1. Problem
2. Solution
3. Caveats
4. Hardware
![Temperature Sensor Rig](http://theworkharder.com/wp-content/uploads/2019/03/Sensor-design.jpg)
## Problem
Background:
The Colab at Pace University has a scientific grade 5x8 foot floating platform. The platform is solar powered and runs a YSI 6920 sensor package. On-board, the package includes turbidity, conductivity, temperature, dissolved oxygen, pH, and depth sensors.
***

Issue:
A masters student at Pace, Leanne Keeley, wanted to predict these parameters but needed another stream of data to help train her mathematical models. Deploying another platform in Choate Pond at Pace would be cumbersome. There must be a cheap way to get a stream of data in an area without wifi, without using a data plan and that had more range than bluetooth (tested with HC-05).
***
TLDR:
We needed a cheap and easy to deploy unit that could take measurements to help train an algorithm to predict future values as well as audit our more accurate on-board temperature sensor. 

***


## Solution:
The solution was an Arduino Uno! It's modifiable, robust, and cheap. The Arduino would be employed to take temperature measurements (for now) using a rig Dr. Ganis built. The Arduino (transceiver) would be outfitted with an XBEE 2C operating in AT coordinator mode, an SD card reader for storing data, and two DS18B20 water-proof temperature sensors. The transceiver will be taking temperature measurements every 15 minutes and listening for another Arduino (receiver) that requests data serially. The receiver connects to the transceiver in router mode and gets data depending on what the user wants. This data is available in the serial console in a CSV delimited format- a paste into excel is all that's required to begin basic data exploration!

***
## Caveats: (for now)
* Flow control should be used, using the DTS, RTS, and CTS pins. That way, some data loss doesn't occur when large amounts of data are being sent through the XBEE's. Though, all data is stored on the SD card.
* A real time clock should be used (it's in the mail). The transceiver takes timestamps using the millis function- a function that counts the time since the Arduino started. A real Arduino for Elegoo was used with a (hopefully accurate) 16Mhz crystal oscillator. All an RTC does is keep accurate track of time. This would eliminate the need to take note of the time when deploying the transceiver. 
* A sleep library such as Narcoleptic or even just sleep's watchdog interrupt should be used. I assumed the platform's battery (100amp) to be infinite as the transceiver only draws (0.1 amps)- roughly equating to 41 days w/o solar power. Having this library would be useful when in the field with a smaller battery.
* A larger Arduino like a Mega or virtmem. I found that having more than 70% dynamic memory-use yielded sporadic measurement taking. The Mega 2560 has more memory allocated for dynamic memory which = cleaner and more code! I also found a library called virtmem that uses the SD card as "regular" memory. I just don't know if having constant read/writes on the SD card is good. I figured out that storing things using progmem didn't really help.

***
 
## Hardware:
* (1) Arduino Uno from Elegoo
* (2) Xbee 2C with small antennas
* (2) DS18B20 water-proof temperature sensors
* (1) PVC pipe for mounting and housing the sensors 
* (1) cat6? (8 wires) cable connecting the Arduino with the temperature sensors
* (1) SD card reader
* (1) SD card (mine was 32gb- overkill? I know, that's all I had!)
* (1) Cardboard or plastic box to place the Arduino inside

***

Thank you Andreea, Dr. Ganis, John for helping me!