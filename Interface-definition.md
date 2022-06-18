# 1.Interface definition:
![](https://github.com/makerbase-mks/MKS-H3615NS/blob/main/image/Interface.png)
# 2.Power interface
The definition of the power interface is shown in below. 9V~36V is connected to the positive pole of the power supply, and PGND is connected to the negative pole of the power supply. The positive and negative of the power supply must not be reversed. It is recommended to connect a 20A fuse in series with the power supply.
![](https://github.com/makerbase-mks/MKS-H3615NS/blob/main/image/Power%20interface.png)
# 3.Motor interface
![](https://github.com/makerbase-mks/MKS-H3615NS/blob/main/image/Motor%20interface.png)
# 4.Control signal interface
The definition of the control signal interface is shown in Figure 3.4. When using switch control, the PWM pin is connected to 5VO, IN1 and COM are connected by a switch to control forward rotation, and IN2 and COM are connected by a switch to control reverse rotation; when using external PWM speed regulation, COM is the signal ground, 5VO is 5V output, which can provide 5V power supply for microcontrollers and other controllers, PWM pins are connected to external PWM, and IN1 and IN2 control the forward and reverse rotation and braking of the motor.
![](https://github.com/makerbase-mks/MKS-H3615NS/blob/main/image/Control%20signal%20interface.png)

