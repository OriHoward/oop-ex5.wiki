In this assignment we were asked to create a Pokémon game. The game is displayed on a directed graph and has 16 levels ( 0-15).
Each level has a different number of agents and Pokémons.

The Algorithms We Used:

Dijkstra

Each Pokémon has:

value - the value of the Pokémon
type - the type of the Pokémon indicates the direction of the edge the Pokemon is 'sitting' on
position - the position of the Pokémon on the graph

Each agent has:

id - the id of the agent
value - the score of the agent (increases when the agent catches a Pokémon)
src - the source of the agent 
dest - the destination of the agent. If the next destination has not been assigned, it will be -1 speed - the speed of the agent
position - represents the current position of the agent

The Main Objectives of the Game:

The goal is to navigate the agents in the directed graph in the fastest way to catch as many Pokémons as they can.