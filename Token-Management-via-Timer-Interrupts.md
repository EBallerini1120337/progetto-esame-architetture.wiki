Every set amount of time TIM2 generates an interrupt which is handled by `HAL_TIM_PeriodElapsedCallback()`.
Specifically this portion of the function which decreases the lifespan of the most recent token and deletes it if it reaches 0:
```
if (htim->Instance == TIM2)
	{

		int idx = count - 1;
		if (idx < 0) return;
		if (token_time[idx] > 0)
		{
			token_time[idx]--;

			//if the lifespan reaches 0 the token is removed
			if (token_time[idx] == 0)
			{
				tokens[idx] = false;
				if (count > 0) count--;

				//if the last token is removed and activity is taking place the activity ends
				//and time and date are stored in the log
				if (count == 0 && activity == true)
				{
					activity = false;

					HAL_RTC_GetTime(&hrtc, &activity_log[log_index].end_time, RTC_FORMAT_BIN);
					HAL_RTC_GetDate(&hrtc, &activity_log[log_index].end_date, RTC_FORMAT_BIN);

					activity_log[log_index].valid = true;
					log_index = (log_index + 1) % LOG_SIZE;

				}
			}
		}
```
The function also checks if the activity stops and if so generates the last part of the log entry and moves the log index.