
**DeploymentController:** The DeploymentController controls the players actions during the deployment phase.

**DiscoveryController:** The battle phase is handled by the DiscoveryController.

**EndingGameController:** This includes a number of utility methods for drawing and interacting with the Mouse.

**GameController:** The GameController is responsible for controlling the game, managing user input, and displaying the current state of the game.

**GameLogic:** Opens a new Graphics Window, Load Resources, Game Loop, Free Resources and Close Audio, to end the program.

**GameResources:** Gets Font, Image, sound, the music, The Resources Class.

**GameState:** The GameStates represent the state of the Battleships game play. This is used to control the actions and view displayed to the player.

**HighScoreController:** Controls displaying and collecting high score data.

**MenuController:** The menu controller handles the drawing and user interactions from the menus in the game. These include the main menu, game menu and the settings menu.

**UtilityFunctions:** This includes a number of utility methods for drawing and interacting with the Mouse.


## **In Model folder**

**AIHardPlayer:** AIHardPlayer is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. Ship still not destroyed, then the AI knows it has hit multiple ships. Then will try to destoy all around tiles that have been hit.

**AIMediumPlayer:** The AIMediumPlayer is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

**AIOption:** The different AI levels.

**AIPlayer:** The AIPlayer is a type of player. It can readomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles

**AttackResult:** AttackResult gives the result after a shot has been made.

**BattleShipsGame:** The BattleShipsGame controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players  are destroyed.

**Direction:** The direction the ship can be oriented.

**ISeaGrid:** The ISeaGrid defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

**Player:** Player has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are detroyed. A Player can also attach.

**ResultOfAttack:** The result of an attack.

**SeaGrid:** The SeaGrid is the grid upon which the ships are deployed.

**SeaGridAdapter:** The SeaGridAdapter allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

**Ship:** A Ship has all the details about itself. For example the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

**ShipName:** The names of all of the ships in the game.

**Tile:** Tile knows its location on the grid, if it is a ship and if it has been shot before

**TileView:** The values that are visable for a given tile.

