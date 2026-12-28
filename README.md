<h1 align="center">DeskMate</h1>

<p align="center">
    <img src="Assets/Transparent_1080.png" width="256" alt="Transparent render">
</p>



<p align="center">Your music at a glance on a non-distracting screen.</p>

## Features

The display syncs with Home Assistant and shows weather, date and time and any sensor data you want from Home Assistant. When connected to a computer via a USB cable, it can pull date and time and now playing data from it as a alternative to Home Assistant. Companion PC app coming soon.

## Schematic

![Schematic](Assets/Schematic.png)

The schematic is pretty simple:

- a ESP32-S3 module with 4 keyboard switches
- a USB-C port with proper esd protection
- 8 addresable RGB LEDs
- a voltage regulator to supply 3.3V to the ESP32

## PCB

![PCB in CAD](Assets/PCB_CAD.png)

The pcb is under 100x100mm so it doesn't cost extra when ordering with JLCPCB PCBA assembly.

It is a 2 layer board. The signal traces are split between the front layer and the back layer, isolated from eachother with a ground plane on both layers.

It uses 2 M3 mounting screws.

![PCB Front](Assets/PCB_3D_Front.png)

![PCB Back](Assets/PCB_3D_Back.png)

## Case

The case is made to be 3d printed in 4 parts. 

![Device render](Assets/On_Table.png)

It has holes for the light from the 8 addressable LEDs to shine trough. It does not use a diffusion layer since the LEDs are sitting at ~1 - 1.5 cm from the desk.

## BOM

|Item|Count|Price|Link|
|--|--|--|--|
|E-ink Display|1|$24.99|[Waveshare](https://www.waveshare.com/3.97inch-e-paper-hat-plus.htm?sku=31063)|
|ESP32-S3|1|$28.69|[Aliexpress](https://www.aliexpress.com/item/1005011946778055.html)
|SK6812 LED|1 lot of 50|$6.67/lot|[Aliexpress](https://www.aliexpress.com/item/32542036874.html)
|USB-C port 16P|1 lot of 10|$1.09/lot|[Aliexpress](https://www.aliexpress.com/item/1005006030814786.html)
|Adheseve Rubber feet (8x3.5mm)|1 lot of 20|$2.40/lot|[Aliexpress](https://www.aliexpress.com/item/1005012549149004.html)
|PCB with PCBA|1 lot of 5|$16.03|[JLCPCB](https://jlcpcb.com)
|Shipping||$95||
|**TOTAL**||$174.87||