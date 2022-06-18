The control logic is shown in Table 1.  0 is low, 1 is high, × is any level, and it is low when floating.


# Table 1 Control signal logic
|IN1| IN2 | PWM | OUT1、OUT2 OUTPUT | 
|------------|--------------------|--------------------|--------------------|
| 0 | 0 | × | Brake |
|1| 1 | × | Float |
|1| 0 | PWM | Forward speed |
|0| 1 | PWM | Reverse speed |
|1| 0 | 1 | Full speed forward |
|0| 1 | 1 | Full speed reverse |

Note: When the PWM is 100% (the PWM pin is always high), if you want to change the rotation direction of the motor, you should brake for more than 0.1s before giving the reverse signal, otherwise the reverse electromotive force of the motor may cause the power supply voltage .The sudden change makes the driver chip enter the protection state and does not work; for the non-full PWM state, if you want to change the rotation direction of the motor, it is best to brake for more than 0.1s before giving the reverse signal, so as to avoid large fluctuations in the power supply voltage.