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

### Step 1:
I found this [tutorial](https://circuitdigest.com/microcontroller-projects/arduino-spi-communication-tutorial) online that did a great job of walking me through the steps of making a basic SPI program. After following it, I had two Arduinos effectively communicating with each other.
<br><br>

#### Demo 1: [Arduino SPI Communication Setup V0](https://www.youtube.com/watch?v=YnTJ2PeujK8)
In this demo 1 video, I am demonstrating the SPI communication protocol that I established by following the tutorial linked above. As I press a button connected to the "Parent" Arduino on the left, an LED connected to the "Child" Arduino on the right lights up, and when I press a button connected to the "Child" Arduino, an LED connected to the "Parent" Arduino lights up.
<br><br>

### Step 1.5: 
Once I got SPI communication working between two Arduinos with the tutorial, I implemented some basic game logic with my SPI setup. I decided to switch which Arduino was the "Parent" and which one was the "Child" because I wanted the button presses (representing ball detection) to trigger the communication protocol, so I needed the Arduino with the buttons to be the "Parent." The basic game logic worked where the the three buttons connected to the "Parent" Arduino would add points to the total points being displayed on the LCD connected to the "Child" Arduino. The three buttons represent different holes on the game field that have different values. As balls drop in the holes, the correlating points are added to the total points.
<br><br>

#### Demo 2: [Arduino SPI Communication Setup V1 / Game Logic V0](https://www.youtube.com/watch?v=i6QetfeD6To)
In this demo 2 video, I have built on the previous V0 setup where now I have an LCD screen connected to the "Child" Arduino and have 3 functioning buttons connected to the "Parent" Arduino. As I press the buttons connected to the "Parent" Arduino, the LCD screen connected to the "Child" Arduino counts up the points. The bottom button is worth 5 points, the middle button is worth 20 points, and the top button is worth 50 points.
<br><br>

### Step 2: 
Once I got some basic game logic working, I wanted to make the game logic closer to our final product so it would be quicker integration once my team got all of their components together. Now, the player has a goal amount of points to reach, and if they decrease the goal points down to 0 with three button clicks (representing three launched balls), then they move on to the next level. As the player advances through the levels, the goal amount of points increases. If the player does not decrease the goal points to 0 with three button clicks, then they lose the game.
<br><br>

#### Demo 3: [Game Logic V1](https://www.youtube.com/watch?v=vh4atqhr8vQ&list=PLrB00mZhT3NktwohOS4XZ3T9z_hvCDDn0&index=3)
In this demo 2 video, I have built on the previous game logic V0 setup. The improved game logic is as described above, and the game information is shown on the LCD screen and updated as the player clicks the buttons.
<br><br>

After setting up working SPI communication between two Arduinos with a good idea of the game logic my group will be using, I could move onto designing and producing the pinball display.
<br><br><br>

## Display Design (Step 3)
I wanted to create a nice quality display for our pinball machine that would be a step up from the cardboard piece that came with the kit. I decided to design a display piece on Autodesk Fusion and fabricate it in the Miami University [Makerspace](https://libguides.lib.miamioh.edu/create/makerspace).
<br>

I used this [Fusion 360 Sketch Basics](https://www.youtube.com/watch?v=zxnlBdMTD9Q) video as guidance for designing my display. The middle rectangle is where the LCD screen will fit, and the notches in the bottom left and right of the design are for the display to fit on top of the pinball machine.

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/display_v0.jpg" width = 600>
  <br>
  Autodesk Fusion pinball display sketch.
</p>
<br>

After designing the display, I laser-cut it out using the Glowforge Laser Cutter in the [Makerspace](https://libguides.lib.miamioh.edu/create/makerspace), and I got a clear, acrylic pinball display.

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
In order to effectively detect balls dropping in holes on the play field, I decided to use [IR sensors](https://www.amazon.com/dp/B07W97H2WS?psc=1&ref=ppx_yo2ov_dt_b_product_details), and this method of detection was recommended by Parker Murphy. I taped the sensors to the underside of the field behind each of the holes, and I adjusted their sensor distance to detect the distance of their holes.
<br><br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/setup_v2_3.JPG" width = 500>
  <br>
  Underside of pinball field showing ball detection IR sensors and field Arduino setup.
</p>
<br><br>

// ***Tinkercad pic and schematic of field arduino setup
<br>


## Integration (Step 5)
Once the ball detection was working, I could connect the display, field, and game logic together. I 
<br>

// ***Tinkercad pic and schematic of display arduino setup

<br>

<p align = "center">
  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/final_SPI_setup.png" width = 600>
  <br>
  Tinkercad visual circuit setup for final integration design.
  <br><br>

  <img src = "https://github.com/clairehopfensperger/ECE484_Pinball_Display/blob/main/Media/final_SPI_setup_schematic.png" width = 600>
  <br>
  Tinkercad schematic for final integration design.
</p>
<br><br>


## Revisions (Step 6)


___
### Next page: <a href="https://github.com/clairehopfensperger/ECE484_Pinball_Display/wiki/D.-Cost-Analysis">D. Cost Analysis</a>


