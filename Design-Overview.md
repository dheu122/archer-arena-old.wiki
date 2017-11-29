### Design Overview
***
This page will document design philosophies, decisions, abstracts, and figures that will help everyone understand the design structure that this project will be using.

Below is a figure that displays the overview of how this project should be structured in order to remove any dependencies when working collaboratively.

***
### UML Diagram

![UML Diagram](https://i.imgur.com/iluT1xo.png)

***
### Client-Server Architecture

![Architecture](https://i.imgur.com/ozEYoPw.png)

***
### Design Overview
![Design Overview](https://i.imgur.com/yvhDutC.png)

Starting from top and going downwards, this document will give a summary of each component. Detailed descriptions will be available in other sections soon (TODO: create new wiki documentations for more detailed descriptions)

As seen from the figure above, each main base component is completely independent from one another, these being the **Render, Logic, and Server** components. Going down, we have the **Game** component, which after we have developed the base components we can easily put all components together. After that we will have the UI (user interface) and display everything to the webpage.

***
### Render Component
The **Render** component is a class that contains multiple objects that will allow us to draw sprites/textures/animations onto the screen.

Example Usage:

`var tree = new Renderer.Sprite();`

`var map = new Renderer.Tilemap().generateMap();`

![Render Design](https://i.imgur.com/ZwpUXYd.png)

The above figure shows examples of what objects and parameters/function will be included within the Render Component


***

### Logic Component
The **Logic** component is a class that contains multiple objects and will allow us to incorporate logic into our characters and general game flow. From collision to movement, most of these objects will be embedded within different sprites.

Example Usage:

`this.tree.collider = new Logic.Collider()`

`this.character.move() = new Logic.MoveFunction();`

![Logic Design](https://i.imgur.com/VXybggK.png)

The above figure shows examples of what objects and parameters/function will be included within the Logic Component

***

### Server Component
The **Server** component is a class that contains multiple objects and will allow us to communicate between clients and a server. This component will allow us to implement multiplayer functionalities.

Example Usage:

`if(player.isHit) { this.sendHitCheckRequestToServer(); }`

`if(gotRequestFromClient) { this.checkLogicAndSendResponse(); }`

![Server Design](https://i.imgur.com/3ZbR01k.png)

The above figure shows examples of what objects and parameters/function will be included within the Server Component

***
