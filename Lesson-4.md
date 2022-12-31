# Objective
- Drawing Objects in Pygame
- Animating Drawn Objects in Pygame
- Mini Project - Digital Scoreboard v3 - making better themes with shapes

# Creating Shapes
**Example shapes to create**

<img width="396" alt="Screenshot 2022-12-24 at 11 55 45 AM" src="https://user-images.githubusercontent.com/102406967/209425137-66522ca8-a71a-4d8c-902f-1c2e9fb2bf5b.png">

<img width="403" alt="image" src="https://user-images.githubusercontent.com/102406967/209419802-62b2a86e-2be3-410d-83f0-6e0037659495.png">

# Draw Rectangle
To explain
```python
        rectangle1 = pygame.Rect(10, 30, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, RED, rectangle1)
    
        rectangle2 = pygame.Rect(50, 70, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, BLUE, rectangle2)

        rectangle3 = pygame.Rect(100, 150, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, BLUE, rectangle3, 3)
```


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
To explain 
```python

        rectangle1 = pygame.Rect(10, 30, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, RED, rectangle1)
    
        rectangle2 = pygame.Rect(50, 70, 50, 70) # circle(surface, color, center, radius)
        pygame.draw.circle(WINDOW, BLUE, (50,70), 10)

        rectangle3 = pygame.Rect(100, 150, 50, 70) # ellipse(surface, color, rect)
        pygame.draw.ellipse(WINDOW, GREEN, rectangle3)
```

Full Code 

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
`pygame.draw.line(WINDOW, RED, (30,50), (300, 50)) ` - To explain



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

        pygame.draw.line(WINDOW, RED, (30,50), (300, 50)) # line(surface, color, start_pos, end_pos)

        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()

``` 

# Draw Polygon
```python

pygame.draw.polygon(WINDOW, GREEN, ((100, 140), (120, 120), (130, 160), (120, 200), (110, 180))) # polygon(surface, color, points, width=0) -> Rect
```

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

        pygame.draw.polygon(WINDOW, GREEN, ((100, 140), (120, 120), (130, 160), (120, 200), (110, 180))) # polygon(surface, color, points, width=0) -> Rect

        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()
```

# Mini Project: Draw the sample shapes 
<img width="403" alt="image" src="https://user-images.githubusercontent.com/102406967/209419802-62b2a86e-2be3-410d-83f0-6e0037659495.png">

```python

# Creating shapes

import pygame

# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300

RED = (255, 0, 0)
GREEN = (0, 255, 0)
BLUE = (0, 0, 255)
WHITE = (255, 255, 255)
ORANGE = (255, 184, 107)

# The main game loop

def main():
    
    clock = pygame.time.Clock()
    pygame.init()
    WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
    BACKGROUND = (107, 206, 255)

    run = True

    w, h = WINDOW_WIDTH//2, WINDOW_HEIGHT//2

    x = 100


    while run :
        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                pass

        # CLOUD 1 
        pygame.draw.circle(WINDOW, WHITE, (50,70), 20)
        pygame.draw.circle(WINDOW, WHITE, (75,70), 30)
        pygame.draw.circle(WINDOW, WHITE, (100,70), 20)

        # CLOUD 2
        pygame.draw.circle(WINDOW, WHITE, (50+x,70+x), 30)
        pygame.draw.circle(WINDOW, WHITE, (90+x,70+x), 50)
        pygame.draw.circle(WINDOW, WHITE, (130+x,70+x), 30)

        # SUN
        pygame.draw.circle(WINDOW, ORANGE, (75+x*2+15,70), 50)

        # CLOUD 3
        pygame.draw.circle(WINDOW, WHITE, (50+x*2,60), 20)
        pygame.draw.circle(WINDOW, WHITE, (75+x*2,60), 30)
        pygame.draw.circle(WINDOW, WHITE, (100+x*2,60), 20)

        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()
```
<img width="396" alt="Screenshot 2022-12-24 at 11 55 45 AM" src="https://user-images.githubusercontent.com/102406967/209425136-09d53304-5495-4168-b641-c9394ce09476.png">


# Moving shapes with keyboard inputs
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
                if event.key == pygame.K_q:
                    run = False
                if event.key == pygame.K_w:
                    h -= 10
                if event.key == pygame.K_s:
                    h += 10
                if event.key == pygame.K_a:
                    w -= 10
                if event.key == pygame.K_d:
                    w += 10

        if w < PADDING:
            w = PADDING
        elif w > WINDOW_WIDTH - PADDING:
            w = WINDOW_WIDTH - PADDING

        if h < PADDING: 
            h = PADDING
        elif h > WINDOW_HEIGHT - PADDING:
            h = WINDOW_HEIGHT - PADDING

        pygame.draw.circle(WINDOW, BLUE, (w,h), 10)
        
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()


```
# Continous movement

```python
        for event in pygame.event.get():
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False
            # CONTINUOUS
            keys = pygame.key.get_pressed()
            if keys[pygame.K_w]:
                h -= 3
            if keys[pygame.K_s]:
                h += 3
            if keys[pygame.K_a]:
                w -= 3
            if keys[pygame.K_d]:
                w += 3

```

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
        for event in pygame.event.get():
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False
            # CONTINUOUS
            keys = pygame.key.get_pressed()
            if keys[pygame.K_w]:
                h -= 3
            if keys[pygame.K_s]:
                h += 3
            if keys[pygame.K_a]:
                w -= 3
            if keys[pygame.K_d]:
                w += 3

        if w < PADDING:
            w = PADDING
        elif w > WINDOW_WIDTH - PADDING:
            w = WINDOW_WIDTH - PADDING

        if h < PADDING: 
            h = PADDING
        elif h > WINDOW_HEIGHT - PADDING:
            h = WINDOW_HEIGHT - PADDING

        pygame.draw.circle(WINDOW, BLUE, (w,h), 10)
        
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()

 ```

# Digital Scoreboard v3 - making better themes with shapes (Bonus)