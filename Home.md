### **Archer Arena** (WIP Name)

1. [Project Overview](#projectoverview)
2. [Wiki Overview](#wikioverview)
3. [Setting up a local environment](#localenvironment)
4. [Testing with Jasmine](#testjasmine)

<a name="projectoverview"></a> 
## Project Overview
Our project is a web-based multiplayer arena game. Our game will allow players to easily drop into a game where they will fighting against multiple players in a FFA-arena style. Additional to a multiplayer (drop-in, drop-out) feature, players will enjoy fun outplay mechanics where abilities and skill will dictate who leads in this game.
***

<a name="wikioverview"></a> 
## Wiki Overview
This wiki is our main documentation that will provide a guide/reference to our code base and project. We will document our design/architecture philosophy within these wikis.

**And as always, everyone working on this project can edit this wiki with their own documentation. This is a collaborative project, and I encourage everyone to add any additional information whenever they can.**
***

<a name="localenvironment"></a> 
## Setting up a local environment
A **local environment** is a setup that will allow you to have a similar workflow to everyone on this project. It will allow you to easily debug the project as you are working on it, as well as being able to collaborate with other (because there won't be any conflicts on dependencies or work flows).

In this section, this wiki will list out some dependencies that will need to be downloaded when setting up a local environment. These are the dependencies that will need to be downloaded to your machine to ensure that everything will run smoothly when developing the project. And depending on which operating system you are running on, be sure to download the corresponding one.

[Git](https://git-scm.com/downloads)

[Node.js](https://nodejs.org/en/download/)

**Git**, of course, is our version control. Git will run through your terminal, and depending on your operating system, this will differ. Unix Terminal, Powershell, Git Bash, and or Command Prompt will all work fine. Type "Git" into your terminal after you have downloaded Git and if you downloaded it correctly, you should see a large list of commands.

**Node.js** is a javascript engine that gives access to NPM (Node package manager) commands. (NPM will be discussed later) We will need this to add/remove node packages to allow everyone to have the same versions of different packages. Node.js also allows us to open local servers for when we need to debug our project when we start implementing multiplayer.

![Example Environment](https://i.imgur.com/kDC2uSa.png)

The picture above is an example environment. You typically want to have access to a terminal while you have your IDE up, this way you can easily gain access to Git and NPM commands. The choice of IDE is entirely up to you, because we will be coding with Javascript, any IDE that you are comfortable with will work.

To debug or test the application itself, you can run the main HTML file on any browser (probably Chrome), however this method will only work before we get multiplayer up. Once we can start implementing multiplayer, we will have to use the node command `node server.js` to run a local muliplayer server. 
***

<a name="testjasmine"></a> 
## Testing with Jasmine
Eventually we will need to test our entire code base, however for now I will leave this section empty until we have a strong design foundation, then we can start implementing a testing framework.
***



