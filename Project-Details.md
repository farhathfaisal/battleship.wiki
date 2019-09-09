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




















