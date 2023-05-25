# Game Description
This app will create a 2D game called "Z Apocalypse" using the MonoGame framework. The game is set in a post-apocalyptic world infested with zombies, and the player's mission is to survive as long as possible while fighting off the undead. The player controls a character armed with a gun and must navigate through the environment, avoiding obstacles and shooting zombies. The game features various levels, with increasing difficulty over time.

# Specific Game Features
* Player Control: The player can move the character using arrow keys or WASD keys to navigate in the game world.
* Zombie Spawning: Zombies will spawn randomly from different positions on the screen and move towards the player.
* Projectile Shooting: The player can shoot projectiles (bullets) from their gun to eliminate zombies. The bullets will travel in a straight line and destroy zombies upon collision.
* Scoreboard: The game displays a scoreboard that keeps track of the player's score, which increases with each zombie kill.
* Health Bar: The player has a health bar that decreases when hit by zombies. If the health reaches zero, the player loses the game.
* Upgrade System: There is an upgrade button that allows the player to upgrade their weapon by spending accumulated cash from zombie kills. The weapon can be upgraded multiple times, increasing the number of projectiles fired per shot.
* Level Progression: The game features different levels that increase in difficulty over time. Each level lasts for a specific duration, and the game advances to the next level automatically.
* Win/Lose Condition: If the player survives until the end of the final level, a "Congratulations, You Win!" message is displayed. If the player's health reaches zero before completing all levels, a "You Lose" message with the survival time is shown.
* Background Sound Music: The game includes background music that plays throughout the gameplay.
* Sound Effects: The game has sound effects for zombie spawns, zombie deaths, gunshots, and player getting hit.
* Obstacles: The game includes fixed objects such as walls and trees that act as obstacles for both the player and zombies. They prevent characters from passing through.
* Animated Zombies: The zombie characters have simple animations to make their movement appear more realistic.
* Projectile-Obstacle Interaction: Projectiles cannot pass through obstacles. If a projectile collides with an obstacle, it will be destroyed.
* Projectile-Zombie Interaction: Projectiles can kill zombies upon collision. If a projectile hits a zombie, the zombie's health decreases, and it will be destroyed when the health reaches zero.
* Upgrade Button Disappearance: After reaching the maximum weapon upgrade level, the upgrade button disappears from the game screen.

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
| Scoreboard| level | Display current level which changes every 60 seconds                          | Display current level which changes every 80 seconds                       | ok      |

## Black Box Tests on Main Character

| Test           | Data      | Expected Result                                                  | Actual Result                                                  | Comment |
|----------------|-----------|------------------------------------------------------------------|------------------------------------------------------------------|---------|
| Main Character | move up   | The character moves north using the up arrow key                 | The character moves north using the up arrow key                | ok      |
| Main Character | move down | The character moves south using the down arrow key               | The character moves south using the down arrow key              | ok      |
| Main Character | move left | The character moves west using the left arrow key                | The character moves west using the left arrow key               | ok      |
| Main Character | move right| The character moves east using the right arrow key               | The character moves east using the right arrow key              | ok      |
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
| Player's health bar| health | The player will lose health and die if collided with a zombie six times | The player will lose health and die if collided with a zombie 7 times | ok |

## Black Box Tests on Upgrade button

| Test          | Data    | Expected Result                                                    | Actual Result                                                     | Comment |
|---------------|---------|--------------------------------------------------------------------|--------------------------------------------------------------------|---------|
| Upgrade button| display | The upgrade button will display on the top right of the environment | The upgrade button will display on the top right of the environment | ok |
| Upgrade button| disappear | The upgrade button disappears after the second upgrade of the gun  | The upgrade button disappears after the second upgrade of the gun   | ok |

## Black Box Tests on Gun projectile

| Test           | Data                   | Expected Result                                    | Actual Result                                    | Comment |
|----------------|------------------------|----------------------------------------------------|--------------------------------------------------|---------|
| Gun projectile | Gun projectile         | The main character shoots 4 bullets in one line towards      | The main character shoots 4 bullets in one line towards    | ok      |
| Gun projectile | Gun projectile upgrade 1| After the upgrade, the main character shoots 4 bullets each in 2 lines towards | After the upgrade, the main character shoots 4 bullets each in 2 lines towards | ok      |
| Gun projectile | Gun projectile upgrade 2| After the second upgrade, the main character shoots 4 bullets each in 3 lines towards | After the second upgrade, the main character shoots 4 bullets each in 3 lines towards | ok |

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

## Black Box Tests on Obstacles

| Test | Data | Expected Result | Actual Result | Comment |
| -- | -- | -- | -- | -- |
| Obstacles | Collision with Player | Player cannot move through obstacles | Player cannot move through obstacles | ok |
| Obstacles | Collision with Zombies | Zombies cannot move through obstacles | Zombies cannot move through obstacles | ok |
| Obstacles | Projectile interaction | Projectiles cannot move through obstacles | Projectiles cannot move through obstacles | ok |



# Evaluation
1. Limitation: Time-based Power-ups - Implement power-ups that have a limited duration. For example, temporary invincibility or increased firing rate for a limited time. This adds a strategic element to the game as players must time their power-ups effectively.
2. Extension: Multiple Player Characters - Allow players to choose from different characters, each with unique abilities or attributes. This adds variety and replay value to the game, as players can experiment with different playstyles and strategies.
3. Limitation: Limited Ammunition - Introduce a limitation on ammunition for the player's projectiles. This adds a challenge for the player, forcing them to manage their ammunition wisely and making each shot count. It also adds an element of resource management to the gameplay.
4. Extension: Upgradable Weapons - Implement a system where players can upgrade their weapons over time by collecting in-game currency or achieving certain milestones. Upgrades can include increased damage, larger projectile range, or special abilities. This provides a sense of progression and rewards players for their performance.
5. Limitation: Dynamic Environment - Introduce obstacles or changing elements in the game environment that affect gameplay. For example, moving platforms or destructible barriers that require players to adapt their strategies. This adds complexity and unpredictability to the gameplay, keeping players engaged and challenged.