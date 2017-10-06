### **Archer Arena** (WIP Name)

1. [Project Overview](#projectoverview)
2. [Wiki Overview](#wikioverview)
3. [Setting up a local environment](#localenvironment)
4. [Opening a local server using Node](#testnode)
5. [Testing with Jasmine](#testjasmine)
6. [Learning Resources](#learningresources)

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

<a name="testnode"></a> 
## Opening a local server using Node
To test multiplayer on our web-browser, opening the index.html file will no longer work as that does not connect to you a server, but only allows for offline debugging. To do this we need to open a local server that the localhost (your computer) can only connect to do. Follow the steps below to open a server.

1. Install Node.js
2. Go to your terminal/git bash/powershell
3. type in "cd archer-arena" (without parenthesis)
4. type in "npm install"
5. Wait for installation
6. Once installation is done, type "node src/server/server.js"
7. If it works you should see a "running server on port 4200" on your terminal
8. Open up web browser and type "localhost:4200"
9. The game should be running and on your server (the terminal) you will see logs.
10. To close the server you can press CTRL+C or just close your terminal
11. You can run the game on multiple web browsers to test the multiplayer
***

<a name="testjasmine"></a> 
## Testing with Jasmine
Eventually we will need to test our entire code base, however for now I will leave this section empty until we have a strong design foundation, then we can start implementing a testing framework.
***

<a name="learningresources"></a>
## Learning Resources
Here are some Videos and Books that is recommended to look through to get a basic understanding of Javascript, HTML5 Canvas, and Server Architecture

* [Official HTML5 Canvas API Documentation](https://developer.mozilla.org/en-US/docs/Web/API/Canvas_API) - Reference to the API where they have examples you can learn from.

* [Eloquent Javascript](http://eloquentjavascript.net/) - A **great** reading about general Javascript. 100% recommended to read through this even after this semester is over if you are interested in Javascript.

* [Derek Banas's Javascript Tutorial](https://www.youtube.com/watch?v=fju9ii8YsGs) - An hour long video tutorial that teaches pretty much everything you need to know about Javascript. Would recommend you code along if you are going to watch this video as he goes through concepts pretty quick!

* [Javascript User Input Tutorial](https://www.youtube.com/watch?v=e57ReoUn6kM) - A great video that teaches event listeners with Javascript that are useful when needing to see what a user has pressed or clicked.

* [Chris Courses Canvas Playlist](https://www.youtube.com/watch?v=EO6OkltgudE&list=PLpPnRKq7eNW3We9VdCfx9fprhqXHwTPXL) - A six video series where he teaches how to draw on a canvas using the HTML5 Canvas API. These videos are very helpful to learning how to render sprites on a screen, animate, and has a collision detection section.

* [Node.js Introduction Video Tutorial](https://www.youtube.com/watch?v=pU9Q6oiQNd0) - A great video that introduces Node.js to absolute beginners. Goes over basic modules, NPM, and web servers.

* [Agar.io Client-Server Architecture](https://github.com/huytd/agar.io-clone/wiki/Game-Architecture) - A great reading about server-client architecture that will be used in our own project. Gives insight as to how a client communicates to a server.

* [Jared's Great Find that is way better than anything David ever found](http://codeincomplete.com/posts/javascript-game-foundations-sound/) - This is the guidebook to how to build a Javascript game. It covers all the basics.

Add some resources that you've found here that you think may be a help to us!

***