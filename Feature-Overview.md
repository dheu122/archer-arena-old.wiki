This page will document the features that will be implemented into the game and possibly in the future. 

## General

The game is a 2D web based drop in drop out multiplayer arena. This drop in drop out type of multiplayer allows players to freely join and leave an ongoing game. Players move and shoot a projectile at each other and each successful hit kills a player and grants points. Rooms can support up to 8, 16, 32, 64, or more players. This will be dependent on game balance and if the server can handle a certain amount of players.

### Attack System

Players can aim with mouse movement and shoot with Left Mouse Button. Players can only shoot a projectile once. These projectiles accelerate, eventually dropping, and have a maximum range. They can run to their shot to refill and shoot again. However other players can take other players' dropped arrows. Players die immediately from one shot.

### Movement System

Players move using WASD. Movement involves regular movement, sprinting, and dodging. This is limited by a stamina system. Regular movement does not consume any system, sprinting drains stamina, and dodging consumes a large chunk of stamina. Stamina slowly recharges over time. Players can sprint with Shift and dodge with Ctrl.

### Point System

The point system involves a bounty system. One kill is equal to one point. The player with the most points will have a bounty. If another player kills the top player, they steal all of their points. The player who reaches the score limit or has the most points when the timer runs out wins. This score limit and time limit can be modified.

### Level System

The arena levels will be large randomized themed rooms. Character sprites will also vary based on each arena theme. These arenas will have various gameplay modifiers such as obstacles, powerups, movement (teleporters), etc. The camera will mainly be focused on the player but can be unlocked freely. *Will most likely not be in final version for CSCI 150

### UI System

Players will first be presented with a login screen before they join where they can enter their name and join a room. Once ingame, the main UI will be a scoreboard and kill feed at certain corners of the screen. Once the player dies, there will be a death screen where the player can spectate the game, join another game, or leave back to login screen.

![Ingame UI Mockup](https://imgur.com/a/ZnikQ)