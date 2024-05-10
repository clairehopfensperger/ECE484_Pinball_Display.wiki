## Objective:
My goal is to make a pinball display that not only includes relevant information to the game play, but also enhances the player's experience. The display will show the player's earned points, each level's goal amount of points to earn to progress to the next level, how many balls the player has left for each round, and what level the player is on. Along with creating an interesting display, I must also connect each aspect of the pinball game together and ensure effective integration.

#### Additional ideas to enhance the display:
- Display highest score/level reached for the player to try to beat
- Include little screens that have moving characters/emotes that relate to the theme and react to different player actions such as passing a level or losing
- Play music related to our theme during the game play

<br>

## Project Plan:
- Plan out how I want to display necessary game information
- Wire up test-setups for display
- Program Arduino to test the test-setups
- Create real display for pinball game and integrate working test-setups
- Plan out game play and how each aspect of pinball game will be integrated and connected
- Integrate different aspects of pinball game with display
- Decorate physical display to incorporate theme
- If time permits, incorporate more decorative electronic elements to enhance display

<br>

## More Project Details:
In order to adequately implement the game play with the pinball machine, I plan to connect the field and the display via SPI communication between two Arduino boards. The display will have the parent Arduino and will hold all of the game logic, and the field will have the child Arduino. The child Arduino will send information to the parent Arduino about how many points the player earned by getting balls in different holes, and the parent Arduino will send information to the child Arduino about whether or not ball release is necessary based on if the player gained enough points to progress to the next level.

<br>

<!--
## Game Logic FSM
-->

## Components:
- Arduino
- LCDs
- Jumper wires

#### Possible additions:
- I2C OLED Display Module
- Buzzers or speakers
- Colorful LEDs
<br>

___
### Next page: <a href="https://github.com/clairehopfensperger/ECE484_Pinball_Display/wiki/B.-Project-Overview">B. Project Overview</a>
