# Objective
Your objective is to progress the game by solving all the puzzles.

# Game mechanics
|Game mechanic|Explanation|
|---|---|
|first-person|you can look around, walk, jump, sprint and crouch|
|area-puzzles structure|each area is made of multiple puzzles|
|reality paths|you can see them and move on them|
|invisible paths|you cannot see them but you can move on them|
|intangible paths|you can see them but you cannot move on them|
|goal|to complete each puzzle, you have to reach a specific point by completing a platform path|
|NoclipMode|to reach the goal, you need to use the NoclipMode to see invisible and intangible paths and objects inside the puzzle|
|savepoints|there is a savepoint in each puzzle|
|respawn|when you fall you restart the puzzle from the last savepoint|
|game over|if you are in NoclipMode and don't return in time to your body, you restart the entire area (from the savepoint of the first puzzle)|

## Core mechanic
The thing that makes **NOCLIP** unique is the switch between RealityMode (default mode) and NoclipMode.

||_RealityMode_|_NoclipMode_|
|---|---|---|
|_purpose_|run across the paths, complete the puzzles|study the level, search for invisible or intangible objects|
|what you see|normal objects, intangible objects|normal objects, invisible objects, intangible objects, error objects|
|_movement_|walk, sprint, crouch and jump|free movement in x, y, z axis|
|_gravity_|yes|no|
|_collisions_|yes|no|
|_duration_|unlimited|limited|
|_visuals_|pseudo-realistic|digital / wireframe|

## Objects
||normal objects|invisible objects|intangible objects|error objects|
|---|---|---|---|---|
|_visibility_|yes|no|yes|no|
|_tangibility_|yes|yes|no|no|
|_purpose_|give you a safe place to stay and move|platforming without seeing where you step on|hide passages or trap you|increase difficulty in NoclipMode|
|_example_|a normal floor|an invisible platform|a trap on the floor in which you fall into|a big mesh that obscures your visual|


In the puzzles there are invisible or intangible elements.  
To solve the puzzles you need to activate the NoclipMode first, and then perform the solution.

## Winning conditions
|Action|Result|What happens?|
|---|---|---|
|reach the goal|puzzle resolved|you can go to the next puzzle|

## Losing conditions
|Action|Result|What happens?|
|---|---|---|
|fall down|respawn|restart the puzzle|
|don't return to your body in time|game over|restart the entire area|

# Approach
The game is minimalistic.

||
|---|
|All in first-person, no cut-scenes, no forced scripted events. You are always in control of the avatar.|
|No verbous tutorials|
|No maps or minimaps|
|No experience points or collectibles|
|No enemies|
|No time limits to the completion of puzzles in RealityMode|
||

# Challenge
|Challenge|Examples|
|---|---|
|memory|memorize a long path to reach the goal|

# Interludes
Between each level there is a narrative section, a short "walking simulator" part which introduces new game mechanics to the player.  
Narrative sections are also relaxing and give to the game a more dynamic rhythm.

# Structure
## General structure
`noclip`  
└─`Areas`  
│    └─`Puzzles`   
│  
└─`Interludes`  
│  
└─`...`  
│  
└─`Ending`  

## In-depth structure
|Area_1|what happens|
|---|---|
|Puzzle_1_01||
|Puzzle_1_02||
|Puzzle_1_03||
|Puzzle_1_04||
|Puzzle_1_05||
|Puzzle_1_06||

|Interlude_1|what happens|
|---|---|

|Area_2|what happens|
|---|---|
|Puzzle_2_01||
|Puzzle_2_02||
|Puzzle_2_03||
|Puzzle_2_04||
|Puzzle_2_05||
|Puzzle_2_06||

|Interlude_2|what happens|
|---|---|

# Editor

# Interfaces
> Wireframes and interface function description.
