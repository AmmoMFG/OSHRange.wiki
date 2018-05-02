The shot timer is the first completion goal on the [Roadmap](https://github.com/AmmoMFG/OSHRange/wiki/Roadmap)

## Hardware

For development, an Arduino Nano is the board of choice, they're simple, cheap, and small. For HWV2.0 a custom board that contains an Atmel CPU that's compatible with the Nano will be used.

The hardware is what lets the software do it's thing, and the hardware needs to be able to understand it's environment in order to do things.

1. Take input from a set of buttons: Start, Review (Next, Previous)
2. Drive a Piezo Buzzer
3. Have a microphone to listen for shots
4. Have a "gain" knob, that will adjust the microphone gain and where sounds clip.
5. Have a screen that will display output: (Total time, Split Time, Number of Shots)

## Software Requirements

While the software is still in it's infancy, defining requirements is an important first step.

### Features

* Random start between 2 and 6 seconds (hard-coded for V1.0)
* Timer starts at buzzer
* System will record up to 100 shots
* System will calculate Split Average, Total Time, and Number of Shots fired.
* System will update the screen with Split Average, Total Time and Number of Shots if it's been idle for 3 seconds
