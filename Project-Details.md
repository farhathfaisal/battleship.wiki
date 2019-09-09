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

## AIHardPlayer.vb

Class AIHardPlayer: 

Create a class about AIHardplay. It means creating an AIplayer with hard mode. AI can manipulate the player's opponent to play the game. When the AI does not hit the ship, it will randomly select another target. If the AI hits the ship, it will select adjacent tiles to attack.

Target: 

The goal allows the AI to know more things, such as the target of the shot.

ShotAt(): 

The target shot at a tile. This class is a value of target shots. And return it.
Source()():

 Add this location as the source of the target. Its value is the source that adds this location as the target. It returns the source that added this location as the target.

SameRow(): 

If the source shot and the shoot at shot are on the same Row, then a boolean true is given.

SameColumn(): 

If the source shot and the shoot at shot are on the same Column, then a boolean true is given.
AIStates: The state of AI is private. Currently, there are two states where AI can search for a ship, or if it finds a ship, it will target the same ship. 

Searching: AI is searching for the next target. 

TargetingShip: AI attempts to target a ship. 

HittingShip: The AI is locked on a ship.

GenerateCoords(ByRef row As Integer, ByRef column As Integer): 

GenerateCoords will call the correct method to generate the appropriate shot. The parameter "row" receives the line that will be fired. The parameter "column" receives the column to be fired.

TargetCoords(ByRef row As Integer, ByRef column As Integer): 

SearchCoords will randomly generate an attack target in the grid as long as it has not hit that tile.

SearchCoords(ByRef row As Integer, ByRef column As Integer):

SearchCoords will randomly generate shots within the grid as long as its not hit that tile already

ProcessShot(ByVal row As Integer, ByVal col As Integer, ByVal result As AttackResult): 

ProcessShot is able to process each shot generated and call the correct method belonging to that shot. For example, if it is a miss = do nothing, if it is a hit = process that hit location.

ProcessDestroy(ByVal row As Integer, ByVal col As Integer, ByVal ship As Ship): 

processDetroy is able to handle destroyed ship targets and remove targets. It also calls RemoveShotsAround to remove the target it is attacking.

source = current.Source

Source is nothing if the ship was originally hit in the middle. This then searched forward, rather than backward through the list of targets

RemoveShotsAround(ByVal to Remove As Location):

The function “RemoveShotsAround” will remove targets that belong to the destroyed ship by checking if the source of the targets belong to the destroyed ship. If they don't put them on a new stack. Then clear the targets stack and move all the targets that still need to be shot at back onto the targets stack.

ProcessHit(ByVal row As Integer, ByVal col As Integer):

The function “ProcessHit “takes the last hit position coordinate and asks AddTarget to call the method four times each time, calling a new position around the last hit position to create a target around the position. Then it will set the state of the AI, if it does not search or Targership, then start Reordering the target.

ReOrderTargets():

 ReOrderTargets will optimize the target by reordering it in the stack where the target is located. Putting the most important goals at the top, they will be the first to be hit.

MoveToTopOfStack(ByVal row As Integer, ByVal column As Integer): 

The function “MoveToTopOfStack” will reorder the stack by checking the coordinates of each target. If they have the correct column or row value, it will be moved to the _Match stack, otherwise it will be placed on the _NoMatch stack. Then move all the targets from the _NoMatch stack back to the _Targets stack, and these targets will be at the bottom, making them less important. Move all targets from the _matches stack to the _Targets stack, these targets will be at the top and will be shot there for the first time.

AddTarget(ByVal row As Integer, ByVal column As Integer): AddTarget will add the target it wants to fire to the stack.

## AIMediumPlayer.vb

Class AIMediumPlayer: 

The same as AIHardPlayer.But it is Medium Mode.

Private AIState: 

There are currently two states, AI can search for a ship, or if it has found a ship, it will target at the same ship.

GenerateCoords(ByRef row As Integer, ByRef column As Integer):
 
GenerateCoordinates should generate random shot coordinates only if the ship is not found or the ship has been destroyed and new firing coordinates are required.

TargetCoords(ByRef row As Integer, ByRef column As Integer): 

Use TargetCoords when a ship is hit or you will try to destroy the ship.

SearchCoords(ByRef row As Integer, ByRef column As Integer): 

SearchCoords will randomly generate shots within the grid as long as its not hit that tile already.

