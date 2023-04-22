# **Welcome to the FoosballSensor_IndProject23 wiki!**
<p align="center">
  <img width="460" height="300" src="https://user-images.githubusercontent.com/89352294/232250856-65163c73-4800-40e8-9ee7-25a7aa7f81cc.jpg">
</p>

## **On this Home page, I will share a Table of Contents for this Wiki:**

<p align="center">
1. Written Proposal
</p>
<p align="center">
2. Sensor Used For Project
</p>
<p align="center">
3. Additional Items Purchased for Project
</p>
<p align="center">
4. Writing Code for Teams
</p>
<p align="center">
5. Final Result/Power Reduction
</p>

## Written Proposal

For my Individual Project, I would like to modify a foosball table. My plan is to purchase a build-your-own foosball table that I can make embedded system additions on.


When players forget to tally their own score, it can cause issues when playing the game along with arguments between competitors. Instead of having players keep track of their own score, I would like to add an automatic scorekeeper in each player’s goal. I am planning to achieve this idea by adding touch sensors that the foosball ball can land on when dropped into the goal. Once the ball hits the sensor, I want to build a code that counts the detected motion as a goal. From there, it would add a tally to the player’s score along with some form of success audio (adding audio such as “SCORE!” with background music). So players know what their score is, I am planning on adding a LCD to each side of the foosball table, with each displaying the score that the player has earned so far. 

Here is a drawn out version of my ideal placement of the modifications:
![IMG-4518 (1)](https://user-images.githubusercontent.com/89352294/221012466-7c070170-6b14-4d72-bb83-06fb48c75b84.jpg)


An additional idea that I came up with if I have extra time is adding an LED strip to the table. My goal would be to line the LED strip along the perimeter and have it go off when a goal is detected. Depending on which player scores, the LED will light up to whichever color the player's foosball team is. For example, if the person using the red players scores, I would have the LED light up with the color red.

## Sensors Used For Project
At the beginning of this project, I had intended to use a touch sensor that the foosball could land on (As seen in the picture below).
<p align="center">
  <img width="500" height="300" src="https://user-images.githubusercontent.com/89352294/232252213-a93b38f0-f5b2-4b8b-a5b4-9f5b792f4746.png">
</p>
Doing more research into the touch sensors, I found two different types (Displayed Below).

<p align="center">
  <img width="500" height="250" src="https://user-images.githubusercontent.com/89352294/232251711-97244ca5-b268-461b-8b45-3fab4d2a6047.png">
  <img width="500" height="250" src="https://user-images.githubusercontent.com/89352294/232251717-74ab27fc-ee08-4b10-94cc-4f844cb5e688.png">
</p>

Unfortunately, the touch sensors would not work with this project since the soccer ball used to play with is made of nylon. Since both types of touch sensors need some form of metal in order to detect the movement, I needed to look elsewhere for sensors. From there, I looked into a limit switch (Displayed Below), however, the pressure needed to activate the switch was more than the typical force of scoring a goal. I did not want to rely on the strength a player hits the ball (because of how uncertain it is), rather, detect if it goes into the goal.

<p align="center">
  <img width="500" height="250" src="https://user-images.githubusercontent.com/89352294/232251722-a683a708-3aa7-4c5a-8636-019094254802.png">
</p>

I asked for some advice from Dr. Van Scoy, a professor at Miami University who had previously made an AI foosball table for his senior design project. I talked to him about the different types of sensors I had researched and also mentioned a new type I had found online, a break beam sensor, that may also be a solution to the problem. Van Scoy had suggested I either stick with a limit swith saying "_The limit switch looks like it may work if the ball is heavy enough to activate the switch_" or I choose the break beam sensor. He had mentioned using something similar to the break beam sensor for his project by combining a photoresistor and a LED. I ended up choosing the IR Break Beam sensor since it did not rely on brute strength to activate, and it also fit better with the space provided in the foosball table I later purchased.

**Final Purchase:**
<p align="center">
  <img width="500" height="250" src="https://user-images.githubusercontent.com/89352294/232251723-553f85c1-cc66-4f6a-9d40-1e2ff771295f.png">
</p>

## Additional Items Used For This Project
**On this page, I am going to list all the parts used in this project:**

_Note, the # within each () is the amount of of said item purchased_
***

* Adafruit Industries IR Break Beam Sensors (2)

* Keyestudio 1602 LCD (2)

* Breadboards (2 normal, 2 small)

* Buttons (2)

* Buzzer (2)

* Wires

* Arduino Uno (2)

* Foosball Table (1)

* 5V Power Supply (1)

* WS2812B LED Strip (2)


**Total Cost: ~$200**

_Some items I already had before starting the project, but this is an estimate of how much it costs to make from scratch._

<p align="center">
  <img width="460" height="300" src="https://user-images.githubusercontent.com/89352294/232253303-6d5aed97-0b15-421d-8c75-3db2579f91cb.jpg">
</p>

## Writing Code For Teams

The codes are almost identical, except for the displayed team name on the LCD (ex. "Red Team Score" versus "Blue Team Score") and the color filled in the LED strips. On this page, I will explain each method used in the code. 

**successAudio()** : Turns the buzzer on and off to make a success sound effect, letting the player know they won. This also includes flashing the LED strip along with the noise of the buzzer.

**resetGame()** : Resets the score counter along with the score displayed on the LCD.

**goalAudio()** : Turns the buzzer on to quickly make a noise when a goal is scored.

**counterBreak()** : Keeps track of how many times the score is increased. This is used when the IR break beam is detected as broken, also where I call blueColor() for blue team and redColor() for red team.

**blueColor()** : The method called to light up the LED strip as blue for 0.5 seconds.

**redColor()** : The method called to light up the LED strip as red for 0.5 seconds.

## Final Result/Power Reduction

At the end of my project, I was able to get the automatic scoring on the foosball table working! 

**Here is a summary of how to program works** :

When a goal is scored via the Red team, for example, a buzzer goes off along with the LED strip lighting up red. The LCD for the Red team also updates once a goal is scored, all the way up to 10 points. Once it reaches 10 points, it has a victory buzz song played with flashing red lights along with the LCD displaying "You Win! Congrats Red!!" before resetting the score back to zero. The same happens for the Blue team, except the lights flash blue. For the losing team I have created a button that, when pressed, displays a message on the LCD saying "Better Luck Next Time!" before resetting the team's score back to zero.

**Here is a demo of the project working as described above** : 

<p align="center">
  <img width="500" height="250" src="https://user-images.githubusercontent.com/89352294/232637493-72b30cdd-16a3-423d-a6e4-685c17bbc85e.jpg">
</p>

<p align="center">
  <img width="400" height="250" src="https://user-images.githubusercontent.com/89352294/232637543-8d5173af-35b6-4062-aa51-c01acda4a4bd.jpg">
</p>

<p align="center">
  <img width="500" height="400" src="https://user-images.githubusercontent.com/89352294/232637590-c8c551d9-ebec-4e0c-88da-d67d26b7469b.jpg">
</p>

* Practice Game Demo - https://youtube.com/shorts/_0YjGu8OS1Q

* Victory Flash/Reset Demo - https://youtube.com/shorts/jS1jXmsM9Xk

* Score/Reset Button Demo - https://youtube.com/shorts/jnEVVzZplds

**Power Reduction** :

As for power reduction, instead of using both 5V ports on each Arduino, I ended up using one 5V external power supply to run through the entire electronic setup of the table. Also by using an external power supply, my project does not rely on being connected through a laptop once both Arduino have been programmed with their respective codes.