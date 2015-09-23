Files
------

<b>Root</b>


GameLogic - Main<br/>
GameController -  This file is reponsible for controlling the game, managing inputs, and displaying current state<br/>
GameState - This file is used to control the action and view displayed to the user.<br/>
GameResources - This file will load the resources of the game such as images, fonts, sound effects.<br/>
MenuController - Handles the user interaction within the menu of the game, include settings<br/>
UtilityFunctions - Include number of utility method for drawing and interacting with Mouse<br/>
EndingGameController - Responsible for managing the interaction at the end of the game<br/>
HighScoreController - Controls displaying and collection of high score data<br/>
DiscoveryController - Handles inputs during discovery phase of the game<br/>
DeploymentController - Handles the players actions during deployment phase<br/>

<b>-- Model --</b>

Title - Title know its location on the grid, if it is a ship and if it has been shot before<br/>
TitleView - Values that are visable for a given title<br/>
ShipName - Display the name of the ships<br/>
Ship - Display information about ship, for example size, number of hit taken and loc<br/>
SeaGridAdapter - Allows chance in the sea grid view<br/>
SeaGrid - The SeaGrid is a grid upon which the ships are deploed<br/>
ResultOfAttack - The result of attack<br/>
Player - PLayer attributers stored such as _PlayerGrid and can see an _EnemyGrid, it can check if if all ships are deployed<br/>
Direction - The directed the ship can be oriented<br/>
BattleShipsGame - Control big part of the game, it adds two player, and ensures both player ships are deployed before starting<br/>
AttackResult - give the result after a shot has been made<br/>
AIPlayer - is ia type of player, can readomly deploy ships, it also has the functgionailtiy to generate coords.
AIOption  - Different levels of the AI<br/>
AIMediumPlayer - AIMediumPlayer is a type of AIPlayer where it will try to destroy ship if it's found<br/>
AIHardPlayer - AIHardPlayer, is another type of AIPlayer, will know direction of ships<br/>

