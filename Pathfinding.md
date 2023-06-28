# Pathfinding

This page aims at describing in more details the pathfinding works in Botcraft: how it works and what are its limitations.

TL;DR: A* on a block-based grid

![pathfinding illustration gif](https://raw.githubusercontent.com/adepierre/Botcraft/master/Visuals/pathfinding_climb.gif)

## Code

All pathfinding related code is in [Pathfinding Task file](https://github.com/adepierre/Botcraft/blob/master/botcraft/include/botcraft/AI/Tasks/PathfindingTask.hpp). The action has the following signature:
```cpp
Status GoTo(BehaviourClient& client,
    const Position& goal,
    const int dist_tolerance = 0,
    const int min_end_dist = 0,
    const float speed = 4.317f,
    const bool allow_jump = true);
```
- goal is the destination block. If the pathfinding succeeds, the bot will be at the center of the block on X and Z axes (i.e. at [goal.x + 0.5, goal.y, goal.z + 0.5]). Note that as these are block coordinates, you need to add 1 to a floor block Y value to have the bot standing on top of this block. For example, if the "look at" value on a floor block shows 42,68,42 and you want the bot to stand on it, you need to give it a goal of [42,69,42]. Final bot position after pathfinding will be [42.5,69,42.5].
- dist_tolerance is an integer indicating how strict you are on the end position regarding the goal (in blocks). For example if you give a goal of [42,69,42] and the bot ends up at [42.5,69,43.5] because of an obstacle preventing to go at goal, the function will return success only if dist_tolerance is >=1 and failure otherwise.
- min_end_dist is an integer used to add a constraint on the minimal distance between the goal and the bot final position. For example, if you want to place a block, you can give the block location as goal and set min_end_dist to 1 to make sure the bot will not be "inside" where it should put the block, interfering with the placement. It should always be <= to dist_tolerance.
- speed is a float value indicating the walking speed of the bot. It also changes how fast the bot can climb/go down inside climbable blocks (vertical speed is speed/2). 4.317 is the default vanilla walking speed, but there is technically nothing preventing to use higher values to go faster. Be careful though as if you use too high values you could 1) mess up with the bot movement/physics calculations and 2) make the server thinks you are teleporting and cancelling your move. In both cases, you might end up not moving at all.
- allow_jump is a parameter you can disable if you don't want the bot to be able to jump over 1-wide gaps. In this case, the bot will always move from one block to one of its direct neighbours on X/Z plane. Note that it doesn't disable the ability to jump to move from one block to one that is next to it but 1 block higher (example from [42,68,42] to [43,68,42]). Disabling 1-wide gap jumps will speed up the search and save compute power in case you have prior knowledge than the floor is unlikely to contain such situations (like on the nether roof or in the end for example).

## Algorithm

Pathfinding works using a good old 1968 [A* algorithm](https://en.wikipedia.org/wiki/A*_search_algorithm). To determine what are the "adjacent nodes" from the current position, the bot will query the world in four directions (North, South, East and West) as well as top and bottom to get a representation of the surroundings in the given direction. Using this representation, it will then check if any of them allow the bot to pass and go to a neighbour block. If so, the new position is added to the list of potential nodes to explore and so on. If at any time either the goal is reached or the search budget is exceeded, a path is constructed from the starting point to the goal using the built adjacency graph.

[WIP]