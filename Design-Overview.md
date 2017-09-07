### Design Overview
This page will document design philosophies, decisions, abstracts, and figures that will help everyone understand the design structure that this project will be using.

Below is a figure that displays the overview of how this project should be structured in order to remove any dependencies when working collaboratively.

![Design Overview](https://i.imgur.com/yvhDutC.png)

Starting from top and going downwards, this document will give a summary of each component. Detailed descriptions will be available in other sections soon (TODO: create new wiki documentations for more detailed descriptions)

As seen from the figure above, each main base component is completely independent from one another, these being the **Render, Logic, and Server** components. Going down, we have the **Game** component, which after we have developed the base components we can easily put all components together. After that we will have the UI (user interface) and display everything to the webpage.
