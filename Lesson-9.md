# Digital Scoreboard with an interactive Bar and Avatar
<kbd> <img width="493" alt="image" src="https://user-images.githubusercontent.com/102406967/215033820-0b2cd348-df18-4cbb-98d0-5bf9d56df0d9.png"> </kbd><br>
Display of Digital Scoreboard when score is 10-4


# Objective
- Development Strategy:
- Digital Scoreboard + Image + Transition

# User Guide

## Description

This Python code is emulate a digital scoreboard for 2 players with an additional power bar at the middle to determine who is winning. User will be able to keep track of the 2 players by entering the input via the keyboard buttons.

## Screen

This screen will be a display of the respective scores of the 2 players with a power bar in the middle. Player 1 score will be shown on the left and Player 2 score will be shown on the right. Scores are not allowed to be negative in this version. For each player, there will be an avatar assigned to each player. Avatar is shown on top of the player.

Player 1 will be represented in Red; Player 2 will be represented in Blue

### Scenario

If Player 1 is 0 and Player 2 is 0, the power bar will be White.  
If Player 1 is 0 and Player 2 is not 0, the power bar will be Blue.  
If Player 2 is 0 and Player 1 is not 0, the power bar will be Red.

| Player 1 Score | Player 2 Score | Power Bar |
| :------------: | :------------: | :-------: |
|       0        |       0        |   White   |
|       0        |       5        |   Blue    |
|       5        |       0        |    Red    |



## Instruction

| Action           | Outcome                                     |
| ---------------- | ------------------------------------------- |
| Press 'a'        | Increase the score of Player 1 by 1         |
| Press 's'        | Increase the score of Player 2 by 1         |
| Press 'z'        | Decrease the score of Player 1 by 1         |
| Press 'x'        | Decrease the score of Player 2 by 1         |
| Press 'r'        | Reset both Player 1 and Player 2 score to 0 |
| Press 'Spacebar' | Exit the Scoreboard                         |

## Behaviour
For the keyboard inputs, the following code can be referenced while building your Pygame Code.

```python 
for event in pygame.event.get(): 
    if event.type == pygame.KEYDOWN and state == 0: 
        if event.key == pygame.K_a: 
            if Player1 < 20: Player1 += 1 
        elif event.key == pygame.K_s: 
            if Player2 < 20: Player2 += 1 
        elif event.key == pygame.K_z: 
            if Player1 != 0: Player1 -= 1 
        elif event.key == pygame.K_x: 
            if Player2 != 0: Player2 -= 1 
        elif event.key == pygame.K_r: 
            Player1 = 0 
            Player2 = 0 
        elif event.key == pygame.K_SPACE: 
            run = False 
```

| Action           | Outcome                                     |
| ---------------- | ------------------------------------------- |
| Press 'a'        | Increase the score of Player 1 by 1         |
| Press 's'        | Increase the score of Player 2 by 1         |
| Press 'z'        | Decrease the score of Player 1 by 1         |
| Press 'x'        | Decrease the score of Player 2 by 1         |
| Press 'r'        | Reset both Player 1 and Player 2 score to 0 |
| Press 'Spacebar' | Exit the Scoreboard                         |

# Full Code
[Sample Code](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L9/main.py)

# Enhancement
## Additional Features
- As a user, I want to pre-select the avatars first
- As a user, I want to show the winner after computing the score

_When the student has additional time_

[First Feature](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L9/bonus_1.py)

[Second Feature](...) WIP