Each log entry is an `ActivityLogEntry` struct that is defined as follows:
```
typedef struct {
    RTC_TimeTypeDef start_time;
    RTC_DateTypeDef start_date;
    RTC_TimeTypeDef end_time;
    RTC_DateTypeDef end_date;
    bool valid;
} ActivityLogEntry;

```
It includes the real date and time when the activity started and the real date and time when it stopped.
To keep track of time the board uses the RTC module, however since the STM32F401 board isn't able to keep track of time when it's not powered the RTC needs to be initialized at the start of each execution.
It does so using the `SyncRTCFromPC()` function:
```
void SyncRTCFromPC(void)
{
	//request for time synchronization
	char msg[] = "time_sync \n";

	//since the communication is brief and the execution can't start before the RTC is initialized
	//blocking communication is used instead of non-blocking communication using DMA
	if (HAL_UART_Transmit(&huart2, (uint8_t*)msg, strlen(msg), 1000) != HAL_OK)
	{
	    Error_Handler();
	}

	//the received date and time is first saved in a buffer
	char buf[32];
	uint8_t idx = 0;
	char c;
	while(1)
	{
		HAL_UART_Receive(&huart2,(uint8_t*)&c,1,HAL_MAX_DELAY);
		if(c == '\n') break;
		buf[idx++] = c;
		if(idx >= sizeof(buf)-1) break;
	}
	buf[idx] = '\0';

	//after communication is complete the buffer is used to initialize the RTC
	int y,m,d,h,min,s;
    if(sscanf(buf,"%d %d %d %d %d %d",&y,&m,&d,&h,&min,&s) == 6)
    {
        RTC_TimeTypeDef sTime = {0};
        RTC_DateTypeDef sDate = {0};

        sTime.Hours = h;
        sTime.Minutes = min;
        sTime.Seconds = s;
        sTime.DayLightSaving = RTC_DAYLIGHTSAVING_NONE;
        sTime.StoreOperation = RTC_STOREOPERATION_RESET;
        HAL_RTC_SetTime(&hrtc, &sTime, RTC_FORMAT_BIN);

        sDate.Year = y % 100;
        sDate.Month = m;
        sDate.Date = d;
        sDate.WeekDay = RTC_WEEKDAY_TUESDAY;
        HAL_RTC_SetDate(&hrtc, &sDate, RTC_FORMAT_BIN);
    }
}
```
This function sends a request via UART to receive the current date and time and uses them to initialize the RTC.

The corresponding function in the Python script is `handle_time()`
```
def handle_time():
    now = datetime.now()
    formatted_time = f"{now.year} {now.month:02d} {now.day:02d} {now.hour:02d} {now.minute:02d} {now.second:02d}"
    print(f"invio al microcontrollore {formatted_time}")
    ser.write((formatted_time + "\n").encode("utf-8"))
```