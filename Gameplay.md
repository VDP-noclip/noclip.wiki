# Game mechanics
> Core gameplay description.

||_NoclipMode_|_RealityMode_|
|---|---|---|
|_purpose_|study the level, search for invisible or fake objects|run across the path, reach the goal|
|_movement_|free movement in x, y, z axis|walk, sprint, crouch and jump|
|_gravity_|no|yes|
|_collisions_|no|yes|
|_duration_|limited|unlimited|
|_visuals_|digital / wireframe|pseudo-realistic|

# Interfaces
> Wireframes and interface function description.

# Rules
> With a prototype, rules become easier to describe.

# Winning conditions
|Action|Result|What happens?|
|---|---|---|
|reach the goal|puzzle resolved|you can go to the next puzzle|

In order to complete each puzzle, the player has to reach a specific point.

# Losing conditions
|Action|Result|What happens?|
|---|---|---|
|fall down|respawn|restart the puzzle|
|don't return to your body in time|game over|restart the entire area|


# Challenge

# Structure

`noclip`  
└─`Areas`  
│    └─`Puzzles`   
│  
└─`Interludes`  
│  
└─`Ending`  
│  
└─`Credits`

The game is made of _n_ areas.  
Every area is made of puzzles.  
Every area has a savepoint at the beginning.  
Every puzzle has a savepoint at the beginning.  

If you fall down, you respawn at the last puzzle savepoint.  
If you are in NoclipMode and don't return in time to your body, it's game over. You respawn at the beginning of the level.


Between each level there is a narrative section, a short "walking simulator" part which introduces new game mechanics to the player.  
Narrative sections are also relaxing and give to the game a more dynamic rhythm.


# Levels and puzzles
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
