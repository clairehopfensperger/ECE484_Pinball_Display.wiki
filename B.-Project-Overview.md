## Project Overview
I created the game logic for my group's Barbie pinball machine, established a way to communicate between the display and the game field, implemented ball drop detection on the field, and helped decorate the machine.
<br><br>

## Main Features
- SPI communication between display Arduino and game field Arduino
- Pinball game logic
- LCD screen that displays points needed to reach next level, player's current level, and time left for the game
- Ball drop detection using IR sensors
- Machine display made of acrylic and vinyl stickers
- Decorated machine with pink paper, assorted Barbie stickers, and gems.
<br>

## SPI Communication Protocol

### What is SPI?
SPI (Serial Peripheral Interface) is a serial communication protocol that allows data to be sent and received simultaneously. SPI uses a "Parent" microcontroller and a "Child" microcontroller, and it requires one "Parent" and at least one "Child." SPI requires the microcontrollers to have clocks because it is synchronous serial communication. ([Source](https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial))
<br>

### How I Use SPI
By following this [tutorial](https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial), I was able to set up SPI communication between two Arduinos. I used one Arduino to control the display and a second Arduino to control the field. The display Arduino acts as the "Child" and the field Arduino acts as the "Parent." The "Parent" field Arduino sends how many points the player earns to the "Child" display Arduino, and the "Child" display Arduino controls the game logic and updates the LCD screen.
<br><br>

## Game Logic

