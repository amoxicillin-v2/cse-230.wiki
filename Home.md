Welcome to the cse-230 wiki!



a maze game. 

The game will allow the user to walk through the maze (the user can only see part of the map while walking) to defeat monsters, avoid traps, find treasure and finally reach the target in the maze.


## Architecture

![](https://raw.githubusercontent.com/amoxicillin-v2/cse-230/dev-yiz/doc/SimpleMaze.drawio.svg)

Our project will have about 8 key components: Menu, GameLevel, LevelGen, Character, iBlock, Config, Input and Printer.

Menu is the component which will allow users to begin the game.

GameLevel component will allow users to select the level of the game (for example, easy, medium or hard)

LevelGen component should generate a random maze according to the game level selected by users.

Character component represents the game character controlled by users, it will have health, position and fov these kind of information, and it can move

iBlock components are the blocks in the maze, some of them may be empty, some of them may have monster within, and there will always be one goal block in the maze, once users reach it, they win.

Config component will try to read the whole structure of the maze from a file.

Input component is responsible for reading users' input and passing information to other components.

Printer component will try to print necessary information to users, such as the state of the game character, the visible maze map.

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

