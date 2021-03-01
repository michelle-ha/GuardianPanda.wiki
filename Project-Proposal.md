# Background
Guardian Panda is a 2D console game in which a player controls a panda character using keyboard keys. The goal of the game is to protect defenseless automated characters from waves of attacking mobs. The game ends when the panda's health reaches 0 or more than 50 characters are captured by enemies. The game increases in difficulty as the timer runs.  

# Functionality & MVP

The main features of the game are:
* Users are able to start, pause, and reset the game board
* Users are able to move their character using the keyboard arrows
* Users are able to attack enemies
* Overall score is properly shown 
* Level difficulty increases as time passes
* Resources are periodically dropped within the game to powerup the character

In addition, this project will include:
* An About screen describing the background and rules of the game
* A production README

# Wireframes

The game layout will consist of main screen for game play, with the story/controls on the left, and score/timer on top. Game controls include play, pause, and reset. 

<img src="https://github.com/michelle-ha/GuardianPanda/blob/main/images/wireFrame.png" alt="coding" width="700" height="500"/>

# Architecture and Technologies

This project will be implemented with the following technologies:

* JavaScript for game logic
* HTML for game rendering
* CSS for game visualization

The HTML canvas element will be utilized to draw graphics via JavaScript. Image sprites will be utilized for character and game animation.

# Implementation Timeline
Day 1:Project proposal and basic game setup
* Finish the project proposal
* Finalize gameplay and game objectives
* Download appropriate image sprites and background
* Setup game canvas
* Render image sprites on the game canvas

Day 2: Character mobility
* Create character movement actions
* Change character animation based on movement animation
* Make sure characters are unable to walk off screen 
* Implement movement flow of defenders/attackers

Day 3: Character attacks
* Create a collision function between characters
* Update timer/score throughout the game
* Have a Game Over message that pauses/ends the game

Day 4: Level difficulty and upgrades
* As the timer increases, the level of difficulty increases (number of enemies, enemy health, etc)
* Powerups and health potions periodically drop for the character

Day 5: Finalization
* Upload to gitHub
* Make sure there are no bugs
* Finish any incomplete MVPs

# Future plans
* Game music
* Panda "evolves" in image over time
* Add more enemy characters