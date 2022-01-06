While the game is running:

Fetch information about the agents and Pokémons. The algorithm finds the optimal Pokémon for each agent with respect to
the speed and the amount of load on that agent. We only assign Pokémons that are not already being chased by other
agents.

In each iteration of the game loop:

If an agent has a task, the time to complete it is calculated and added to a queue. This is calculated according to the
speed and the time it will take the agent to complete the task, with respect to the current game time. The render queue
is used to call the `move` method in the server at the right time.

**Note: The time is a countdown clock of the current game level duration.**

For example: If the current time is T1, and it takes 2 seconds for the agent to pass the current edge, then the next
render time will be T1-2.

When the agent reaches the last edge in the current path, 2 timestamps are inserted to the render queue. The first is
the timestamp to catch Pokémon and the second is the time it will take to reach the destination node. The calculation of
the render time for the Pokémon catch is with respect to the ratio of the Pokémon on the edge.
