Once you configure the Dynamixel motors, let's continue with copy of the images from the CASTOR robot into the SD cards. The image contains Raspbian Buster, ROS melodic and CASTOR packages compiled.

Download images from [SD images](https://pruebacorreoescuelaingeduco-my.sharepoint.com/:f:/g/personal/juan_maldonado-me_mail_escuelaing_edu_co/ElgxDor2JGJDtSjxkdQFaUIB4syOMG5ufegW6Zwb0H9c_g?e=SKbToi)

BalenaEtcher is recommended to copy the image into the SD Cards (https://www.balena.io/etcher/).

## Components Connection
Please follow the next steps to connect all electronic components.

### - U2D2 Dynamixel - Raspberry Pi 1

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Raspberry_Pi_U2D2.svg)

### - Dynamixel Motors

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Dynamixel_Network.svg)

### - Adafruit Snake Eyes Bonnet - TFT Screens
For assembly Adafruit Snake Eyes Bonnet with TFT Screens, please follow this [tutorial](https://learn.adafruit.com/animated-snake-eyes-bonnet-for-raspberry-pi/hardware-assembly)

<img src="https://github.com/CastorProject/CASTOR_Robot/blob/master/images/TFTScreens_EyesBonnet.svg" width="400" height="400">

### - Adafruit Snake Eyes Bonnet - Raspberry Pi 2

<img src="https://github.com/CastorProject/CASTOR_Robot/blob/master/images/EyesBonnet_RaspberryPi.svg" width="400" height="400">

### - Raspberry Pi 1 - Raspberry Pi 2
<img src="https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Ethernet.svg" width="700" height="700">

## How to Power Up CASTOR robot?

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Power_CASTOR.svg)

## How to connect to CASTOR robot?

## CASTOR robot Repositories
For convenience, the CASTOR robot's functionalities were divided into different repositories:

IMPORTANT!!
Clone repositories on SD 1:

* Dynamixel Motors Repository

`git clone https://github.com/CastorProject/castor-motors.git`

* Face Motors Repository

`git clone https://github.com/CastorProject/botbuilder.git`

* Eyes and OnoHat Board Repository

`git clone https://github.com/CastorProject/opsoro-workbench.git`

* Telegram Repository

`git clone https://github.com/CastorProject/castor-telegram.git`

Let's continue with the [motors](https://github.com/CastorProject/CASTOR_Robot/wiki/Motors-configuration) configuration.

## License
CASTOR is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License based on the work ["An Open-Source Social Robot Based on Compliant Soft Robotics for Therapy with Children with ASD"](https://doi.org/10.3390/act9030091). To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode 