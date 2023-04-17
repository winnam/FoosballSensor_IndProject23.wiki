# Writing Code For Teams

The codes are almost identical, except for the displayed team name on the LCD (ex. "Red Team Score" versus "Blue Team Score") and the color filled in the LED strips. On this page, I will explain each method used in the code. 

**successAudio()** : Turns the buzzer on and off to make a success sound effect, letting the player know they won. This also includes flashing the LED strip along with the noise of the buzzer.

**resetGame()** : Resets the score counter along with the score displayed on the LCD.

**goalAudio()** : Turns the buzzer on to quickly make a noise when a goal is scored.

**counterBreak()** : Keeps track of how many times the score is increased. This is used when the IR break beam is detected as broken, also where I call blueColor() for blue team and redColor() for red team.

**blueColor()** : The method called to light up the LED strip as blue for 0.5 seconds.

**redColor()** : The method called to light up the LED strip as red for 0.5 seconds.