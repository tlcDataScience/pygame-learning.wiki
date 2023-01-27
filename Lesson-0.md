# Setting up

Download Visual Studio Code   
https://code.visualstudio.com/download

Download Python3  
https://www.python.org/downloads/

Once downloaded, open Visual Studio Code. Within Visual Studio Code navigate to a working folder & create a main.py as the file name. Inside `main.py` you may copy the following code

```python
print("Hello World")
```

To run the python file, go to terminal & run `python3 main.py` or `py main.py`

To download Pygame, go to terminal & run `pip3 install pygame`

# Sample Pygame

You may now run a sample Pygame code - Bouncing Red Ball

```python
import random
import pygame

# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300

RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE = (0, 0, 255)

# The main game loop

def main():
    
    clock = pygame.time.Clock()
    pygame.init()
    WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
    BACKGROUND = (255, 255, 255)    
    PADDING = 20

    run = True
    c = RED
    Selection = [GREEN, BLUE]

    w, h = WINDOW_WIDTH//2, WINDOW_HEIGHT//2

    move_w = 3
    move_h = 3

    while run :

        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False
                if event.key == pygame.K_x:
                    c = random.choice(Selection)
                    Selection = [RED, GREEN, BLUE]
                    Selection.remove(c)

        if w < PADDING or w > WINDOW_WIDTH - PADDING:
            move_w *= -1
        
        if h < PADDING or h > WINDOW_HEIGHT - PADDING:
            move_h *= -1

        # UPDATE
        w += move_w
        h += move_h

        pygame.draw.circle(WINDOW, c, (w,h), 10)
        pygame.display.update()
        clock.tick(60)

if __name__ == "__main__":
    main()


```