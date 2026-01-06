STM32 has his own IDE called CubeIDE, you can find the download at this [link](https://www.st.com/en/development-tools/stm32cubeide.html).

**IMPORTANT**
This project was developed on CubeIDE 1.18.1 which isn't its latest version. The reason for this is that CubeIDE 2.0 doesn't include CubeMX anymore, making the development less convenient. You can make the project work on later versions but you could run on compatibility issues.

After downloading and installing CubeIDE you can import the project by going to File>Open Projects from File System...>Directory... and selecting the folder where the project is saved.

After doing that I recommend double clicking the project, then its .ioc file to open the CubeMX window; there you will be able to check that all the parameters are correctly set.
This is important because most of the code, including the settings of the modules the project makes use of, is generated automatically by the IDE and could be modified when you try to launch it. This is also why I wouldn't recommend modifying the settings directly in the code if you need to.

You can find in this images where to find all the parameters I modified for this project:
- Pins Configuration
![pins](https://github.com/user-attachments/assets/35b4310e-a39a-430b-a4c6-e6b78c25883c)

- Interrupts
![interrupts](https://github.com/user-attachments/assets/874e0338-762e-4f49-8574-694c525e92df)

- ADC settings
![adc](https://github.com/user-attachments/assets/fa2579f3-af2a-4931-8e1d-00db5e9b7e5e)

- TIM2 & 3 settings (also double check in NVIC settings that their interrupts are enabled)
![tim2](https://github.com/user-attachments/assets/f27a7a59-4a23-4943-b179-f012e0aea5a2)
![tim3](https://github.com/user-attachments/assets/f7a9eca7-349b-4d1a-bef5-154510de2026)

- RTC settings
![rtc](https://github.com/user-attachments/assets/b56eefb2-a163-4ed7-97e4-06ea280ec3a4)

- UART settings (also double check in NVIC settings that its interrupt is enabled and in DMA setting that it's correctly linked to the DMA)
![uart](https://github.com/user-attachments/assets/41783a50-7d1e-43e7-90df-36ad07fef600)
