# 1.Wiring method of using the mircocontroller to control motor rotation

The wiring method of using the single chip microcomputer to control the rotation of the motor is shown in below. The power supply of the microcontroller is connected to the COM of the drive module; the PWM pin is connected to the PWM output of the microcontroller for speed regulation; IN1 and IN2 are connected to the two IOs of the microcontroller to control the forward and reverse rotation and braking of the motor ; 5VO can provide 5V power supply for the microcontroller.The control signal logic is shown in Table 1 and Table 2.
![](https://github.com/makerbase-mks/MKS-H3615NS/blob/main/image/Wiring%201.png" width="650" height="600")

# 2.Wiring method of using the button to control the motor forward and reverse 
The wiring method of using to control the forward and reverse rotation of the motor as shown in below. PB1 and PB2 are two buttons. When PB1 is pressed but PB2 is not pressed, IN1 is high, IN2 is low, the motor is running forward; when PB2 is pressed but PB1 is not pressed, IN1 is low, IN2 is high, The motor is reversed; when both PB1 and PB2 are up, IN1 and IN2 are both low, and the motor brakes .The control signal logic is shown in Table 1 and Table 2.
![](https://github.com/makerbase-mks/MKS-H3615NS/blob/main/image/Wiring%202.png)