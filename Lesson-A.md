# Table of contents

| Content              | Remark |
| -------------------- | ------ |
| 1. Objective         | ---    |
| 2. User Requirements | ---    |
| 3. Development Guide | ---    |
| 4. Enhancement       | ---    |

# 1. Objective

- Development Strategy
- Countdown Transition

# 2. User Requirements

## 2.1 User Stories

| User Story                                                                                                                                | Acceptance Criteria                                                  |
| ----------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| 1. As a player, I want to be able to move the snake up, down, left, and right by using the ASWD keys so that I can control its movements. | The snake's body should follow the head, creating a trail behind it. |
| 2. As a player, I want the snake to grow longer each time it eats a bug so that it becomes more challenging to navigate around obstacles. | When the snake eats a bug, its length should increase by one.        |
| 3. As a player, I want to see bugs randomly appear on the screen so that I can move the snake to eat them.                                | Bugs should appear randomly on the game board.                       |
| 4. As a player, I want to be able to see the current score (number of bugs eaten) on the screen so that I can keep track of my progress.  | The score should increase by one each time the snake eats a bug      |

## 2.2 Personas

### 2.2.1 Persona 1: Casual Gamer

**Name:** Sarah

**Age:** 28

**Occupation:** Marketing Executive

**Behavior:** Sarah enjoys playing casual games on her phone during her commute to work. She likes games that are easy to understand and don't require a lot of time to play. She likes to challenge herself by trying to beat her own high score.

**Goals:** Sarah wants to play a game that is easy to pick up and doesn't require a lot of time commitment. She wants to feel a sense of accomplishment by achieving a high score.

### 2.2.2 Persona 2: Retro Gamer

**Name:** Michael

**Age:**45

**Occupation:** Software Engineer

**Behavior:** Michael enjoys playing classic games from his childhood. He likes games that are simple to play but difficult to master. He enjoys the nostalgia of playing games that he used to play when he was younger.

**Goals:** Michael wants to play a game that reminds him of the classic games he used to play when he was younger. He wants to feel a sense of nostalgia and relive his childhood memories. He also wants a game that provides a good challenge and requires strategy to win.

# 3. Development Guide

This code is a basic implementation of a snake game using the Pygame library in Python.

The game has a snake object, a bug object, and a screen object. The snake object moves around the screen, and the goal is to eat the bug object to gain points. The screen object displays the score. The game ends when the snake collides with the boundaries of the screen or with its own body.

The snake can be moved by using the ASWD keys, and the 'q' key can be pressed to quit the game. The 'r' key is used for debugging purposes to grow the snake manually.

The bug object is randomly generated on the screen, and when the snake collides with it, it is randomly regenerated in a new location, and the snake grows.

The code uses a while loop to keep running the game until the user presses the 'q' key or the game ends. The clock object controls the frame rate of the game, and the pygame.display.flip() function updates the display.

Overall, this code provides a good foundation for a basic snake game, but it could be improved by adding sound effects, different levels, and obstacles.

## 3.1 Screen

The Pygame screen will be a full-screen window with a black background.

In the center of the screen, there will be a snake object represented by a yellow circle and a randomly placed bug object represented by a green circle.

The snake can be controlled by pressing the 'a', 'd', 'w', and 's' keys on the keyboard, which will move the snake left, right, up, and down respectively. The game will continue until the user presses the 'q' key, at which point the game will close.

The top-left corner of the screen will show a label with the text "bug: X", where X is the number of bugs eaten by the snake during the game.

The label will update in real-time as the user plays the game.

![image](https://user-images.githubusercontent.com/102406967/233605724-4855070e-c9c3-482c-a4df-23f1e8e75c99.png)


## 3.2 Behaviour

| Action    | Outcome       |
| --------- | ------------- |
| Press 'a' | Move Left     |
| Press 's' | Move Down     |
| Press 'w' | Move Up       |
| Press 'd' | Move Down     |
| Press 'p' | Pause         |
| Press 'q' | Exit the game |

In the initial implementation, you could program it to make the snake move every time the key is pressed, without requiring continuous movement.

## 3.3 Concepts

## 3.4 Code
[Replit Code](https://replit.com/@tlcDataScience/SnakeV1#main.py)

# 4. Enhancement
[Replit Code V2](https://replit.com/@tlcDataScience/SnakeV2#main.py)
[Replit Code V3](https://replit.com/@tlcDataScience/SnakeV3#main.py)