Binding of Jsaac is a co-op roguelike game. Roguelike is defined as a subgenre of role-playing video game characterized by a dungeon crawl through procedurally generated levels, tile-based graphics, and permanent death of the player character. ([Roguelike wikipedia](https://en.wikipedia.org/wiki/Roguelike)). The players will be able to save and reload all of their data such as gears, dungeon level, and character stats. Binding of Jsaac will use the following technology stack: MongoDB, Express, React, and Node.js.

When the user connects to the website, they are prompted to either log-in or create an account. Once they are authenticated, they can either choose an existing character or make a new character at level 1. Once they have selected a character, they will be prompted to either create a new lobby, join a lobby with a code or join from a previous session. Lobbies are limited to 2 players max. The player can then choose to either start the game solo or wait until the lobby is full, then start the game.

Inside the game, the player and their partner are placed in a room in the first floor of a procedurally generated dungeon. Each dungeon will have an infinite number of floors, with new floors being generated each time a player enters a new level. Each floor has a finite number of rooms, with one of the rooms having the exit to the next floor. The rooms will be connected in a rectangular grid. The rooms may have floor traps and monsters that are spawned when the floor is generated.

Each character starts off with 100 hit points (HP). Once they take more than 100 points of damage, their character dies and they must make a new character. Characters take damage if they get hit by a monster or run into a floor trap. Characters have two types of attacks: melee attacks and ranged projectile attacks. If a character kills a monster, they gain experience points. Once they accumulate enough experience points, they gain a level, which refills their HP, and they gain stat points to allocate to their character. Users can improve their character's max HP, defense, melee attack damage, ranged attack damage, or movement speed.

There is no "winning" the game. As players advance further into the dungeon, monsters progressively get harder. If they leave the game, their progress is saved to their account, and they can rejoin their dungeon at a later time.





