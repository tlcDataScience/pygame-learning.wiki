# Objective

- Understanding screens
- Creating Text Objects in Pygame
  -- Different sizes
  -- Different fonts
  -- Different Position
- Mini Project - Color picker v2

# Setting up the Pygame Window

Let's recap by running a sample code using Python pygame in the previous lesson. Copy the code below and run it in your Visual Studio Code. Explain the code below with your instructor.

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

# Setting up the Pygame with a text object

In the previous lesson, we have learnt about what is Pygame and even created a simple color picker with keyboard controls. Let's now learn to insert text.

To insert text onto the screen, we will create a class that loads the screen with the text. In the code below, we have created a class `Screen` that will render a text in the middle of the screen.

`self.font = pygame.font.Font('freesansbold.ttf', 32)` loads the type of font used & the size of the font

`self.label = "TEXT"` loads the string value of the text

`self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))` renders the text based on the string value, color of font & color of background of font

`self.TextRect = self.TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))` positions the textbox in the middle of the screen

```python
class Screen:
    def __init__(self) :
        self.font = pygame.font.Font('freesansbold.ttf', 32)
        self.label = "TEXT"
        self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
        self.TextRect = self.TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))   # Change position
```

An additional feature has also been added in this code to easily exit the program since there is a lot of navigation between the code and pygame.

```python
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False
```

This is the sample code.

```python
import pygame

# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300


class Screen:
    def __init__(self) :
        self.font = pygame.font.Font('freesansbold.ttf', 32)
        self.label = "TEXT"
        self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
        self.TextRect = self.TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))   # Change position

# The main game loop

def main():

    clock = pygame.time.Clock()
    pygame.init()
    WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
    BACKGROUND = (255, 255, 255)

    run = True

    while run :
        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False

        test_screen = Screen()
        WINDOW.blit(test_screen.TextLabel, test_screen.TextRect)

        pygame.display.update()
        clock.tick(60)

if __name__ == "__main__":
    main()
```

To formally explain what we have created in the sample code is using Object Oriented Programming, we have created a class for the screen. Within the screen class, we are able create a screen object that will load the text onto the window

```python

class Screen:
    def __init__(self) :
        self.font = pygame.font.Font('freesansbold.ttf', 32)
        self.label = "TEXT"
        self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
        self.TextRect = self.TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))

```

Firstly, to define a new class, we will use `class` as the keyword along with the class name. We will next initialise the class value upon creation `def __init__(self):` which is essentially the attributes of the class. With that you will have

```python
class Screen:
    def __init__(self) :
        pass
```

To assign attributes belonging to class, we will include the `self.` in front of the variable name. `self.font` means that font variable will belong to the class.

Let's look at the line by line what is being done

1. Using pygame module, we will use the default font 'freesansbold.ttf'. 32 is the size of the font. The bigger the value, the bigger the size of the text

```python
self.font = pygame.font.Font('freesansbold.ttf', 32)
```

2. We can next store the data for the text within a label variable for easier manipulation

```python
self.label = "TEXT"
```

3. Now, we can render the text, with the color and fill. It is to draw text on a new Surface.
   **render(text, antialias, color, background=None)**

```python
self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
```

4. Lastly, we need to bound the textbox so that we can indicate the position of the textbox within the window

```python
self.TextRect = self.TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))
```

At this point, we have only created the class Screen. We have yet to use it within the main loop. This is where we will need to load it onto the surface.

pygame.Surface.blit -> draw one image onto another

```python
        test_screen = Screen()
        WINDOW.blit(test_screen.TextLabel, test_screen.TextRect)

        pygame.display.update()
        clock.tick(60)
```

# Changing the position of the text

Let's modify the screen class to shift the text. Currently if you run the sample code above, it will be in the middle of the screen. This is because we used relative positioning where we took the middle of the width & height.

```python
self.TextRect = self.TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))
```

We made a change for the center to

```python
self.TextRect = self.TextLabel.get_rect(center=(WINDOW_WIDTH//3, WINDOW_HEIGHT//3))
```

What will you expect?

Try adjusting the values of the `center =(width, height)` to see how you can shift the text around the screen. Maybe try shifting it to the bottom right? Or top right?

# Shifting it dynamically

We can bring back the keyboard inputs from the previous lesson to adjust the text using WSAD where W - Up, S - Down, A - Left, D - Right.
Essentially what we are trying to do is to shift the position values and create a new screen to load. This gives the visual representation of the object moving.

```python
# Controlling positions

import pygame

# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300


class Screen:
    def __init__(self, w, h) :
        self.font = pygame.font.Font('freesansbold.ttf', 32)
        self.label = "TEXT"
        self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
        self.TextRect = self.TextLabel.get_rect(center=(w, h))   # Change position

# The main game loop

def main():

    clock = pygame.time.Clock()
    pygame.init()
    WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
    BACKGROUND = (255, 255, 255)

    run = True

    w, h = WINDOW_WIDTH//2, WINDOW_HEIGHT//2

    while run :
        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False
                if event.key == pygame.K_a:
                    w = w - 10
                if event.key == pygame.K_d:
                    w = w + 10
                if event.key == pygame.K_w:
                    h = h - 10
                if event.key == pygame.K_s:
                    h = h + 10

        test_screen = Screen(w, h)
        WINDOW.blit(test_screen.TextLabel, test_screen.TextRect)

        pygame.display.update()
        clock.tick(60)

if __name__ == "__main__":
    main()
```

