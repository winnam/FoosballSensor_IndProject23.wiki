# Writing Code For Teams

Codes are almost identical, except for the displayed team name on the LCD (ex. "Red Team Score" versus "Blue Team Score"). On this page, I will explain each method used in the code. 

successAudio() : Turns the buzzer on and off to make a success sound effect, letting the player know they won.

resetGame() : Resets the score counter along with the score displayed on the LCD.

goalAudio() : Turns the buzzer on to quickly make a noise when a goal is scored.

counterBreak() : Keeps track of how many times the score is increased. This is used when the IR break beam is detected as broken.