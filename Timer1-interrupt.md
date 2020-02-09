1-Enable timer internal clock
![https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-1.PNG](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-1.PNG)
2-Set prescaler
![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-2.PNG)
3-Enable Update Interrupt
![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-3.PNG)
```
__HAL_TIM_ENABLE_IT(&htim1,TIM_IT_UPDATE);
```