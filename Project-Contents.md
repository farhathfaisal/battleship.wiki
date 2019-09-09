# How much existing documentation is available
It has 26 files in total

# Source Files
Located in the ./src folder

### DeploymentController.vb
Responsible for the players actions during the deployment phase.

### DiscoveryController.vb
Responsible for the battle phase

### EndingGameController.vb
Responsible for managing the interactions at the end of the game.

### GameController.vb
Responsible for controlling the game, managing user input, and displaying the current state of the game.

### GameLogic.vb
Responsible for the main game logic.

### GameResources.vb
Responsible for defining the resources used.

### GameState.vb
Responsible for representing the current state of the game. This is used to control the actions and view displayed to the player.

### HighScoreController.vb
Controls displaying and collecting high score data.

### MenuController.vb
The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu, and the settings menu.

### UtilityFunctions.vb
This includes a number of utility methods for drawing and interacting with the mouse.

### Model folder
Stores the models
#### AIHardPlayer.vb
AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

#### AIMediumPlayer.vb
The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship

#### AIOption.vb
The different AI levels.

#### AIPlayer.vb
The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

#### AttackResult.vb
AttackResult gives the result after a shot has been made.

#### BattleShipsGame.vb
The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players  are destroyed.

#### Direction.vb
The direction the ship can be oriented.

#### IsSeaGrid.vb
The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

#### Player.vb
Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

#### ResultOfAttack.vb
The result of an attack.

#### SeaGrid.vb
The SeaGrid is the grid upon which the ships are deployed.

#### SeaGridAdapter.vb
The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

#### Ship.vb
A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

#### ShipName.vb
The names of all of the ships in the game

#### Tile.vb
Tile knows its location on the grid, if it is a ship and if it has been shot before

#### TileView.vb
The values that are visable for a given tile.

# Resources
Located in the ./resources folder

### Animations folder
Stores the animation definitions

### Bundles folder
Stores the bundles for the resources

### Fonts folder
Stores the fonts used by the game

### Images folder
Stores the images used by the game

### Panels folder
Stores definitions for the panels used in the game

### Sounds folder
Stores the sounds used in the game