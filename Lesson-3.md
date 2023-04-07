# Table of contents

| Content              | Remark |
| -------------------- | ------ |
| 1. Objective         | ---    |
| 2. User Requirements | ---    |
| 3. Development Guide | ---    |
| 4. Enhancement       | ---    |

# Digital Scoreboard

<kbd> <img width="500" alt="image" src="https://user-images.githubusercontent.com/102406967/215045430-322b4c38-7afe-4631-af30-f2508b21dde7.png"> </kbd> <br>
_Display of Digital Scoreboard when score is 0-0_
<br><br>
<kbd> <img width="500" alt="image" src="https://user-images.githubusercontent.com/102406967/215045605-250aa654-bb8f-4922-8eb5-bfeb2c609e16.png"> </kbd> <br>
_Display of Digital Scoreboard when score is 14-4_

# 1. Objective

- Development Strategy:
- Digital Scoreboard - only text

# 2. User Requirements

This Python code is emulate a digital scoreboard for 2 players. User will be able to keep track of the 2 players by entering the input via the keyboard buttons.

This screen will be a basic display of the respective scores of the 2 players. Player 1 score will be shown on the left and Player 2 score will be shown on the right.

# 3. Development Guide

Scores are not allowed to be negative in this version. Scores can go up till 20.

| Action           | Outcome                                     |
| :--------------- | :------------------------------------------ |
| Press 'a'        | Increase the score of Player 1 by 1         |
| Press 's'        | Increase the score of Player 2 by 1         |
| Press 'z'        | Decrease the score of Player 1 by 1         |
| Press 'x'        | Decrease the score of Player 2 by 1         |
| Press 'r'        | Reset both Player 1 and Player 2 score to 0 |
| Press 'Spacebar' | Exit the Scoreboard                         |

This Python code is emulate a digital scoreboard for 2 players. User will be able to keep track of the 2 players by entering the input via the keyboard buttons.

This screen will be a basic display of the respective scores of the 2 players. Player 1 score will be shown on the left and Player 2 score will be shown on the right.

Scores are not allowed to be negative in this version. Scores can go up till 20.

## 3.1 Sample Code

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

## 3.2 Full Code

[Sample Code](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L3/main.py)

## 4. Enhancement

Add the following features to improve on the exsting code

- As a user, I want to be able to select different themes (at least 3) and able to rotate
- As a user, I want to display past winnings

_When the student has additional time_

[First Feature](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L3/bonus_1.py)

[Second Feature](https://raw.githubusercontent.com/tlcDataScience/pygame-learning/main/Pygame%20build-up/L3/bonus_2.py)
