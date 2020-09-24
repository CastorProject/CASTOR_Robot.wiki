1. Change the motor's ids (Frontal ID: 1 - Posterior ID: 2) and the baud rate (1000000)

Windows: DynamixelWizard software (http://www.robotis.us/roboplus/). For the connection, you can follow this tutorial http://emanual.robotis.com/docs/en/software/rplus1/dynamixel_wizard/

Linux: the recommended software for Linux is mixcell https://github.com/clebercoutof/mixcell.git. (Please be careful with the parameters modified in the motor, it could generate permanent damage.

2. Adjust the range of motion of the motor with the hinge set in order to that this range does not present a change of 0 to 4095

3. Modify the file motors_parameters.yaml located in the yaml folder. The only parameters which you must modify are min, max and init.

> min: minimum value of the motor registered

> max: maximum value of the motor registered

> init: min o max value in where the hinge set is in the lowest position

(these values must guarantee that the hinge set does not have contact with the motor or the actuation support system)