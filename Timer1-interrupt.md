1-Enable timer internal clock
![https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-1.PNG](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-1.PNG)
2-attention !! Set prescaler **greater than 1**
![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-2.PNG)
3-Enable Update Interrupt
![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/Timer1_Interrupt-3.PNG)


```
void HAL_TIM_PeriodElapsedCallback(TIM_HandleTypeDef *htim1)
{
// HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
IOTOGGLE;
}
```
add in main
```
  HAL_TIM_Base_Start_IT(&htim1);
```
clock no div => clock div=1

Updatefrequency = TIM clk/((PSC+1)*(ARR+1) * clock div)

T = (1/APB_TIM_CLK in MHz) * (PRESCALER_Value + 1) * (PERIOD_Value + 1) * clock div


T=(359+1)*(1+1)/72000000=10e-6 =10us

```
      |-------|  5us |
A5----| 5us   |------|
```
