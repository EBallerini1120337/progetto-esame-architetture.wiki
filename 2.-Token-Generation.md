The `while` loop in this project is very simple:
```
while (1)
  {
	//the board keeps doing ADC readings and converting them into on/off values
	adc_value = Read_ADC();
	adc_state = (adc_value > 2000);

	//if the input goes from 0 to 1 a new token is generated
	if (!last_adc_state && adc_state)
			{
		enqueue_token();
			}

	last_adc_state = adc_state;
  }
```

The board checks the ADC readings and translates it to an on/off state, then if the state switched from off to on it generates a token.

When generating a new token the `enqueue_token` function checks if the maximum number of tokens `MAX_TOKENS` has been reached, if that's the case and the activity wasn't taking place the board starts the activity and creates a new log entry.
```
void enqueue_token(void)
{
	//if the queue has room insert a token and update count
	if (count < MAX_TOKENS)
	{
		tokens[count] = true;
		count++;

		//if the queue is now full and activity isn't taking place start activity and create new log entry
		if (count == MAX_TOKENS && activity == false)
		{
			activity = true;

			HAL_RTC_GetTime(&hrtc, &activity_log[log_index].start_time, RTC_FORMAT_BIN);
			HAL_RTC_GetDate(&hrtc, &activity_log[log_index].start_date, RTC_FORMAT_BIN);

		}
	}

	//regardless of queue state every token lifespan is resetted to reflect activity duration
	for (int i = 0; i < MAX_TOKENS; i++)
		{
			if(tokens[i] == true)
				token_time[i] = TOKEN_DURATION;
		}
}
```
Since there's no distinction between tokens, when the number of tokens exceeds the maximum no new token is generated and all existing tokens' lifespan is resetted, which is functionally the same as generating a new token and discarding the oldest one.