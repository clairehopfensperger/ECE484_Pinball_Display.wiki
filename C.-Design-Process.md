## Main Steps:
<ol>
<li> Set up SPI communication protocol between two Arduinos using Arduino IDE </li>
<li> Create basic game logic with small circuit and SPI communication </li>
<li> Design and produce display </li>
<li> Establish ball drop detection method </li>
<li> Integrate display with pinball field </li>
</ol>
<br>

## SPI (Steps 1 and 2)
My first goal for this project was to set up SPI communication between two Arduinos. I did this first because I knew that this communication protocol would be imperative to the success of our pinball machine. Without it, the display and game field would not be able to communicate with one another. 
<br>

I found this [tutorial](https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial) online that did a great job of walking me through the steps of making a basic SPI program. After following it, I had two Arduinos effectively communicating with each other.
<br><br>

#### Demo 1: [Arduino SPI Communication Setup V0](https://www.youtube.com/watch?v=YnTJ2PeujK8)
In this demo 1 video, I am demonstrating the SPI communication protocol that I established by following the tutorial linked above. As I press a button connected to the "Parent" Arduino on the left, an LED connected to the "Child" Arduino on the right lights up, and when I press a button connected to the "Child" Arduino, an LED connected to the "Parent" Arduino lights up.
<br><br>

#### Demo 2: [Arduino SPI Communication Setup V1](https://www.youtube.com/watch?v=i6QetfeD6To)
In this demo 2 video, I have built on the previous V0 setup where now I have an LCD screen connected to the "Parent" Arduino and have 3 functioning buttons connected to the "Child" Arduino. As I press the buttons connected to the "Child" Arduino, the LCD screen connected to the "Parent" Arduino counts up the points. The bottom button is worth 5 points, the middle button is worth 20 points, and the top button is worth 50 points.
<br><br>

After setting up working SPI communication between two Arduinos with a vague idea of game logic, I could move onto designing and producing the pinball display.
<br><br>

## Display Design

