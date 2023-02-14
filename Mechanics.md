# Game mechanics
|Game mechanic|Explanation|
|---|---|
|first-person|you can look around, run, walk and jump|
|area-puzzles structure|each area is made of multiple puzzles|
|reality paths|you can see them and move on them|
|invisible paths|you cannot see them but you can move on them|
|intangible paths|you can see them but you cannot move on them|
|goal|to complete each puzzle, you have to reach a specific point by completing a platform path|
|NoclipMode|to reach the goal, you need to use the NoclipMode to see invisible and intangible paths and objects inside the puzzle|
|savepoints|there is a savepoint in each puzzle|
|respawn|when you fall you restart the puzzle from the last savepoint|
|game over|if you are in NoclipMode and don't return in time to your body, you restart the entire area (from the savepoint of the first puzzle)|

 ‎
## Core mechanic
The thing that makes **NOCLIP** unique is the switch between RealityMode (default mode) and NoclipMode.

||_RealityMode_|_NoclipMode_|
|---|---|---|
|_purpose_|run across the paths, complete the puzzles|study the level, search for invisible or intangible objects|
|_what you see_|normal objects, intangible objects|normal objects, invisible objects, intangible objects, error objects|
|_movement_|walk, sprint, crouch and jump|free movement in x, y, z axis|
|_gravity_|yes|no|
|_collisions_|yes|no|
|_duration_|limited|unlimited|
|_visuals_|pseudo-realistic|digital / oniric / wireframe|

‎‎‎‎‎‎ ‎
## Winning conditions
|Action|Result|What happens?|
|---|---|---|
|reach the goal|puzzle resolved|you can go to the next puzzle|

 ‎
## Losing conditions
|Action|What happens?|
|---|---|
|fall down|respawn: restart the puzzle|
|don't complete the puzzle in time|respawn: restart the puzzle|

 ‎
# Rules
||
|---|
|You can reach the goal only in RealityMode|
|You can activate the NoclipMode only in a limited area around the checkpoint|
|You cannot save the game when you want. The game saves only at savepoints|