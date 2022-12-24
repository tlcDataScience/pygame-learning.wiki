# Creating Shapes
## Example shapes to create
![image](https://user-images.githubusercontent.com/102406967/209415259-392d9d9b-d49c-464c-a8a4-2f6fcfcbc95e.png)
![image](https://user-images.githubusercontent.com/102406967/209415285-dedf3976-0297-49ff-a8bb-9bbcc7e69142.png)

# Objective
- Drawing Objects in Pygame (I)

# Draw Rectangle 
```python

# Creating shapes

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

    w, h = WINDOW_WIDTH//2, WINDOW_HEIGHT//2

    while run :
        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                pass


        rectangle1 = pygame.Rect(10, 30, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, RED, rectangle1)
    
        rectangle2 = pygame.Rect(50, 70, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, BLUE, rectangle2)

        rectangle3 = pygame.Rect(100, 150, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, BLUE, rectangle3, 3)
        
        #pygame.display.update()
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()

```

# Draw Circle & Ellipses
```python
# Creating shapes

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

    w, h = WINDOW_WIDTH//2, WINDOW_HEIGHT//2

    while run :
        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                pass


        rectangle1 = pygame.Rect(10, 30, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, RED, rectangle1)
    
        rectangle2 = pygame.Rect(50, 70, 50, 70) # circle(surface, color, center, radius)
        pygame.draw.circle(WINDOW, BLUE, (50,70), 10)

        rectangle3 = pygame.Rect(100, 150, 50, 70) # ellipse(surface, color, rect)
        pygame.draw.ellipse(WINDOW, GREEN, rectangle3)


        # pygame.draw.rect(WINDOW, BLUE, rectangle1)

        # pygame.draw.circle(WINDOW, BLUE, (200, 90), 40, 2)
        
        #pygame.display.update()
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()
```

# Draw Line
_todo_ 

# Draw Polygon
_todo_

# Task: Draw the sample shapes 
_todo_ 

# Bonus: Upgrading Digital Scoreboard v3 - making better themes with shapes