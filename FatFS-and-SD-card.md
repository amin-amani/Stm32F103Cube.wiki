Test SD card Code
```
void TestSD()
{
	uint8_t retry_cnt = 0;
	FRESULT res;
	int byteswritten;
	FIL* MyFile;
	char content[10];
	strcpy(content,"salam\n");

	 if(FATFS_LinkDriver(&SD_Driver, SDPath) == 0) // Need this for link layer
	 {
	   /*##-2- Init the SD Card #################################################*/

	   SD_initialize(0); //
	 }
		do
		{
			res = f_mount(&SDFatFS, (TCHAR const*) SDPath, 0);
			retry_cnt++;
			//HAL_Delay(10);
			if (res != FR_OK)
				printf("Mounting SDcard got some issues. Retrying to mount ...\n");

			  res = f_open(&MyFile, "hello.txt", FA_CREATE_NEW | FA_WRITE);
			      if (res)
			       {
			     	  printf("open ok!\n");
			       }
			      /* Write a message */
			      f_write(&MyFile, content, 10, &byteswritten);
			      printf("write %d bytes\n",byteswritten);
			      /* Close the file */
			      f_close(&MyFile);

			      f_mount(0, "", 0);
			      printf("finished\n");
		}
		while (res != FR_OK && retry_cnt < 5);
		if (res != FR_OK)
		{
			printf("Mounting SDcard is failed!\n");

		}
}
```