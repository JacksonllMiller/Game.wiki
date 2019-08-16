![](https://i.imgur.com/BFNl81K.jpg)

Plan for the design of my game.

***

## Dependencies 
Labels - UI element used in order to display text on the design of my game.

Text Box - UI element used to allow players to input their team names.

Panel - The game panel allows certain variables to exist within it's limits.

## Variables
Score - The score will be recorded as an 'integer'.

Time - The time will be displayed as 

Area - The area will be set and limited with a 'rectangle'.

Paddles - The paddles will be implemented as 'Bitmaps'.

Ball - The ball will be implemented as a 'Bitmap'.

## Inputs
Player's seperate team names.

Mouse click in order to start and stop the running of the game.

Moving up and down arrow etc, keys in order to move the paddles up and down the panel.

## Outputs
Display time remaining.

Display score.

Display team names.

Ball moving across the panel.

Paddles moving up and down the panel.

## Processing
The program needs to move the ball across the panel while also using random ball speeds in order to introduce difficulty (pnlGame).
A timer will be used in order animate the paddles moving.
This includes scanning for the KeyDown event indicating the set keys are down, allowing the paddles to move.
A KeyUp event also needs to be registered to enable smooth movement indicating when the keys have been released.
The program also needs to check for collisions between both the ball and the area limit (pnlGame), rebounding the ball.
Check collisions between the ball and paddles, as well as when the ball hits either end of the game area (pnlGame).
Then can update the score of which ever team necessary according to the code.
If a certain time limit is reached, implement a speed increase.

## Relevant Implications 
Usability - The usability of my game will be very simplistic and easy to all who use it. This will be done by having very clear instructions along with limited screen clutter and buttons. Designing my game in such a way will mean the usability of the program is covered.

Functionality - The functionality of my program will be covered by ensuring that I complete detailed testing of every possible function within my program. Doing this will ensure that no issues will arise suddenly whilst in use, therefore avoiding low quality experiences for the user.

Legal - I will be creating my own game paddles plus ball using photoshop in order to avoid using images that may not allow for use of of them. This is a simple solution to a possible issue that will only take me a short period of time.

## Pseudo-code
Display initial game screen.

Declare the specific variables that will be used.

Display the instruction box.

Accept two valid team names.

Display correct number of lives.

Display correct time.

When the player clicks 'Start', enable all timers in order to start the game.

Repeat.

Move the ball across the game panel.

Move each player's paddle up or down in response to the specific key actions.

If the ball reaches either end of the game area then, place ball in the middle of the screen.

Increase score by 1.

Decrease lives by 1.

Display new lives and score.

Until the player clicks the 'Stop' button or the game ends due to minimum lives.

***

