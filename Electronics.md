# Introduction
The goal of this section is to present the electronics needed to recreate the project. 
The final product is a PCB that connects the microcontroller, the motors, the limit switches, the LEDs, the fan and the push button needed to operate the chessboard.
We wanted to design a PCB because we did not want to deal with the mess and unreliabilty that comes with breadboard circuits. It would allow the electronics to be compact and clean. It was also a great opportunity for us as engineering students to learn about PCB design and finally create one ourselves.

# System Overview

<img width="750" height="450" alt="components_cnchess" src="https://github.com/user-attachments/assets/c52e9df7-bbc6-4489-953a-da7c9a84909d" />

The image above shows the global system that was designed to bring this project to life.

The brain of the system is an ESP-32 C3. It will receive commands from the serial port. 
To control the movements in X and Y, NEMA 17 motors are used. Each of them uses a TMC2209 drive that feeds 12V to the motors.
Two simple limit switches are used to allow homing of the X and Y axes.
To control the magnet arm, a small 5V servomotor is used. Since we have 12V available for the motors, we used a 12V to 5V buck converter. 
A small DC fan cools down the drives while the power is on.
4 LEDs shows the status of the limit switches and the power.


# Component selection

## Microcontroller
We chose to use an ESP-32 C3 as our microcontroller. We wanted something compact for a cleaner finish, but we could have used a normal ESP32 or even an Arduino since we do not need Wi-fi nor Bluetooth. It was more about the size of the module.


## Motors
NEMA 17 stepper motors were used to move along the X and Y axes. We already had extra stepper motors from an old 3D printer and they are excellent for precise and silent motion. To control them we bought some TMC2209 drivers. They allow good precision and low noise for a reasonable price.

