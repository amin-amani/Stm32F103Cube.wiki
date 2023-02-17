

Use these configurations in order to setup PWM on Timer 4 channel 2: 

![alt text](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/pwmgen.PNG)


```
HAL_TIM_PWM_Start(&htim4, TIM_CHANNEL_2);
```

to change the duty cycle you can change "TIM4->CCR2" register value:

```
TIM4->CCR2=200;
```