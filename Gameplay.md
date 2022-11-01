# Objective
Your objective is to progress the game by solving all the puzzles.

# Game mechanics
|Game mechanic|Explanation|
|---|---|
|first-person|you can look around, walk, jump, sprint and crouch|
|platforms|you can move on |
|NoclipMode||
|area-puzzles structure|each area is made of multiple puzzles|
|savepoints|you restart the puzzle|
|game over|you restart the area|



To complete each puzzle, you have to reach a specific point through completing a platform path.  
In the puzzles there are invisible or intangible elements.  
To solve the puzzles you need to activate the NoclipMode first, and then perform the solution.

### Core mechanic
Switch between RealityMode (default mode) and NoclipMode
||_NoclipMode_|_RealityMode_|
|---|---|---|
|_purpose_|study the level, search for invisible or intangible objects|run across the paths, complete the puzzles|
|_movement_|free movement in x, y, z axis|walk, sprint, crouch and jump|
|_gravity_|no|yes|
|_collisions_|no|yes|
|_duration_|limited|unlimited|
|_visuals_|digital / wireframe|pseudo-realistic|

### Rules
Every area has a savepoint at the beginning.  
Every puzzle has a savepoint at the beginning.  

If you fall down, you respawn at the last puzzle savepoint.  
If you are in NoclipMode and don't return in time to your body, it's game over. You respawn at the beginning of the level.

Between each level there is a narrative section, a short "walking simulator" part which introduces new game mechanics to the player.  
Narrative sections are also relaxing and give to the game a more dynamic rhythm.


The game is minimalistic.
|Rules|
|---|
|All in first-person, no cut-scenes, no forced scripted events. You are always in control of the avatar.|
|No map or minimap|
|No experience points or collectibles|


### Winning conditions
|Action|Result|What happens?|
|---|---|---|
|reach the goal|puzzle resolved|you can go to the next puzzle|

### Losing conditions
|Action|Result|What happens?|
|---|---|---|
|fall down|respawn|restart the puzzle|
|don't return to your body in time|game over|restart the entire area|


# Challenge
|Challenge|Examples|
|---|---|
|memory|memorize a long path to reach the goal|

# Structure
### General structure
`noclip`  
└─`Areas`  
│    └─`Puzzles`   
│  
└─`Interludes`  
│  
└─`...`  
│  
└─`Ending`  

### In-depth structure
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
