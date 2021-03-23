### Components used in this section:

| Component                                            |
| --------------------------------------------------   |
| Raspberry Pi 3 Model B+                              |
| LM2596 DC-DC Voltage Regulator Adjustable            |
| Power Supply 12V and >5A                             |
| Opsoro Board                                         |
| SMPS2 Dynamixel: Power Supply                        |
| Terminal Block - 1 Level - 2 Positions Per Level     |
| Power Plug Assembly, 2.6mm Dia                       |
| USB Socket Jack Connector Type A Female PCB Mount    |
| USB-A to Micro-USB Cable                             |
| Red Black Wire Electric Extend Cord, 20 AWG          |

### To turn on the robot please follow the instructions below:
 1. Connect the LM2596 board and set it to regulate to a voltage of 5 volts, see Figure 1.

<div align="center">
 <img src="https://github.com/CastorProject/CASTOR_Robot/blob/master/images/LM2596%205v.svg" width="400" height="200">
 <p>Fig. 1 LM2596 Voltage Adjusment</p>
</div>

2. Build the **Distribution Board**, the board was made in Eagle. Download the schematic and the board [here](https://pruebacorreoescuelaingeduco-my.sharepoint.com/:f:/g/personal/juan_maldonado-me_mail_escuelaing_edu_co/EpzXpuMsV-lPmwRWWlayTxcBrLNh9qNeBbnwqIMIHUGATA?e=mZ7bMF). You can also follow this [tutorial](https://www.youtube.com/watch?v=f95i88OSWB4) for the soldering of the components. On the other hand, solder the **Power Plug Assembly, 2.6mm Dia** using the **Red Black Wire Electric Extend Cord, 20 AWG**

3. Now make the following connections:
* Connect the **USB-A to Micro-USB Cable** from the **Distribution Board** to the **Raspberry Pi 3 Model B+** 2
* Use the **Red Black Wire Electric Extend Cord, 20 AWG** to connect from the output of the **Distribution Board** to the **Opsoro Board**
* Use the **Red Black Wire Electric Extend Cord, 20 AWG** and the **Power Plug Assembly, 2.6mm Dia** to connect the D**istribution Board** to the **SMPS2 Dynamixel: Power Supply**
* Finally connect the 12V power supply to the **Distribution Board**
* Figure 2 shows all connections

<div align="center">
 <img src="https://github.com/CastorProject/CASTOR_Robot/blob/master/images/CASTOR%20Power.svg">
 <p>Fig. 2 Power Diagram</p>
</div>

Let's continue with [How to Connect to CASTOR Robot?](https://github.com/CastorProject/CASTOR_Robot/wiki/How-to-Connect-to-CASTOR-Robot%3F)

## License
CASTOR is licensed under a Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License based on the work ["An Open-Source Social Robot Based on Compliant Soft Robotics for Therapy with Children with ASD"](https://doi.org/10.3390/act9030091). To view a copy of this license, visit https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode 