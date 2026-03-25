# Introduction
The goal of this section is to present the electronics needed to recreate the project. 

The final product is a PCB that allows us to connect the motors, limit switches, LED, fan and switch needed to operate the chessboard.

# Global view of the system

<img width="750" height="450" alt="components_cnchess" src="https://github.com/user-attachments/assets/c52e9df7-bbc6-4489-953a-da7c9a84909d" />

The image above shows the global system that will be needed bring this project to life.

To control the movements in X and Y, NEMA 17 motors are used. Each of them uses a TMC2209 drive that feeds 12v to the motors.
To control the magnet arm, a small 5v servo is used. Since we have 12v available for the motors, we used a 12v to 5v buck converter.
2 simple limit switches are used to allow homing of the X and Y axes



The brain of our project is an ESP-32 C3 from Seeed studio. 
[ESP32-C3 Seeed Studio data sheet](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/)

[TMC2209 data sheet](https://global.bttwiki.com/TMC2209.html)


[Fan data sheet](https://www.sunon.com/eu/MANAGE/Docs/WEBCONT/Files/1236/Sunon%20DC%20Brushless%20Fan%20&%20Blower_(240-E).pdf)

[Limit switch data sheet](https://omronfs.omron.com/en_US/ecb/products/pdf/en-ss_p.pdf)

[Barrel jack](https://www.sameskydevices.com/product/resource/pj-002a.pdf)

[Rocker switch dimensions](https://app.adam-tech.com/products/download/data_sheet/203478/sw-r3-1a-a-xx-0-data-sheet.pdf)

[Condensateur]()

[DYNAMIX servo data sheet](https://emanual.robotis.com/docs/en/dxl/x/xm430-w350/#drawings)

<img width="697" height="485" alt="image" src="https://github.com/user-attachments/assets/2a92aaa9-305c-431b-a23f-aa5e36300736" />