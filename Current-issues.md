### Files with commented out code
- DeploymentController.vb [DrawDeployment()]
- GameController.vb [StartGame(), EndGame()]
- GameResources.vb [ShowMessage()]
- MenuController.vb [DrawMainMenu(), DrawGameMenu(), DrawSettings(), DrawButtons()]
- UtilityFunctions.vb [DrawCustomField()]

### Noted issues during testing
- On the planning screen you are given the option to place your fleet on the grid, however, the ships are not placed on the grid you click on. Instead they are placed two grid units down.
- Also on the planning screen, the up arrow to change ship orientation to vertical is no longer accessible when you click on the right arrow to place ships horizontally.