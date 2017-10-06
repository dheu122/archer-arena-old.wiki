## 1. Introduction

This document will give a fully detailed description of every aspect to Archer Arena, from detailed design models to basic purpose of our project. This document should give specific insight to various components of our application, and will allow us to understand what our focus is for this project.

### 1.1 Purpose

The purpose of this document is to give a central understanding of our project to every team member and allow for them to understand design and implementation of our project. This document will contain definitions that will be used throughout the project and document, will contain design philosophies as to why we are designing our project a certain way, and will contain instructions on how to implement a certain feature.

### 1.2 Scope

Archer Arena is a web-based multiplayer game, where player will be able to freely drop-in and drop-out of a game. Players will log in with a nickname, create or join (depending on room availability) a room, and be able to play the game right away. 

Gameplay will consist of moving around, dodging arrows, and shooting arrows across a large tiled map. Players will try to kill other players to gain score, the higher the score, the more that player is worth for other players. Dying will reset your score and you will be able to quickly respawn into the game, and be able to continue. Scores will be seen through a leaderboard interface, as well as player arrows and stamina.

Our game server will be hosted on a Heroku (?) server and players will be able to connect to that server using our domain. Because of this users will need to have an internet connection, and use a web-browser to connect to our game. Players will then be partitioned into random separate rooms where they will play against random players.

In summary, the scope of our project is rather limited in multiplayer, however the mechanics should be the key focus. Multiplayer features are limited, as we are not allowing players to create private rooms, join a room from a list, play with friends, etc. However player mechanics should consist of keyboard control, mouse controls, and perfect timing of the player to execute dodges, arrow shots, and the massive bounty they will have if they are in the lead on the leaderboard.

### 1.3 Definitions
This section will list some important terminologies that should help anyone understand what means what in certain contexts.

|   Term  | Definition                                                                                                                                                      |
|:---------:|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|   Client  | The "local user", a web-browser that connects to our server, the actual user that is playing & connecting to our game.                                                                                                                                                      |
|   Server  | An abstraction that CLIENTS connect to, hosts our game where players can connect to. The "remote user", a website's backend, the actual game the players will join to.                                                                                                       |
| Websocket | A protocol that allows for real-time communication between a client and server. (i.e Bob and Sam are separate clients, when Bob sends a message, it goes to the server then directly to Sam  and Sam gets that message in real-time without needing to  refresh his browser) |
|    Node   | Reference to the Javascript engine, Node.js, that allows us to create a server. Allows for node and NPM commands.                                                                                                                                                            |
|    NPM    | NPM is the Node Package Manager that allows us to have a  uniform way to get all the same dependencies. NPM contains many commands (i.e. npm install, npm init)                                                                                                              |
|   Event   | An event is something that the web-browser is watching for  (i.e.mouse clicks, button presses)                                                                                                                                                                               |


***

## 2. Game Description

This section will give a general description of the gameplay loop, UI flow, and features of our game. This section will be similar to section 1.2, however will be much more detailed and in later sections will specify implementation ideas.

### 2.1 Gameplay Loop

A gameplay loop is the continuous set of rules and actions a player will engage with. Gameplay loops can be seen in video games, however, take Monopoly for an example. When we view the overall gameplay of Monopoly, we can see that a bunch of small rules and actions make up the entirety of the game. However when we dissect the gameplay loop, we can see the rules and actions are extremely basic. The main action that the player can take is rolling a dice, and the rules will dictate what that dice will do. We can look at video games in the same way, take a FPS such as Call of Duty. The player has a few actions (i.e. running, shooting, crouching), and depending on what the user does the rules will dictate what happens to the player (i.e. The player shoots, the rules will dictate what the player can shoot. An enemy? An ally? The floor?).

This section will describe our gameplay loop divided into two sections, 2.1.1 The Actions, 2.1.2 The Rules. From these two sub-sections it should give a clear description as how our player will be playing our game, and what actions will be available and what results will come from those actions depending on our rules.

2.1.1 The Actions

W.I.P.


2.1.2 The Rules

W.I.P.