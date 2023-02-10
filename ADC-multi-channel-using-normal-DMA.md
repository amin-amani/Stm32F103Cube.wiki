in ADC regular conversion set number of converion to x if you want to use x channels of mcu adc's

first do all configs as below:

![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/adcdma1.PNG)

![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/adcdma2.PNG)

![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/adcdma3.PNG)

![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/adcdma4.PNG)

define a variable to put adc result inside it:

```
uint16_t ADCResult[3];
```

start dma inside while loop:

```
  while (1)
  {

	  HAL_ADC_Start_DMA(&hadc1, (uint32_t*)ADCResult, 3);
	  HAL_Delay(1000);

    /* USER CODE END WHILE */

    /* USER CODE BEGIN 3 */
  }
```

now you can print values in the callback function:

```
void HAL_ADC_ConvCpltCallback(ADC_HandleTypeDef* hadc)
{
//	__NOP();
	  printf("adc=%d %d %d\n",ADCResult[0],ADCResult[1],ADCResult[2]);

}
```
you can set enable continues conversion mode and use circular DMA mode in that case you can't get any call back from HAL_ADC_ConvCpltCallback but 

HAL_ADC_ConvHalfCpltCallback works although you don't need it anymore. any time you want ADC values they exist in your ADCResult.

useful links:

https://www.youtube.com/watch?v=vhBeq1vGHbM

https://deepbluembedded.com/stm32-adc-tutorial-complete-guide-with-examples/
