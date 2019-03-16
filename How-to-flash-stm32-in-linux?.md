install with following url:
```
sudo apt install stm32flash

```
use this command in terminal to flash mcu:
```
sudo stm32flash -b 115200 -w Firmware.hex /dev/ttyUSB0 -v
```