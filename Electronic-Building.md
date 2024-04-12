Once you configure the Dynamixel motors, let's continue with copy of the images from the CASTOR robot into the SD cards. The image contains Raspbian Buster, ROS melodic and CASTOR packages compiled.

Download images from [here](https://pruebacorreoescuelaingeduco-my.sharepoint.com/:u:/g/personal/juan_maldonado-me_mail_escuelaing_edu_co/ES2P0xV75npPmTeQncBJ7iMB7VjZoV81u95gXBIraDjSWQ?e=wHkgI4) and the last version in portuguese [here](https://pruebacorreoescuelaingeduco-my.sharepoint.com/:u:/g/personal/maria_gaitan-p_mail_escuelaing_edu_co/EeGCAhmxlpNEjN0V3buEf0IBLAbEwfat2uh9_urHjISweA?e=goC3xY).

BalenaEtcher is recommended to copy the image into the SD Cards (https://www.balena.io/etcher/).

## Components Connection
Please follow the next steps to connect all electronic components.

### - General view of CASTOR

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Components/imagen_mod_page-0001.jpg)

### - U2D2 Dynamixel - Raspberry Pi

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Raspberry_Pi%20U2D2.svg)

### - Dynamixel Motors

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/Dynamixel_Network.svg)

### - Adafruit Snake Eyes Bonnet - Raspberry Pi (Option 1)

It can be found the original Adafruit LCD eyes, connecting the Bonnet with the 11 pins

<img src="https://github.com/CastorProject/CASTOR_Robot/blob/master/images/EyesBonnet_RaspberryPi.svg" width="400" height="400">

### - Adafruit Snake Eyes Bonnet - TFT Screens
For assembly Adafruit Snake Eyes Bonnet with TFT Screens, please follow this [tutorial](https://learn.adafruit.com/animated-snake-eyes-bonnet-for-raspberry-pi/hardware-assembly)

![Adafruit Snake Eyes Bonnet - TFT Screens](https://github.com/CastorProject/CASTOR_Robot/assets/66782904/91f9cab8-7721-4cfd-8ac8-8e5caad13715)


<img src="https://github.com/CastorProject/CASTOR_Robot/blob/master/images/TFTScreens_EyesBonnet.svg" width="400" height="400">

### - Adafruit Snake Eyes - Raspberry Pi (Option 2)

If it is difficult to buy the Adafruit 11 pins LCD eyes, the Display IPS 1.3 SPI 240X240 RGB of 7 or 8 pins can be used and connected as:

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/raspberry_pi_OLEDs_Esquematico.svg)

(Note: The 7 pins LCDs need to be modified to access to the CS pin at the BKL, follow the instructions in [Link](https://www.instructables.com/Adding-CS-Pin-to-13-LCD/))

### - Adafruit Snake Eyes Bonnet to Face Servo Motors 
Note: I2C Connection from the [PCA9685 servo motor sheild] to [Adafruit Snake Eyes Bonnet] is done on purpose: 

SCL[PCA9685 servo motor shield] >>>>SDA[Adafruit Snake Eyes Bonnet] 

SDA[PCA9685 servo motor shield] >>>>SCL[Adafruit Snake Eyes Bonnet]
 
This is because the label of pins on the [Adafruit Snake Eyes Bonnet] is wrong.

![HeadServo_connection](https://github.com/CastorProject/CASTOR_Robot/assets/66782904/75187a63-ad88-4608-80fd-4f45b0bd7c9a)

### - The audio

For the audio, the speaker must be connected to the aux audio output of the raspberry, optionally with an amplifier or with commercial speakers in aux input mode.

Let's continue with [How to Power Up CASTOR Robot?](https://github.com/CastorProject/CASTOR_Robot/wiki/How-to-Power-Up-CASTOR-Robot%3F)

## License
CASTOR is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License based on the work ["An Open-Source Social Robot Based on Compliant Soft Robotics for Therapy with Children with ASD"](https://doi.org/10.3390/act9030091). To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode 