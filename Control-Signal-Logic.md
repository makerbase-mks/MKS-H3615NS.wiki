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

