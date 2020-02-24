**in extrenal tools configurations:**
1. set location like:
C:\Program Files (x86)\STMicroelectronics\STM32 ST-LINK Utility\ST-LINK Utility\ST-LINK_CLI.exe
2. set location like
${workspace_loc:/GCS-M4}
3. set arguments like:
-c SWD -P ${project_loc}\${config_name:${project_name}}\${project_name}.hex -Rst

![https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/run%20no%20debug.PNG](https://github.com/amin-amani/Stm32F103Cube/blob/master/doc/run%20no%20debug.PNG)