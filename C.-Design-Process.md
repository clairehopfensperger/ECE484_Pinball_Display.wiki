## Main Steps:
<ol>
<li> Set up SPI communication protocol between two Arduinos using Arduino IDE </li>
<li> Create basic game logic with small circuit and SPI communication </li>
<li> Design and produce display </li>
<li> Establish ball drop detection method </li>
<li> Integrate display with pinball field </li>
<li> Revise game logic </li>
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
<br><br><br>

## Display Design (Step 3)
I wanted to create a nice quality display for our pinball machine that would be a step up from the cardboard piece that came with the kit. I decided to design a display piece on Autodesk Fusion and then laser-cut it out using the Glowforge Laser Cutter in the Miami University [Makerspace](https://libguides.lib.miamioh.edu/create/makerspace).
<br>

I used this [Fusion 360 Sketch Basics](https://www.youtube.com/watch?v=zxnlBdMTD9Q) video as guidance for designing my display. The middle rectangle is where the LCD screen will fit, and the notches in the bottom left and right of the design are for the display to fit on top of the pinball machine.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/display_v0.jpg" width = 600>
  <br>
  Autodesk Fusion pinball display sketch.
</p>
<br>

After designing the display, I laser-cut it out, and I got a clear, acrylic pinball display.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/display_v1.JPG" width = 600>
  <br>
  Laser cut acrylic pinball display.
</p>
<br>

To make the display Barbie-themed, I taped pink construction paper to one side of the display and placed vinyl Barbie stickers I created on the opposite side of the display. I made the vinyl stickers with the Silhouette Machine in the [Makerspace](https://libguides.lib.miamioh.edu/create/makerspace).

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/display_v3.JPG" width = 600>
  <br>
  Barbie-themed pinball display.
</p>
<br><br>

## Ball Drop Detection (Step 4)
<br>

## Integration (Step 5)
<br>

___
### Next page: <a href="https://github.com/clairehopfensperger/ECE484_Pinball_Display/wiki/D.-Cost-Analysis">D. Cost Analysis</a>


