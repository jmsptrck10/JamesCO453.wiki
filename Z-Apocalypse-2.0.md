# Game Description
This app will a create a simple 2D game similar to PacMan where the player moves a character around the screen eating, picking up or shooting some item, whilst other actors (objects that also move around) hinder or get in the way of the player's character completing their mission.    

The app can be developed using C# and [MonoGame](https://www.monogame.net/) for any suitable platform such as Mobile Phone, Tablet, Games Console or Desktop using IOS, Android, Windows, Linux, PS4, XBox.  This video [The Best Games Made with MonoGame](https://www.youtube.com/watch?v=0S8pixXWqD0&ab_channel=AskGamedev) is a good introduction to the history of MonoGame.

If you are working on a Mac with IOS please watch the first 7 minutes of [Getting Started with MonoGame using Visual Studio for Mac](https://www.youtube.com/watch?v=Hxo9A0-qcVo&ab_channel=TheDarksideofMonoGame)

[Please watch the following YouTube Video Series over the Easter Break](https://github.com/BNU-CO453/ConsoleApps15/wiki/Introduction-to-MonoGame)     

Take a copy if this wiki page and come back from Easter with a selected game outline including a general description of the game and a list of specific features that match the original user requirements.   

You can start the game from scratch with a new MonogGame project (see the videos for week 9) or take a copy of this       
[App05 MonoGame Template created by Derek and Andrei by clicking on the **Use this Template** Button](https://github.com/BNU-CO453/App05MonoGame) or     
[App05 MonoGame Template for Mac IOS](https://github.com/BNU-CO453/MacApp05Game)      
[Blank MonoGame using OpenGL for Mac and Windows](https://github.com/BNU-CO453/MonoGameOpenGL.git)
   
![MonoGame](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/Zcs%20(1).jpg)
# General Game Requirements
*The student must remove these general features and replace them with a specific game summary and list of proposed specific game features to gain the marks.  The deadline is Week 11*

The game must be based on an Object-Oriented approach using at least three classes and containing the following basic general features.  You can use other languages such as Java or Python.

## Basic Features
1. The player can move a character around the screen to accomplish some objective.
2. Other moving objects/characters will try to stop the player accomplishing their objective.
3. As the player proceeds their score can be increased by certain acts.
4. As the player proceeds their time/health/energy or some other attribute will be decreased by certain acts.
5. There should be graphical setting or background for the game.

## Advanced Features
6. The game contains fixed objects such as walls, trees, rocks.
7. The game should contain collision detection between the player object and other objects
8. Some of the moving characters are animated.
9. The game contains projectiles
10. The game can spawn enemies

## Outstanding Features
11. The game contains sound effects and music
12. The game demonstrates outstanding game play

# Game Analysis & Design
## Game Use Case Diagram 
![Game's use case diagram](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/zombie-use%20case.png)

## Use Case Descriptions 
Use Case: Shoot Projectile
Description: This use case represents the action of the player shooting a projectile to hit zombies and earn score.
Actors: Player
Preconditions: The game is in progress, and the player has ammunition available.
Flow of Events:
The player aims at a zombie using the mouse cursor.
The player clicks the left mouse button to shoot a projectile.
The projectile is created and launched towards the aimed position.
The projectile collides with a zombie, resulting in a score increase.
Post conditions: The projectile is created and launched, and the score is updated.

Use Case: Zombie Attack
Description: This use case represents the action of zombies approaching the player and attacking them.
Actors: Player, Zombie
Preconditions: The game is in progress, and there are zombies present in the game world.
Flow of Events:
Zombies move towards the player's position with a specific speed.
If a zombie reaches the player's position, it initiates an attack.
The player's health is reduced based on the severity of the attack.
Post conditions: The player's health is updated, and the game continues.

Use Case: Level Change
Description: This use case represents the change in game level after a specific duration.
Actors: System
Preconditions: The game is in progress, and the specified time interval for level change has passed.
Flow of Events:
After the specified time interval, the system triggers a level change.
The level is incremented, and the speed of the zombies increases.
Post conditions: The game level is updated, and the speed of zombies is adjusted.

Use Case: Increased Firing Intensity
Description: This use case represents the increase in firing intensity as the player achieves a certain score threshold.
Actors: Player
Preconditions: The game is in progress, and the player has achieved the specified score threshold.
Flow of Events:
The system detects that the player has reached the score threshold.
The firing intensity is increased, allowing the player to shoot multiple projectiles simultaneously.
Post conditions: The player can fire multiple projectiles at once.


## Game Class Diagram 
![Game's Class Diagram](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/zombie-class-diagram.png)
## Game Class Diagram - Sprite Inheritance
![Game's Class Diagram Sprite Inheritance](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/zombie-sprite.png)

# Game Testing
## Screen Shots
![Game screenshots](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/Zcs%20(2).jpg)
![Game screenshots](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/Zcs%20(3).jpg)
![Game screenshots](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/Zcs%20(4).jpg)
![Game screenshots](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/Zcs%20(5).jpg)
![Game screenshots](https://github.com/rayansyed95/CO453-Rayansyed/blob/master/ConsoleAppProject/Images/Zcs%20(6).jpg)



# Z Apocalypse 2.0 Black Box Testing

## Black Box Tests on Environment

| Test         | Data     | Expected Result                                           | Actual Result                                             | Comment |
|--------------|----------|-----------------------------------------------------------|-----------------------------------------------------------|---------|
| Environment  | Myworld  | Display the game environment on screen                    | Display the game environment on screen                    | ok      |

## Black Box Tests on Scoreboard

| Test      | Data  | Expected Result                                                              | Actual Result                                                              | Comment |
|-----------|-------|------------------------------------------------------------------------------|----------------------------------------------------------------------------|---------|
| Scoreboard| score | Display score based on player's zombie kills on the top right of the screen   | Display score based on player's zombie kills on the top right of the screen | ok      |
| Scoreboard| cash  | Display cash accumulated every zombie kill on the top right of the screen     | Display cash accumulated every zombie kill on the top right of the screen  | ok      |
| Scoreboard| level | Display current level which changes every 80 seconds                          | Display current level which changes every 80 seconds                       | ok      |

## Black Box Tests on Main Character

| Test           | Data      | Expected Result                                                  | Actual Result                                                  | Comment |
|----------------|-----------|------------------------------------------------------------------|------------------------------------------------------------------|---------|
| Main Character | move up   | The character moves north using the (W) key                 | The character moves north using the (W) key                | ok      |
| Main Character | move down | The character moves south using the (S) key               | The character moves south using the (S) key              | ok      |
| Main Character | move left | The character moves west using the (A) key                | The character moves west using the (A) key               | ok      |
| Main Character | move right| The character moves east using the (D) key               | The character moves east using the (D) key              | ok      |
| Main Character | face up   | The character faces north when the mouse cursor is dragged up    | The character faces north when the mouse cursor is dragged up   | ok      |
| Main Character| face down | The character faces south when the mouse cursor is dragged down  | The character faces south when the mouse cursor is dragged down | ok      |
| Main Character | face left| The character faces west when the mouse cursor is dragged left   | The character faces west when the mouse cursor is dragged left  | ok      |
| Main Character| face right| The character faces east when the mouse cursor is dragged right  | The character faces east when the mouse cursor is dragged right | ok      |

## Black Box Tests on Zombies

| Test   | Data    | Expected Result                                                   | Actual Result                                                   | Comment |
|--------|---------|-------------------------------------------------------------------|-------------------------------------------------------------------|---------|
| Zombie | spawn   | Generates zombies in the environment randomly                     | Generates zombies in the environment randomly                    | ok      |
| Zombie | movemnt | The spawned zombies will move forwards to the main character      | The spawned zombies will move forwards to the main character      | ok      |
| Zombie | health  | The zombies will die and disappear if collided with 10 projectiles | The zombies will die and disappear if collided with 10 projectiles | ok      |

## Black Box Tests on Player's health bar

| Test              | Data   | Expected Result                                                   | Actual Result                                                   | Comment |
|-------------------|--------|-------------------------------------------------------------------|-------------------------------------------------------------------|---------|
| Player's health bar| health | The player will lose health and die if collided with a zombie 7 times | The player will lose health and die if collided with a zombie 7 times | ok |

## Black Box Tests on Upgrade button

| Test          | Data    | Expected Result                                                    | Actual Result                                                     | Comment |
|---------------|---------|--------------------------------------------------------------------|--------------------------------------------------------------------|---------|
| Upgrade button| display | The upgrade button will display on the top right of the environment | The upgrade button will display on the top right of the environment | ok |
| Upgrade button| disappear | The upgrade button disappears after the second upgrade of the gun  | The upgrade button disappears after the second upgrade of the gun   | ok |

## Black Box Tests on Gun projectile

| Test           | Data                   | Expected Result                                    | Actual Result                                    | Comment |
|----------------|------------------------|----------------------------------------------------|--------------------------------------------------|---------|
| Gun projectile | Gun projectile         | The main character shoots 4 bullets in one line if you press any button on the mouse once      | The main character shoots 4 bullets in one line if you press any button on the mouse once    | ok      |
| Gun projectile | Gun projectile upgrade 1| After the first upgrade, the main character shoots 8 bullets in two lines if you press any button on the mouse once  | After the upgrade, the main character shoots 8 bullets in two lines if you press any button on the mouse once  | ok      |
| Gun projectile | Gun projectile upgrade 2| After the second upgrade, the main character shoots 12 bullets in three separate lines if you press any button on the mouse once  | After the second upgrade, the main character shoots 12 bullets in three separate lines if you press any button on the mouse once  | ok |

## Black Box Tests on Print text "Win" or "Lose"

| Test               | Data  | Expected Result                                                      | Actual Result                                                      | Comment |
|--------------------|-------|----------------------------------------------------------------------|--------------------------------------------------------------------|---------|
| Print text "Win" or "Lose" | Win | When the game is finished, "Congratulations, You Win!" text will print on the middle of the screen  | When the game is finished, "Congratulations, You Win!" text will print on the middle of the screen | ok      |
| Print text "Win" or "Lose" | Lose| When the main character dies before the game is finished, "You Lose" + "the time that the player survives" text will print on the middle of the screen | When the main character dies before the game is finished, "You Lose" + "the time that the player survives" text will print on the middle of the screen | ok      |

## Black Box Tests on Background Sound Music

| Test | Data | Expected Result | Actual Result | Comment |
| -- | -- | -- | -- | -- |
| Background Sound Music | Game start | Background music starts playing when the game begins | Background music starts playing when the game begins | ok |
| Background Sound Music | Game end | Background music stops playing when the game ends | Background music stops playing when the game ends | ok |

## Black Box Tests on Sound Effects

| Test | Data | Expected Result | Actual Result | Comment |
| -- | -- | -- | -- | -- |
| Sound Effects | Weapon Upgrade | Sound effect plays when weapon upgrade is ready | Sound effect plays when weapon upgrade is ready | ok |
| Sound Effects | Gun shot | Sound effect plays when the gun fires | Sound effect plays when the gun fires | ok |
| Sound Effects | Player hit | Sound effect plays when the player is hit | Sound effect plays when the player is hit | ok |
| Sound Effects | Player wins | Sound effect plays when the player wins | Sound effect plays when the player wins | ok |
| Sound Effects | Player loses | Sound effect plays when the player dies | Sound effect plays when the player is dies | ok |

## Black Box Tests on Obstacles

| Test | Data | Expected Result | Actual Result | Comment |
| -- | -- | -- | -- | -- |
| Obstacles | Collision with Player | Player cannot move through obstacles | Player cannot move through obstacles | ok |
| Obstacles | Collision with Zombies | Zombies cannot move through obstacles | Zombies cannot move through obstacles | ok |
| Obstacles | Projectile interaction | Projectiles cannot fire through obstacles | Projectiles cannot fire through obstacles | ok |



# Evaluation
1. Limitation: Time-based Power-ups - Implement power-ups that have a limited duration. For example, temporary invincibility or increased firing rate for a limited time. This adds a strategic element to the game as players must time their power-ups effectively.
2. Extension: Multiple Player Characters - Allow players to choose from different characters, each with unique abilities or attributes. This adds variety and replay value to the game, as players can experiment with different playstyles and strategies.
3. Limitation: Limited Ammunition - Introduce a limitation on ammunition for the player's projectiles. This adds a challenge for the player, forcing them to manage their ammunition wisely and making each shot count. It also adds an element of resource management to the gameplay.
4. Extension: Upgradable Weapons - Implement a system where players can upgrade their weapons over time by collecting in-game currency or achieving certain milestones. Upgrades can include increased damage, larger projectile range, or special abilities. This provides a sense of progression and rewards players for their performance.
5. Limitation: Dynamic Environment - Introduce obstacles or changing elements in the game environment that affect gameplay. For example, moving platforms or destructible barriers that require players to adapt their strategies. This adds complexity and unpredictability to the gameplay, keeping players engaged and challenged.