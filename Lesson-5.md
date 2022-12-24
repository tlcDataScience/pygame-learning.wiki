# Objective

Drawing Objects in Pygame (II) + Text (Concurrently)
Moving Drawn Objects (Dynamic bounce)



# Dynamic Bounce
```python

# Creating shapes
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
        
        #pygame.display.update()
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()

 ```


Adding text 

```python
# Creating shapes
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

    label = 'Moving Ball'
    font = pygame.font.Font('freesansbold.ttf', 32)
    TextLabel = font.render(str(label), True, (0,0,0), (255,255,255))
    TextRect = TextLabel.get_rect(center=(WINDOW_WIDTH//2, 45))  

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

        WINDOW.blit(TextLabel, TextRect)
        pygame.draw.circle(WINDOW, c, (w,h), 10)
        
        #pygame.display.update()
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()

 ```
```python

# Creating shapes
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

    label = 'Moving Ball'
    font = pygame.font.Font('freesansbold.ttf', 32)
    TextLabel = font.render(str(label), True, (0,0,0), (255,255,255))
    TextRect = TextLabel.get_rect(center=(WINDOW_WIDTH//2, 45))  

    freeze = False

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
                if event.key == pygame.K_f:
                    freeze = not(freeze)
        if not freeze:
            if w < PADDING or w > WINDOW_WIDTH - PADDING:
                move_w *= -1
            
            if h < PADDING or h > WINDOW_HEIGHT - PADDING:
                move_h *= -1

            # UPDATE
            w += move_w
            h += move_h

        
            WINDOW.blit(TextLabel, TextRect)
            pygame.draw.circle(WINDOW, c, (w,h), 10)
            
            #pygame.display.update()
            pygame.display.flip()
            clock.tick(60)

if __name__ == "__main__":
    main()

 ```

```python

# Creating shapes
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

    

    freeze = False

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
                if event.key == pygame.K_f:
                    freeze = not(freeze)
        if not freeze:
            if w < PADDING or w > WINDOW_WIDTH - PADDING:
                move_w *= -1
            
            if h < PADDING or h > WINDOW_HEIGHT - PADDING:
                move_h *= -1

            # UPDATE
            w += move_w
            h += move_h

            label = f'{w}, {h}'
            font = pygame.font.Font('freesansbold.ttf', 24)
            TextLabel = font.render(str(label), True, (0,0,0), (255,255,255))
            TextRect = TextLabel.get_rect(center=(WINDOW_WIDTH//2, 45))  
        
            WINDOW.blit(TextLabel, TextRect)
            pygame.draw.circle(WINDOW, c, (w,h), 10)
            
            #pygame.display.update()
            pygame.display.flip()
            clock.tick(60)

if __name__ == "__main__":
    main()

 ```