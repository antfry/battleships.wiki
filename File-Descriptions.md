Files
------

GameLogic - Main<p>
GameController -  This file is reponsible for controlling the game, managing inputs, and displaying current state.<p>
GameState - This file is used to control the action and view displayed to the user.<p>
GameResources - This file will load the resources of the game such as images, fonts, sound effects. <p>
MenuController - Handles the user interaction within the menu of the game, include settings.<p>
UtilityFunctions - Include number of utility method for drawing and interacting with Mouse<p>
EndingGameController - Responsible for managing the interaction at the end of the game.<p>
HighScoreController - Controls displaying and collection of high score data.<p>
DiscoveryController - Handles inputs during discovery phase of the game.<p>
DeploymentController - Handles the players actions during deployment phase.<p>

-- Model<p>

Title - Title know its location on the grid, if it is a ship and if it has been shot before.<p>
TitleView - Values that are visable for a given title.<p>
ShipName - Display the name of the ships<p>
Ship - Display information about ship, for example size, number of hit taken and loc.<p>
SeaGridAdapter - Allows chance in the sea grid view.<p>
SeaGrid - The SeaGrid is a grid upon which the ships are deploed.<p>
ResultOfAttack - The result of attack<p>
Player - PLayer attributers stored such as _PlayerGrid and can see an _EnemyGrid, it can check if if all ships are deployed.<p>
Direction - The directed the ship can be oriented.<p>
BattleShipsGame - Control big part of the game, it adds two player, and ensures both player ships are deployed before starting.<p>
AttackResult - give the result after a shot has been made.<p>
AIPlayer - is ia type of player, can readomly deploy ships, it also has the functgionailtiy to generate coords.
AIOption  - Different levels of the AI<p>
AIMediumPlayer - AIMediumPlayer is a type of AIPlayer where it will try to destroy ship if it's found.<p>
AIHardPlayer - AIHardPlayer, is another type of AIPlayer, will know direction of ships.<p>

