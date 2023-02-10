to use stlink debug write this function into your main 
```
int _write(int file, char *ptr, int len)
{
  /* Implement your write code here, this is used by puts and printf for example */
  int i=0;
  for(i=0 ; i<len ; i++) 
    ITM_SendChar((*ptr++));
  return len;
}
```
to use serial port debug use this function instead:
```
int _write(int file, char *ptr, int len)
{
  HAL_UART_Transmit(&huart1, ptr, len,5);
  return  len;
}
```
use prinf function like this:
```
    while (1)
  {
	  printf("count=%d\n\r",10);
	  HAL_Delay(1000);
  }
```

do debug settings as below:

![](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/debugconf.PNG)
