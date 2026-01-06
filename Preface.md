Hi everyone, this wiki shows my project made on a Nucleo-64 STM32F401 board. 
This project allows the board to manage a temporized token queue used to track an activity of some kind (for example the use of a fishing net on a boat).

The board receives a signal from the monitored activity (in the case of the fishing net the signal would be provided from a magnet attached to the rotating part, read by a proximity sensor connected to the net) and generates a token in response.
When a set number of token is generated the board considers the activity to be started. Each token is deleted after a set amount of time and when the queue is empty the board considers the activity to be stopped.
Whenever a token is added all the tokens lifespan is resetted, this way if no more signals are sent to the board the activity will last the same amount of time (corresponding to the full duration of each token) regardless of how long it took for the tokens to be generated.

To prevent limit cases such as the signal being always on (for example if the magnet randomly stops over the sensor) the board always confronts the current ADC reading with the last one and generates a token only when it goes from a 0 to a 1.

The board automatically sends the activity log every set amount of time through UART (unfortunately the board isn't provided with any wireless communication module) using DMA so that it doesn't have to stop the readings while it's transmitting.

Together with the CubeIDE files containing the code to upload to the board I also included a simple Python algorhythm to communicate with the board automatically from PC.

The number of tokens, their lifespan and the interval between log transmissions are customizable, more details are provided in the XXX section.
