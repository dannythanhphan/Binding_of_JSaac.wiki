# MVP List
## Users
* Users may sign in to retrieve their saved progress.
* Users can select a character to play as.
* When the user leaves the game, their progress is automatically saved to the dungeon.

## Multiplayer Lobbies
* Users have the option to create a lobby or join a lobby with a string key.
* Users can join a lobby from a previous session.
* Users can either start the game solo or with another player.

## Dungeons
* ### Floors
  * Upon entering a level, a layout of rooms will be randomly generated.
* ### Rooms
  * Each room may have floor traps (pits and spikes)
  * Each room may have monsters that spawn when the floor is generated.
  * One room on the floor will have an exit icon to go onto the next level.
  
* ### Monsters
  * The monsters' stats will be based on the floor level.
  * The basic monster will run towards the nearest player at all times.
  * Stationary monsters shoot out projectiles at a set interval.

## Characters
* Characters can move around the screen inside a room.
* Characters can do a melee attack and a ranged attack.
* Each character has certain stats:
  * Max HP
  * Current HP
  * Defense points
  * Melee attack damage
  * Melee attack speed
  * Ranged attack damage
  * Ranged attack speed
  * Movement speed
* Each character will have stats that can be improved upon leveling up.
* Characters die if their current HP is <= 0. In the lobby. users cannot choose to play as a character that is dead.