ProcessShot(ByVal row As Integer, ByVal col As Integer, ByVal result As AttackResult): 

When a ship is discovered, ProcessShot will be called uppon. It will create a stack containing the targets it is trying to hit. These targets will be around the tile being hit.

AddTarget(ByVal row As Integer, ByVal column As Integer): 

AddTarget will add the target it wants to fire to the stack.

## AIOption.vb

AIOption: 

Choose the different AI levels.

Easy: Easy, total random shooting.

Medium: Medium, marks squares around hits.

Hard: As medium, but removes shots once it misses.

## AIPlayer.vb

Class AIPlayer: 

AIPlayer can deploy ships at any time, with the ability to generate coordinates and shoot at tiles.
Class Location:The location can store the location where the AI player recently hit. Its use determines the difficulty.

Row(): 

The row of the shot.

Column(): 

The column of the shot.

Public Sub New(ByVal row As Integer, ByVal column As Integer):

Sets the last hit made to the local variables.

Public Shared Operator =(ByVal this As Location, ByVal other As Location) As Boolean: 

Check if two locations are equal.or two locations are not equal.

GenerateCoords(ByRef row As Integer, ByRef column As Integer): 

Generate valid rows and columns to target.

ProcessShot(row as integer, col as integer, result as AttackResult): 

The result of the last shot is as follows. Child classes can use it to prepare the next shot.

"result"=The result of the shot

"row"=the row shot

"col"=the column shot

Attack(): 

The AI will continue to attack until the end.

Delay(): 

Wait a short time to simulate thinking time.

## AttackResult.vb

Class AttackResult: AttackResult gives the result after one shot.

Value(): 

The result of the attack.

Ship(): 

The ship, if any, involved in this result.

Text(): 

A textual description of the result.

Row(): 

The row where the attack occurred.

Column(): 

The column where the attack occurred.
Public New(ByVal value As ResultOfAttack, ByVal text As String, ByVal row As Integer, ByVal column As Integer): Set the _Value to the PossibleAttack value.

New(ByVal value As ResultOfAttack, ByVal ship As Ship, ByVal text As String, ByVal row As Integer, ByVal column As Integer): 

Set the _Value to the PossibleAttack value, and the _Ship to the ship.

ToString(): 

Displays the textual information about the attack.

## BattleShipsGame.vb

Class BattleShipsGame: 

The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.

AttackCompletedHandler(ByVal sender As Object, ByVal result As AttackResult): 

The attack delegate type is used to send a notification to the player or AI that the attack is over.

Public AttackCompleted: 

An attack completion event will be triggered after the attack is completed. This is the user interface used to play sound effects etc.

Player(): 

Current player. This value will switch between the two players when they attack.

AddDeployedPlayer(ByVal p As Player): 

AddDeployedPlayer adds two players and will ensure that the AI player deploys all ships.

CompleteDeployment(): 

Assign each player's grid as an enemy grid. This allows each player to check the details on the other side's grid.

Shoot(ByVal row As Integer, ByVal col As Integer): 

The shot will be exchanged between players and checked to see if a player has been killed. It also allows the current player to click on the enemy grid.

## Direction.vb

Direction: The direction the ship can be oriented.

LeftRight: The ship is oriented left/right.

UpDown: The ship is oriented up/down.

## ISeaGrid.vb

ISeaGrid: 

The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

Changed: 

Indicates that the grid has changed.

Item(ByVal row As Integer, ByVal column As Integer): 

Provides access to the given row/column.

HitTile(ByVal row As Integer, ByVal col As Integer): 

Mark the indicated tile as shot.

## Player.vb

Player: 

Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

Game(): 

Returns the game that the player is part of.

Enemy(): 

Sets the grid of the enemy player.

EnemyGrid(): 

The EnemyGrid is a ISeaGrid because you shouldn't be allowed to see the enemies ships.

PlayerGrid(): 

The PlayerGrid is just a normal SeaGrid where the players ships can be deployed and seen.

ReadyToDeploy(): 

ReadyToDeploy returns true if all ships are deployed.

Ship(ByVal name As ShipName): 

Returns the Player's ship with the given name.

Shots(): 

The number of shots the player has made.
Missed(): 

Total number of shots that missed.

Score(): 

Player's score

GetShipEnumerator(): 

Makes it possible to enumerate over the ships the player has.

