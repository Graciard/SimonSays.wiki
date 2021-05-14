# Welcome to the SimonSays wiki!

## Uploading to the Arduino Uno
The Simon_Says file contains the Arduino project file named Simon_Says, an index.zip file that contains the keypad library, and pin_sheet.xlsx that has the pinout for the Arduino Uno Board. 

Add the keypad library to the Arduino IDE by placing the index.zip file in arduino\libraries\.

Then upload the Simon_Says.ino file to the board using the IDE's upload feature.

## Playing the Game
There are 5 phases to Simon Says. LEDs will blink in a set random sequence. The number of LEDs that blink is the current phase of the game. For example, Phase One will have one LED blink. Phase Two will have two LEDs blink. This pattern continues for all five phases. After the sequence is shown, the player must repeat the sequence on the keypad, in the correct order, to continue to the next phase. If the input sequence is incorrect, the game will restart at Phase One with a new random sequence. Once all Five Phases are completed, the RGB Correct/Incorrect light will cycle through several colors until the game is reset.

## Video Demonstrating the Game:
https://www.youtube.com/watch?v=a-Yvf_UIWDY