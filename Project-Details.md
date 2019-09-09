# Code base Documentation
## DeploymentController.vb

HandleDeploymentInput():

This function identified user's input, for example, user presses ESC Key it will return to the Main menu. if user presses the UP,Left,Down,UP Key is will change the direction of ships.

DoDeployClick():

This function is about moving ships around the whole grid.


DrawDeployment():

This function draws all buttons and ships in the game.


GetShipMouseIsOver():

This function will return the name of ship if Mouse is over that ship.

## DiscoveryController.vb

HandleDiscoveryInput():

This function checks which key that user pressed, if user presses ESC key is will return to the Main menu, if user clicks the left mouse button it will call DoAttack() function.

DoAttack():

This function will get the position that mouse clicks and convert it to the row and column on he grid.

DrawDiscovery():

This function draws the grids for human players and the Computer Players, and Draw the texts of Shots, hits and missed.

## EndingGameController.vb

DrawEndOfGame():

This function draws the result of game, it will show "YOU LOSE!" or "-- WINNER --" statement after the game.

HandleEndOfGameInput():

This function handle the input at the end of games, and read the high score.

## GameController.vb

CurrentState():

This function returns to the current state if the game. indicating which screen is using.

HumanPlayer():

This function returns to the human player and set the value.

ComputerPlayer():

This function returns to the Computer Player and set the value.

StartGame():

This function creates the game, select AI option, creates player, add handler and add new state.

EndGame():

This function removes handler after the game.

PlayHitSequence():

if player hits, this function will show animation, and add explosion the play the sound effect of hit.

PlayMissSequence():

if player miss, this function will show animation, and add splash the play the sound effect of miss.

AttackCompleted():

This function will check the result after the player attack is completed and if its hit, miss or game over, different functions will be called. 

EndDeployment():

This function will add human and AI player and switch the state.

Attack():

This function will check the result of attack.

AIAttack():

This function will check the result of attack from AI player.

CheckAttackResult():

Check the result of attack and switch to the AI to attack.

HandleUserInput():

Go through the current state and update animations.

DrawScreen():

Go through the current state and draw animations.

AddNewState():

Add new state and push it into stack.

SwitchState():

Ends Current state and add a new state.

EndCurrentState():

End the current state and remove it from stack.

## GameLogic().vb

Main():

Open a 800*600 window and load resources then display the background music. calls the handle user input function and draw screen function.

## GameResources.vb

load fonts, images, sounds, background musics.

GameFont():

Returns font based on its name.

GameImage():

Returns image based on its name.

GameSound():

Returns sound based on its name.

GameMusic():

Returns music based on its name.

LoadResources():

Changes the screen size into 800*600, the show loading screen, message an loading music and sounds.

ShowLoadingScreen():

loads background, refresh the screen and process events then calls PlaySwinGameIntro() function.

PlaySwinGameIntro():

Draws bitmap, refresh screen and process events.

ShowMessage():

Draw bitmap then draw text lines and display the message, after that refresh screen and process events.

EndLoadingScreen():

Clear the screen and free resources.

NewFont():

Add new font. new image, New Transparent Color Image, New Sound, and new music.

FreeFonts():

Free font. image, Transparent Color Image, Sound, and music that has been created.

## GameState.vb

it represents the state of game. it used to control the action and view displayed to the player.

## HighScoreController.vb

LoadScores():

Load highscore.txt file, and created a new score into that file.

SaveScores():

Load highscore.txt file, and write the new score into that file.

DrawHighScores():

Load highscore.txt file, and call SwinGame.DrawText() function to draw the score.

HandleHighScoreInput():

Handle high score input, and read the key during the end current state.

ReadHighScore():

Reads score, create a new state, save s score value and reads the text from the user convert the text into ASCII, remove the old score and put the new one in.

## MenuController.vb

HandleMainMenuInput():

Handles the processing of user input when the main menu is showing.

HandleGameMenuInput():

Handle input in the game menu. Player can return to the game, surrender, or quit entirely

HandleMenuInput():

Handles input for the specified menu.

DrawMainMenu():

Draws the main menu to the screen.

DrawGameMenu():

Draws the Game menu to the screen.

DrawSettings():

Draws the settings menu to the screen.

DrawButtons():

Draw the buttons associated with a top level menu.

DrawButtons():

Draws the menu at the indicated level.

IsMouseOverButton():

Determined if the mouse is over one of the button in the main menu.

IsMouseOverMenu():

Checks if the mouse is over one of the buttons in a menu.

PerformMenuAction():

A button has been clicked, perform the associated action.

PerformMainMenuAction():

The main menu was clicked, perform the button's action.

PerformSetupMenuAction():

The setup menu was clicked, perform the button's action.

PerformGameMenuAction():

The game menu was clicked, perform the button's action.

## UtilityFunctions.vb

IsMouseInRectangle():

Determines if the mouse is in a given rectangle.

DrawField():

Draws a large field using the grid and the indicated player's ships.

DrawSmallField():

Draws a small field, showing the attacks made and the locations of the player's ships.

DrawCustomField():

Draws the player's grid and ships.

Message() :

The message to display.

DrawMessage():

Draws the message to the screen.

DrawBackground()

Draws the background for the current state of the game.

AddAnimation():

Shows the animation on a point.

UpdateAnimations():

Updates the added animation.

DrawAnimations():

Draws animations.

DrawAnimationSequence():

Draws animations on Cells.

































































