GetEnumerator(): 

Makes it possible to enumerate over the ships the player has.

Attack(): 

Vitual Attack allows the player to shoot.

Shoot(ByVal row As Integer, ByVal col As Integer): 

Shoot at a given row/column.

RandomizeDeployment():

For each ship to deploy in shipist. Generate random position until the ship can be placed.Try to place ship, if position unplaceable, generate new coordinates

## ResultOfAttack.vb

Public Enum ResultOfAttack:

The result of an attack.This function include Hit,Miss,Destroyed,ShotAlready,GameOver.Hit mean player hit something, Miss mean player missed the target, Destroyed mean Player destroyed a ship, ShotAlready mean the location already shot and Gameover mean game is over.

## SeaGrid.vb

Class SeaGrid: 

The SeaGrid is the grid upon which the ships are deployed.The grid is viewable via the ISeaGrid interface as a read only grid. This can be used in conjuncture with the SeaGridAdapter to mask the position of the ships.

Public Event Changed As EventHandler Implements ISeaGrid.Changed: 

The sea grid has changed and should be redrawn.

Width(): 

The width of the sea grid.

Height(): 

The height of the sea grid.

ShipsKilled(): 

ShipsKilled shows the number of ships killed.

Item(ByVal x As Integer, ByVal y As Integer): 

Show the tile view.

AllDeployed(): 

AllDeployed checks if all the ships are deployed.

Public Sub New(ByVal ships As Dictionary(Of ShipName, Ship)): 

SeaGrid constructor, a seagrid has a number of tiles stored in an array.

MoveShip(ByVal row As Integer, ByVal col As Integer, ByVal ship As ShipName, ByVal direction As Direction): 

MoveShips allows for ships to be placed on the seagrid.

AddShip(ByVal row As Integer, ByVal col As Integer, ByVal direction As Direction, ByVal newShip As Ship): 

AddShip add a ship to the SeaGrid.

HitTile(ByVal row As Integer, ByVal col As Integer): 

HitTile hits a tile at a row/col, and whatever tile has been hit, a result will be displayed.

## SeaGridAdapter.vb

Class SeaGridAdapter: 

The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

Public Sub New(ByVal grid As SeaGrid):

Create the SeaGridAdapter, with the grid, and it will allow it to be changed.

Private Sub MyGrid_Changed(ByVal sender As Object, ByVal e As EventArgs):

 MyGrid_Changed causes the grid to be redrawn by raising a changed event.

## Ship.vb

Class Ship: 

A Ship has all the details about itself. For example the shipname,size, number of hits taken and the location. Its able to add tiles,remove, hits taken and if its deployed and destroyed.

Name(): 

The type of ship.

Size(): 

The number of cells that this ship occupies.

Hits():

The number of hits that the ship has taken.

Row():

The row location of the ship.

Column():

The Column location of the ship.

Direction():

The direction of the ship.

AddTile(ByVal tile As Tile):

Add tile adds the ship tile.

Remove():

Remove clears the tile back to a sea tile.

IsDeployed():

 IsDeployed returns if the ships is deployed, if its deplyed it has more than 0 tiles

Deployed(ByVal direction As Direction, ByVal row As Integer, ByVal col As Integer):

Record that the ship is now deployed.

## ShipName.vb

ShipName: The names of all of the ships.

## Tile.vb

Class Tile:

Tile knows its location on the grid, if it is a ship and if it has been shot before.

Public Property Shot():

Has the tile been shot?true if the tile was shot.indicate if the tile has been shot

Row():

The row of the tile in the grid

Column():

The column of the tile in the grid

Ship():

Ship allows for a tile to check if there is ship and add a ship to a tile.

Public Sub New(ByVal row As Integer, ByVal col As Integer, ByVal ship As Ship):

The tile constructor will know where it is on the grid, and is its a ship.

ClearShip():

Clearship will remove the ship from the tile.

View():

View is able to tell the grid what the tile is.

Shoot():

Shoot allows a tile to be shot at, and if the tile has been hit before
it will give an error.

## TileView.vb

TileView: 

The values that are visable for a given tile.

Sea: The viewer can see sea. May be masking a ship if viewed via a sea adapter.

Miss: The viewer knows that site was attacked but nothing was hit.

Ship: The viewer can see a ship at this site.

Hit: The viewer knows that the site was attacked and something was hit.

































































