[Stepper motors - Stepper online](https://www.omc-stepperonline.com/nema-17-bipolar-1-8deg-26ncm-36-8oz-in-0-4a-12v-42x42x34mm-4-wires-17hs13-0404s1)

[Drivers TMC2209 - BIQU](https://biqu.equipment/products/bigtreetech-tmc2209-stepper-motor-driver-for-3d-printer-board-vs-tmc2208?variant=20498074697826)

To move along the Z axis, we used a servo motor MG90. Once again, we already had some at our disposal.

[Servo motors - Amazon](https://www.amazon.ca/Miuzei-Geared-Helicopter-Arduino-Project/dp/B0BWJ4RKGV/ref=sr_1_7?dib=eyJ2IjoiMSJ9.EdycfDxnDtcyy4IWKKo05CT4vxdxksMXHI4KVwvilexfKj7rRXvvSr2j2ZUa5_HTXh7JMfSkpXVQUmxKqoEsAiCvPCBSmB5NaLoZkeG9HozOsjn5D4gCb7bY-3pfI160GivZa8Zc9k7gAM2stZ86OgSCW4UOYJEn0pLv02-HkvJ8XLczoXKjPIYVWYCVvSfusWkCO_XHOXvWy4FvGRzZKh_NKk20w_3K__0mThyu4tqy1Wc9-cVAoGo9-PIa3kU0rKbKPWIMhyOsX6SDqiyMLUIj_XakRb4qxVA2qYdc4hk.yiqR85qHhx4v9gjMB1cK_4tSOoIMgRg7nCRlY_-7H7k&dib_tag=se&keywords=mg90s%2Bservo&qid=1774463477&sr=8-7&th=1)

Because we use a 12V power supply and those motors work on 5V, we needed a buck converter to limit heat loss and to have enough current to drive the servo. We used a Drok converter

[DROK buck converter - Amazon](https://www.amazon.ca/dp/B08Q3PMJTT?ref=ppx_yo2ov_dt_b_fed_asin_title)

## Limit switches

Two limit switches are used to home the X and Y axis. There is no need for fancy switches. There is only 3.3V coming from the ESP32 passing through them, no need for high power resistance.

[Limit switches - Digikey](https://www.digikey.ca/en/products/detail/omron-electronics-inc-emc-div/SS-3GLPT/664728)

A debounce circuit was also designed so that no slight movement of the switch be detected as a press by the MCU.

## Components for the PCB

Since we wanted to make a PCB, we also needed to plan PCB components

### Barrel Jack

The barrel jack must be compatible with the power supply that was given to us. Its a 2.5mmX5.5mm barrel jack.

[Barrel jack - Digikey](https://www.digikey.ca/en/products/detail/same-sky-formerly-cui-devices/PJ-102BH/408449)

### ON/OFF Switch

To control the power in the circuit, we used a standard normally-open power switch.

[ON/OFF - Digikey](https://www.digikey.ca/en/products/detail/adam-tech/SW-R2-1A-F-1-5/15284451)

### Condensator

We used two 1000uF 16V capacitors for the motors and x2 0.1uF capacitor for the debounce.

[1000uf capacitor - Digikey](https://www.digikey.ca/en/products/detail/rubycon/16YXJ1000MT810X16/3134825)

[0.1uf capacitor - Digikey](https://www.digikey.ca/en/products/detail/vishay-beyschlag-draloric-bc-components/K104K10X7RF5UH5/2356754)

> [!WARNING]
> Check the rated voltage to make sure they won't burn!

### Fan

We used a 12V DC fan to cool the motors.

[Fan - Digikey](https://www.digikey.ca/en/products/detail/sunon-fans/HA40101V4-1000U-A99/6198728)

### LEDs

The LEDs are just regular, 5mm in diameter, green and yellow LEDs. We had to wire the legs to a connector to be more flexible with the PCB box design. 

[Green LEDs - Digikey](https://www.digikey.ca/en/products/detail/kingbright/WP7113GD/1747662)

[Yellow LEDs - Digikey](https://www.digikey.ca/en/products/detail/liteon/LTL-307Y/469829)

### Connectors

Since we want to be able to connect and disconnect the motors, LEDs and limit switches, we used some JST-XH connectors. 

[Connector kit with tool - Amazon](https://www.amazon.ca/dp/B0CH7SB4PC?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1)

> [!NOTE]
> A crimping tool is required to use these connectors.

# Schematic Design (KiCad)

<img width="928" height="791" alt="Schematic" src="https://github.com/user-attachments/assets/71a04065-8d06-4e11-8e19-776e04c21482" />

# PCB Layout (KiCad)

## CAD

<img width="807" height="617" alt="image" src="https://github.com/user-attachments/assets/8e3df4be-5f4b-4312-82c7-d1a43a4f3687" />

## Front layer:

<img width="555" height="334" alt="Screenshot 2026-04-01 140541" src="https://github.com/user-attachments/assets/cc2d00e6-f339-4483-a0a5-fb9c790a2308" />

## Back layer:

<img width="552" height="333" alt="Screenshot 2026-04-01 140813" src="https://github.com/user-attachments/assets/2d42d755-a726-4880-8c45-468ed84a206e" />

## Ground planes

Ground planes were added to the front and back layers to simplify routing, to allow a common reference to every component and to avoid ground loops and noise overall. Stitching vias were also placed to increase robustness against ESD and reduce noise in signal connections.

# Power management
12V:
* Stepper motor drivers
* Fan
* 12V LED
* 12V to 5V buck converter

5V:
* Servomotor

3V3:
* Limit switches
* Limit switches LEDs
* 3V3 LED
* Push button

# Challenges and solutions
Since this was our first attempt at making a PCB, we knew there would be some problems along the way.

## Wrong components
The first problem came when ordering the components. We needed to buy the 1000uF capacitors rated for at least 12V. We accidentally ordered some 6V rated capacitors instead... When we tested them on the breadboard, we plugged them to the rail 12V and they smoked, then broke... We had to order a second time and we made sure they were the right ones.

We also didn't order the right barrel jack. We did not know that there was different sizes of barrel jack so we ordered without thinking about it. When it arrived, we realized that it wasn't the right size so there was no voltage.

## Wrong resistor footprints
While assembling the PCB, we realized that we did not use the right footprint for the resistors... The holes were too close to one another and we had to place the resistance almost vertically.

## Short circuited a fan
When we were testing the PCB, we started by testing each part individually to make sure we would not short anything. Unfortunately, we didn't double check the wiring of the fan and plugged it backwards... Some magic smoke got out...

## Added button tore a track
When we were designing the PCB, we hadn't planned on having a button to end the player's turn. We wanted to end it on the user interface, but realized that it was not as fun as smashing a big button under the stress of the game. So we soldered one on an extra pin... Unfortunately, when soldering, the track might have overheated and it tore. We had to add a wire from the 3V3 pin to another 3V3 pin...

# Manufacturing and assembly

After establishing the components we would need on the circuit, we could already order the majority of the components on DigiKey. We needed them early to be able to test the circuit design on breadboard. Simultaneously, we drew the schematic on KiCad and built the breadboard once the components were delivered. This method allowed us to adjust the schematic in real time when an issue was encountered on the breadboard, like missing components for instance. We invested time into the design phase to avoid mistakes, which would put us back a few weeks if the first version of the PCB had to be redone. We had to consider JLCPCB's lead and delivery time of about 2 to 3 weeks and our deadline of about a month and a half. We had one more try if the first one did not work out. If we failed, we would have to use the breadboard on the final product. Fortunately, the very first version of the PCB worked like a charm.

* KiCad : designing software
* DigiKey : components
* JLCPCB : PCB manufacturing

# Future improvements

One of the things we would improve if we had more time on this project would be the PCB itself. In the second version of the PCB, we would add a couple of connectors for more buttons and switches in case we need to implement more in the future. We would also change the microcontroller so that more GPIO pins are available, again for the sake of future-proofness. Finally, we would not connect the 5V ESP32 pin, for it is now unused.

If this part of the project was to be started over, we would first sit down and build a list of specifications to avoid problems like soldering a push button directly on the MCU due to a lack of connector and space on the PCB.

# ESP 32 pin mapping

5V -> 5V test point

3V3 -> 3V3 power rail

GND -> GND

PIN D0 -> X motor step pin

PIN D1 -> X motor direction pin

PIN D2 -> Y motor step pin

PIN D3 -> Y motor direction pin

PIN D4 (SDA) -> Y limit switch

PIN D5 (SCL) -> X limit switch

PIN D6 (TX) -> servomotor data pin

PIN D7 (RX) -> NC

PIN D8 (SCK) -> NC

PIN D9 (MISO) -> NC

PIN D10 (MOSI) -> NC

# Datasheets

[ESP32-C3 Seeed Studio data sheet](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/)

[TMC2209 data sheet](https://global.bttwiki.com/TMC2209.html)

[Fan data sheet](https://www.sunon.com/eu/MANAGE/Docs/WEBCONT/Files/1236/Sunon%20DC%20Brushless%20Fan%20&%20Blower_(240-E).pdf)

[Limit switch data sheet](https://omronfs.omron.com/en_US/ecb/products/pdf/en-ss_p.pdf)

[Barrel jack](https://www.sameskydevices.com/product/resource/pj-002a.pdf)

[Rocker switch dimensions](https://app.adam-tech.com/products/download/data_sheet/203478/sw-r3-1a-a-xx-0-data-sheet.pdf)

[Condensateur]()

[DYNAMIX servo data sheet](https://emanual.robotis.com/docs/en/dxl/x/xm430-w350/#drawings)

<img width="697" height="485" alt="image" src="https://github.com/user-attachments/assets/2a92aaa9-305c-431b-a23f-aa5e36300736" />
***
