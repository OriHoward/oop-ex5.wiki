`GameHandler` manages the game. It decorates the client module that communicates with the server.

How we used it:

1) Fetch the information of the chosen level from the server.
2) Parse the Pokémon.
    1) Send a request to the server to get the json that represents the Pokémon and assign each Pokémon to the
       corresponding edge.
    2) Calculate the estimated location of the Pokémon on the edge (ratio).
3) Create the amount of agents participating in the current level and assign near Pokémons with the highest values.

The `GameUI` class is responsible for drawing and scaling the objects.

1) Find the minimum and maximum game proportions of the graph nodes.
2) Using the game proportions, each object is scaled and then displayed on the screen.