Did you find a bug with the dynamic shifting of text? Well, if you try to move the text off the screen, its possible. Maybe that isn't such a good idea. Can we fix it such that we can always have the full text within the screen? Yes, by adding border

# Adding borders to dynamic shifting

We will restrict the amount that can be updated. This will provide a nice buffer between the edges and the text. Like a buffer.

```python
# Controlling positions

import pygame

# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300


class Screen:
    def __init__(self, w, h) :
        self.font = pygame.font.Font('freesansbold.ttf', 32)
        self.label = "TEXT"
        self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
        self.TextRect = self.TextLabel.get_rect(center=(w, h))   # Change position

# The main game loop

def main():

    clock = pygame.time.Clock()
    pygame.init()
    WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))
    BACKGROUND = (255, 255, 255)

    run = True

    w, h = WINDOW_WIDTH//2, WINDOW_HEIGHT//2

    while run :
        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False
                if event.key == pygame.K_a:
                    w = w - 10
                if event.key == pygame.K_d:
                    w = w + 10
                if event.key == pygame.K_w:
                    h = h - 10
                if event.key == pygame.K_s:
                    h = h + 10




        test_screen = Screen(w, h)
        WINDOW.blit(test_screen.TextLabel, test_screen.TextRect)

        #pygame.display.update()
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()
```

Let's challenge ourselves using what we have learnt with our mastery of python. We will change the text to 'O' and request for more functionality. Here's a sample code.

```python
# Controlling positions

import pygame

# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300


class Screen:
    def __init__(self, w, h) :
        self.font = pygame.font.Font('freesansbold.ttf', 32)
        self.label = "O"
        self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
        self.TextRect = self.TextLabel.get_rect(center=(w, h))   # Change position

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

                if event.key == pygame.K_a:
                    if w > PADDING:
                        w = w - 10
                if event.key == pygame.K_d:
                    if w < WINDOW_WIDTH-PADDING:
                        w = w + 10
                if event.key == pygame.K_w:
                    if h > PADDING:
                        h = h - 10
                if event.key == pygame.K_s:
                    if h < WINDOW_HEIGHT-PADDING:
                        h = h + 10




        test_screen = Screen(w, h)
        WINDOW.blit(test_screen.TextLabel, test_screen.TextRect)

        #pygame.display.update()
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()
```

Now, its your turn to add the functionality. Here's the user requirements

1. As a user, I want to know the location of my text within the screen
   -- Help me add in a way to see my w & h whenever I move my text
2. As a user, I want to change my background color while still able to move my text
   -- Everything should change together
3. As a user, I want to be able to change my text mid-way if I don't like it
   -- Could I cycle through the alphabets instead of O

# Color Picker v2 - Mini Project

Great job! Let's make some improvements to our color picker.
Our color picker can change the colors along a gradient. Instead of looking at the console, can we display the r,g,b on the screen itself? Even better, I can move the r,g,b values around the screen. In a nutshell, I want the best of both worlds

Sample Code

```python
# Controlling positions

import pygame

# Game Setup
WINDOW_WIDTH = 300
WINDOW_HEIGHT = 300


class Screen:
    def __init__(self, text, w, h, c) :
        self.font = pygame.font.Font('freesansbold.ttf', 25)
        self.label = text
        self.TextLabel = self.font.render(str(self.label), True, (0,0,0), (255,255,255))
        self.TextRect = self.TextLabel.get_rect(center=(w, h))   # Change position

# The main game loop

def main():
    w, h = WINDOW_WIDTH//2, WINDOW_HEIGHT//2
    r,g,b = 0, 0, 0

    clock = pygame.time.Clock()
    pygame.init()
    WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))

    PADDING = 50

    run = True

    while run :
        BACKGROUND = (r,g,b)
        WINDOW.fill(BACKGROUND)
        # Get inputs
        for event in pygame.event.get() :
            if event.type == pygame.KEYDOWN:
                if event.key == pygame.K_q:
                    run = False

                if event.key == pygame.K_a:
                    if w > PADDING:
                        w = w - 10
                if event.key == pygame.K_d:
                    if w < WINDOW_WIDTH-PADDING:
                        w = w + 10
                if event.key == pygame.K_w:
                    if h > PADDING:
                        h = h - 10
                if event.key == pygame.K_s:
                    if h < WINDOW_HEIGHT-PADDING:
                        h = h + 10

                ##
                if event.key == pygame.K_u:
                    r += 5
                    if r > 255:
                        r = 255
                if event.key == pygame.K_j:
                    r -= 5
                    if r < 0:
                        r = 0
                if event.key == pygame.K_i:
                    g += 5
                    if g > 255:
                        g = 255
                if event.key == pygame.K_k:
                    g -= 5
                    if g < 0:
                        g = 0
                if event.key == pygame.K_o:
                    b += 5
                    if b > 255:
                        b = 255
                if event.key == pygame.K_l:
                    b -= 5
                    if b < 0:
                       b = 0



        text = f"({r}, {g}, {b})"
        test_screen = Screen(text, w, h, (r,b,g))
        WINDOW.blit(test_screen.TextLabel, test_screen.TextRect)

        #pygame.display.update()
        pygame.display.flip()
        clock.tick(60)

if __name__ == "__main__":
    main()

```
