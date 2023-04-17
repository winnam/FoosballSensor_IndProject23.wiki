At the end of my project, I was able to get the automatic scoring on the foosball table working! 

**Here is a summary of how to program works** :

When a goal is scored via the Red team, for example, a buzzer goes off along with the LED strip lighting up red. The LCD for the Red team also updates once a goal is scored, all the way up to 10 points. Once it reaches 10 points, it has a victory buzz song played with flashing red lights along with the LCD displaying "You Win! Congrats Red!!" before resetting the score back to zero. The same happens for the Blue team, except the lights flash blue. For the losing team I have created a button that, when pressed, displays a message on the LCD saying "Better Luck Next Time!" before resetting the team's score back to zero.

**Here is a demo of the project working as described above** : 

**Power Reduction** :

As for power reduction, instead of using both 5V ports on each Arduino, I ended up using one 5V external power supply to run through the entire electronic setup of the table. Also by using an external power supply, my project does not rely on being connected through a laptop once both Arduino have been programmed with their respective codes.