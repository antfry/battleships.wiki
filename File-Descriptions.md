Files
------

1. GameLogic - Main
1. GameController -  This file is reponsible for controlling the game, managing inputs, and displaying current state.
1. GameState - This file is used to control the action and view displayed to the user.
1. GameResources - This file will load the resources of the game such as images, fonts, sound effects.
1. MenuController - Handles the user interaction within the menu of the game, include settings.
1. UtilityFunctions - Include number of utility method for drawing and interacting with Mouse
1. EndingGameController - Responsible for managing the interaction at the end of the game.
1. HighScoreController - Controls displaying and collection of high score data.
1. DiscoveryController - Handles inputs during discovery phase of the game.
1. DeploymentController - Handles the players actions during deployment phase.

-- Model

Title - Title know its location on the grid, if it is a ship and if it has been shot before.
TitleView - Values that are visable for a given title.
ShipName - Display the name of the ships
Ship - Display information about ship, for example size, number of hit taken and loc.
SeaGridAdapter - Allows chance in the sea grid view.
SeaGrid - The SeaGrid is a grid upon which the ships are deploed.
ResultOfAttack - The result of attack
Player - PLayer attributers stored such as _PlayerGrid and can see an _EnemyGrid, it can check if if all ships are deployed.
Direction - The directed the ship can be oriented.
BattleShipsGame - Control big part of the game, it adds two player, and ensures both player ships are deployed before starting.
AttackResult - give the result after a shot has been made.
AIPlayer - is ia type of player, can readomly deploy ships, it also has the functgionailtiy to generate coords.
AIOption  - Different levels of the AI
AIMediumPlayer - AIMediumPlayer is a type of AIPlayer where it will try to destroy ship if it's found.
AIHardPlayer - AIHardPlayer, is another type of AIPlayer, will know direction of ships.

