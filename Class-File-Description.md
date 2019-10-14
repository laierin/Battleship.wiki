1. **DeploymentController**: This file used to handle deployment input and draw deployment which can get ship then mouse click.

2. **DiscoveryController**: this file used to handle discovery input.

3. **EndingGameController**: Is for managing the interactions at the end of a game.

4. **GameController**: Is for controlling the game, managing user input, and displaying the current state of the game.

5. **GameLogic**: Main of the program.

6. **GameResources**: Is to load and show the font, images, sounds, and music.

7. **GameState**: Control the actions and views displayed to the player.

8. **HighScoreController**: Controls displaying and collecting high score data.

9. **MenuController**: Handle the main menu input.

10. **UtilityFunctions**: this file used to draw the field, background, and animation.

11. **AIHardPlayer**: Is a type of player. This AI will know directions of ships when it has found 2 ship tiles and will try to destroy that ship.

12. **AIMediumPlayer**: Is a type of AIPlayer where it will try and destroy a ship if it has found a ship.

13. **AIOption**: The different AI levels.

14. **AIPlayer**: Is a type of player. It can randomly deploy ships, it also has the functionality to generate coordinates and shoot at tiles.

15. **AttackResult**: Gives the result after a shot has been made.

16. **BattleShipsGame**: It controls a big part of the game. It will add the two players to the game and make sure that both player's ships are all deployed before starting the game.

17. **Direction**: The ship can be oriented.

18. **ISeaGrid**: It defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.

19. **Player**: Has its own _PlayerGrid, and can see an _EnemyGrid, it can also check if all ships are deployed and if all ships are destroyed. A Player can also attach.

20. **ResultOfAttack**: The result of an attack.

21. **SeaGrid**: The SeaGrid is the grid upon which the ships are deployed.

22. **SeaGridAdapter**: Allows for the change in a sea grid view. Whenever a ship is presented it changes the view into a sea tile instead of a ship tile.

23. **Ship**: All the details about the ship. Example, the shipname, size, number of hits taken and the location. Its able to add tiles, remove, hits taken and if its deployed and destroyed.

24. **ShipName**: The names of all of the ships in the game.

25. **Tile**: knows its location on the grid, if it is a ship and if it has been shot before.

26. **TileView**: The values that are visible for a given tile.
