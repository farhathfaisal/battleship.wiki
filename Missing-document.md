## DiscoveryController.vb
HandleDiscoveryInput():

This function checks which key that user pressed, if user presses ESC key is will return to the Main menu, if user clicks the left mouse button it will call DoAttack() function.

DrawDiscovery():

This function draws the grids for human players and the Computer Players, and Draw the texts of Shots, hits and missed.

## EndingGameController.vb
DrawEndOfGame():

This function draws the result of game, it will show "YOU LOSE!" or "-- WINNER --" statement after the game.

## GameController.vb
PlayHitSequence():

if player hits, this function will show animation, and add explosion the play the sound effect of hit.

PlayMissSequence():

if player miss, this function will show animation, and add splash the play the sound effect of miss.

AttackCompleted():

This function will check the result after the player attack is completed and if its hit, miss or game over, different functions will be called

## GameResources.vb
LoadFonts():

load fonts from res files.

LoadImages():

Load images of backgrounds deployment and ships from res file.
LoadSounds():

Load sounds from res files.

LoadMusic():

Load background music from res files.	

ShowLoadingScreen():

loads background, refresh the screen and process events then calls PlaySwinGameIntro() function.

PlaySwinGameIntro():

Draws bitmap, refresh screen and process events to build the introduction screen.

ShowMessage():

Draw bitmap then draw text lines and display the message, after that refresh screen and process events.

EndLoadingScreen():

Clear the screen and free resources.

NewFont():

Add new font into the game. 

newImage():

Add new image into the game.

NewTransparentColorImage():

Add New Transparent Color Image into the game.

NewSound():

Add New Sound into the game.

NewMusic():

Add new music into the game.

FreeFonts():FreeImages():FreeSounds():FreeMusic():FreeResources():

Free those resources we have created before.

## UtilityFunctions.vb

AddExplosio()

Add new animation into the game which called explosion;

AddSplash():

Add new animation into the game which called explosion;

AddAnimation():

Shows the animation on a point. It will be set into a specific cell and load a script called “splash.txt” as well.

UpdateAnimations():

It will create a new list into array, and multiple animations will be created then it will remove the animations and free the sprites which have been created before.

DrawAnimations():

Draws animations into the game file.

DrawAnimationSequence():

Draws multiple animations on Cells based on the number of cells that have been created before.









## Shipsname.vb

**public enum ShipName**

The names of all of the ships.

## ship.vb

**public int Column**

The Column location of the ship.

**public Direction Direction**

The direction of the ship.

**public void Hit()**

hit result plus 1

## Player.vb

**Public ReadOnly Property Score()**

Returns the value about the score.if the game lose will return 0.game win will return the score.

**Public Overridable Sub RandomizeDeployment()**

Randomly deployed player hits.

## AIHardpalyer.vb,AIMediumPlayer.vb

**Public Sub New(ByVal game As BattleShipsGame)**

Call other functions
