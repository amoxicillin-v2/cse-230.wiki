Welcome to the cse-230 wiki!



a maze game. 

The game will allow the user to walk through the maze (the user can only see part of the map while walking) to defeat monsters, avoid traps, find treasure and finally reach the target in the maze.


## Architecture

![](https://raw.githubusercontent.com/amoxicillin-v2/cse-230/dev-yiz/doc/SimpleMaze.drawio.svg)

Our project will have about 8 key components: Menu, GameLevel, LevelGen, Character, iBlock, Config, Input and Printer.

Menu is the component which will allow the users to begin the game.

GameLevel component will allow the users to select the level of the game (for example, easy, medium or hard)

LevelGen component should generate a random maze according to the game level selected by users.

Character component represents the game character controlled by the users, it will have health, position and fov these kind of information, and it can move

iBlock components are the blocks in the maze, some of them may be empty, some of them may have monster within, and there will always be one goal block in the maze, once the users reach it, they win.

Config component will try to read the whole structure of the maze from a file.

Input component is responsible for reading the users' input and passing information to other components.

Printer component will try to print necessary information to the users, such as the state of the game character, the visible maze map.

## Challenges

Currently we have three main challenges in our project.

First, how should we implement the Config component so that it can load a maze from a file? We plan to use Json structure to solve it, and we are still searching for a proper library of Haskell.

Second, what kind of information should we print so that the users could have a great game experience? After discussion, we plan to only print 3x3 blocks, which centered at the game character's location, so that the users won't get a full map of the maze, just like a real maze, you can only see the blocks around you.

The last challenge is how to implement the LevelGen component, it is not easy to randomly generate a valid maze, if you just randomly set the walls and blocks, the users may get an invalid maze which they can never find a way to the goal. For this challenge we are still trying to find a proper solution.

# Appendix


menu:

1) 1
2) 2


select level>  2





gamelevel:


|   HP:    FOV:  1      |

U _ ? ? ? ? ?
_ _  ? ? ? ? ?
? ?  ? ? ? ? ?
? ?  ? ? ? ? ?
? ?  ? ? ? ? O

w/s/a/d> s

challenges:
1. 怎么load配置
2. 地图怎么print


砍掉的：
Logger
LevelGen

