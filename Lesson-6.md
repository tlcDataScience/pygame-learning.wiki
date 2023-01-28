# Digital Scoreboard with interactive bar
<kbd>
<img width="500" alt="image" src="https://user-images.githubusercontent.com/102406967/215028184-c1133854-f9f0-48a7-a720-72c4e9b4d79e.png">
</kbd><br>
Display of Digital Scoreboard when score is 0-0
<br><br>
<kbd>
<img width="500" alt="image" src="https://user-images.githubusercontent.com/102406967/215028238-0aaeb6d7-b8a2-4b64-adf8-2941974defc4.png">
</kbd><br>
Display of Digital Scoreboard when score is 10-4
<br> 

# Objective
- Development Strategy:
Project - Scoreboard v2 with a visual power scale

# User Guide
## Description

This Python code is emulate a digital scoreboard for 2 players. User will be able to keep track of the 2 players by entering the input via the keyboard buttons. A visual power scale is included to show have a visual indicator of which team is winning. 

## Screen

This screen will be a basic display of the respective scores of the 2 players. Player 1 score will be shown on the left and Player 2 score will be shown on the right.

### Scenario

Scores are not allowed to be negative in this version. Scores can go up till 20.

## Instruction

| Action           | Outcome                                     |
| ---------------- | ------------------------------------------- |
| Press 'a'        | Increase the score of Player 1 by 1         |
| Press 's'        | Increase the score of Player 2 by 1         |
| Press 'z'        | Decrease the score of Player 1 by 1         |
| Press 'x'        | Decrease the score of Player 2 by 1         |
| Press 'r'        | Reset both Player 1 and Player 2 score to 0 |
| Press 'Spacebar' | Exit the Scoreboard                         |

# Developer Guide

## Description

This Python code is emulate a digital scoreboard for 2 players. User will be able to keep track of the 2 players by entering the input via the keyboard buttons. User should be able to have a visual cue on the scoreboard. This visual cue is a ratio between the 2 players score.

## Screen

This screen will be a basic display of the respective scores of the 2 players with an interactive bar that moves based on the scores of the players. Player 1 score will be shown on the left and Player 2 score will be shown on the right. The interactive bar will be shown in the middle.

### Scenario

Scores are not allowed to be negative in this version. Scores can go up till 20.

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
[Sample Code](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L6/main.py)

# Enhancement
## Additional Features
- As a user, I want to be able to select different themes (at least 2) - not color but different bar graphs
- As a user, I want to display past winnings - history records

_When the student has additional time_

[First Feature](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L6/bonus_1.py)

[Second Feature](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L6/bonus_2.py)