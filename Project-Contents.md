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
#### AIMediumPlayer.vb
#### AIMediumPlayer.vb
#### AIMediumPlayer.vb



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