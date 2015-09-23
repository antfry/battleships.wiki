Files
------

GameLogic - Main<b>
GameController -  This file is reponsible for controlling the game, managing inputs, and displaying current state.<b>
GameState - This file is used to control the action and view displayed to the user. <b>
GameResources - This file will load the resources of the game such as images, fonts, sound effects. <b>
MenuController - Handles the user interaction within the menu of the game, include settings<b>
UtilityFunctions - Include number of utility method for drawing and interacting with Mouse<b>
EndingGameController - Responsible for managing the interaction at the end of the game<b>
HighScoreController - Controls displaying and collection of high score data<b>
DiscoveryController - Handles inputs during discovery phase of the game<b>
DeploymentController - Handles the players actions during deployment phase<b>

-- Model<p>

Title - Title know its location on the grid, if it is a ship and if it has been shot before<b>
TitleView - Values that are visable for a given title<b>
ShipName - Display the name of the ships<b>
Ship - Display information about ship, for example size, number of hit taken and loc<b>
SeaGridAdapter - Allows chance in the sea grid view<b>
SeaGrid - The SeaGrid is a grid upon which the ships are deploed<b>
ResultOfAttack - The result of attack<b>
Player - PLayer attributers stored such as _PlayerGrid and can see an _EnemyGrid, it can check if if all ships are deployed<b>
Direction - The directed the ship can be oriented<b>
BattleShipsGame - Control big part of the game, it adds two player, and ensures both player ships are deployed before starting<b>
AttackResult - give the result after a shot has been made<b>
AIPlayer - is ia type of player, can readomly deploy ships, it also has the functgionailtiy to generate coords.
AIOption  - Different levels of the AI<b>
AIMediumPlayer - AIMediumPlayer is a type of AIPlayer where it will try to destroy ship if it's found<b>
AIHardPlayer - AIHardPlayer, is another type of AIPlayer, will know direction of ships<b>

