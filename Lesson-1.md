# Objective 

The objective of this lesson:
- Pygame Basics
- Keyboard Inputs
- Mini Project - Color picker v1


# Setting up the Pygame Window

Let's begin with running a sample code using Python pygame.

**Sample Code**
```python
import pygame

pygame.init()
 
# Colours
BACKGROUND = (255, 255, 255)
 
# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300
 
WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
 
# The main game loop
while True :
    # Get inputs
    for event in pygame.event.get() :
      pass
 
    # Render elements of the game
    WINDOW.fill(BACKGROUND)
    pygame.display.update()
```

# Understanding how the game renders the data for Pygame

Breaking down the sample code that was given, pygame can be easily read by looking at 
1. setting up of the screen 
2. reading of the inputs during the game runtime
3. updating

The following lines of code:

**Loads in pygame module and initialises a pygame environment** 
```Python
import pygame
pygame.init()
```

**Sets up the parameters for the screen and creates a window**

In this instance, we have see the color to white (255, 255, 255) with a window size of 400 x 300 pixels 
```Python
# Colours
BACKGROUND = (255, 255, 255)
 
# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300
 
WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
```

**Creating a loop to run the pygame**

Within the while loops, we need to continuously listen to pygame.events. We will also need to run refresh pygame display screen.

```Python 
while True :
    # Get inputs
    for event in pygame.event.get() :
      pass
 
    # Render elements of the game
    WINDOW.fill(BACKGROUND)
    pygame.display.update()
```
# To force quite the Pygame Window
- Go to the terminal & hit CTRL-C 


# Changing Screen Size
In order to change the size of the screen, we can change the dimensions. Try to adjust the values for the WIDTH and HEIGHT

```python
import pygame

pygame.init()
 
# Colours
BACKGROUND = (255, 255, 255)
 
# Game Setup
WINDOW_WIDTH = 400 ### CHANGE THE WIDTH HERE
WINDOW_HEIGHT = 300 ### CHANGE THE HEIGHT HERE
 
WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
 
# The main game loop
while True :
    # Get inputs
    for event in pygame.event.get() :
      pass
 
    # Render elements of the game
    WINDOW.fill(BACKGROUND)
    pygame.display.update()
```

# Changing Screen Colour
The background colour of the screen is white is (255, 255, 255). Try following the table and changing the values of the table to see what other colours can be created. 

| BACKGROUND | Colour | 
| ---------- | ------ |
| (255, 255, 255) | White |
| (255, 0, 0) | |
| (0, 255, 0) | |
| (0, 0, 255) | | 
| (0, 0, 0) | | 

*Fill up the table with the respective colours*

```python
import pygame

pygame.init()
 
# Colours
BACKGROUND = (255, 255, 255) ### CHANGE THE COLOUR HERE
 
# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300
 
WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
 
# The main game loop
while True :
    # Get inputs
    for event in pygame.event.get() :
      pass
 
    # Render elements of the game
    WINDOW.fill(BACKGROUND)
    pygame.display.update()
```


# Adding keyboard inputs 
To add keyboard inputs, we need to trigger it through the events. 

```python
import pygame

pygame.init()

r, g, b = 0, 0, 0
 
# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300
 
WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
 
# The main game loop
while True :
    # Get inputs
    for event in pygame.event.get() :
      if event.type == pygame.KEYDOWN:
          if event.key == pygame.K_a:
            r = 255
          if event.key == pygame.K_z:
            r = 0
          if event.key == pygame.K_s:
            g = 255
          if event.key == pygame.K_x:
            g = 0
          if event.key == pygame.K_d:
            b = 255
          if event.key == pygame.K_c:
            b = 0
          

    BACKGROUND = (r, g, b)                
    # Render elements of the game
    WINDOW.fill(BACKGROUND)
    pygame.display.update()
```

Qn: What if we want to only update when there are changes and show the new values of r, g, b? 

We can use boolean to control the state of when to update 
```python
import pygame

pygame.init()

r, g, b = 0, 0, 0
 
# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300
 
WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))

ChangeDetected = False 
 
# The main game loop
while True :
    # Get inputs
    for event in pygame.event.get() :
      if event.type == pygame.KEYDOWN:
        ChangeDetected = True
        if event.key == pygame.K_a:
            r = 255
        if event.key == pygame.K_z:
            r = 0
        if event.key == pygame.K_s:
            g = 255
        if event.key == pygame.K_x:
            g = 0
        if event.key == pygame.K_d:
            b = 255
        if event.key == pygame.K_c:
            b = 0

    if ChangeDetected:
        ChangeDetected = False
        print(f" (r,g,b) = ({r}, {g}, {b})")
        BACKGROUND = (r, g, b)                
        # Render elements of the game
        WINDOW.fill(BACKGROUND)
        pygame.display.update()

```
Qn: So far, we have only achieve switching the color of r, g, b on & off. But we know that colors are a spectrum so we can slowly increment and decrement it over a scale 0 - 255. Let's try to introduce increment. Decrement will be done as a task

```python
import pygame

pygame.init()

r, g, b = 0, 0, 0
 
# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300
 
WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))

ChangeDetected = False 
 
# The main game loop
while True :
    # Get inputs
    for event in pygame.event.get() :
      if event.type == pygame.KEYDOWN:
        ChangeDetected = True
        if event.key == pygame.K_a:
            r += 5
            if r > 255:
                r = 255
        if event.key == pygame.K_z:
            r = 0
        if event.key == pygame.K_s:
            g += 5
            if g > 255:
                g = 255
        if event.key == pygame.K_x:
            g = 0
        if event.key == pygame.K_d:
            b += 5
            if b > 255:
                b = 255
        if event.key == pygame.K_c:
            b = 0

    if ChangeDetected:
        ChangeDetected = False
        print(f" (r,g,b) = ({r}, {g}, {b})")
        BACKGROUND = (r, g, b)                
        # Render elements of the game
        WINDOW.fill(BACKGROUND)
        pygame.display.update()

```

At this point, we have created a basic colour picker.  For the different combination of colors, we can refer to the console for our favourite choice

# Color Picker - Mini Project
* Changing the color of the screen base on the values of r, g, b through the use of keyboard inputs.


All code in this lesson can be found [here](https://github.com/tlcDataScience/pygame-learning/tree/main/Pygame%20build-up/L1)