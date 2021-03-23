### Components used in this section:
| Component                           |
|-------------------------------------|
| Dynamixel AX-12W                    |
| SMPS2 Dynamixel: Power Supply       |
| U2D2 Dynamixel Programmer           | 
| Power Supply 12V and >5A            |
| USB-A to Micro-USB Cable            |

Once the structure is built, continue with Dynamixel motor configuration.

## Dynamixel Motors Configuration
1. With Dynamixel Wizard [software](https://emanual.robotis.com/docs/en/software/dynamixel/dynamixel_wizard2/) change the baud rate to 1'000.000 and the motor's ids as follows:
* Neck motor ID: 1 
* Right Shoulder Roll motor ID: 2
* Right Shoulder Pitch motor ID: 3 
* Right Elbow Pitch motor ID: 4
* Left Shoulder Roll motor ID: 5 
* Left Shoulder Pitch motor ID: 6 
* Left Elbow Pitch motor ID: 7

![a](https://github.com/CastorProject/CASTOR_Robot/blob/master/images/CASTOR_Robot.svg)

For the PC connection, you can follow this [tutorial](http://emanual.robotis.com/docs/en/software/rplus1/dynamixel_wizard/)

2. Adjust the range of motion of the motor and stablish the next parameters:
  - min: minimum value of the motor registered.
  - max: maximum value of the motor registered.
  - init: initial value of the motor registered.

(These values must guarantee that the hinge set does not have contact with another part of the CASTOR robot).

Now continue with the [Building](https://github.com/CastorProject/CASTOR_Robot/wiki/Electronic-Building) of Electronic part.

## License
CASTOR is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License based on the work ["An Open-Source Social Robot Based on Compliant Soft Robotics for Therapy with Children with ASD"](https://doi.org/10.3390/act9030091). To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode 