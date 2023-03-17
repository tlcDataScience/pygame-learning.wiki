# Objective

- Drawing Objects in Pygame
- Animating Drawn Objects in Pygame
- Mini Project - Digital Scoreboard v3 - making better themes with shapes

# Setting up the Pygame Window

Let's begin by running a sample code using Python pygame in the previous lessons. Copy the code below and run it in your Visual Studio Code.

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

To check your understanding of Pygame mechanics, here are some questions

1. How do you define the width & height of Pygame Window?
2. How do you define the color of the Pygame Background?
3. Why do we need a `while True:` within the code?
4. If we want to exit from the Pygame Window by pressing 'Q', how should we modify the code?
5. What are the steps needed if we want to start a pygame project on a new computer?

# Creating Shapes

In this lesson, we will be having an end goal of creating drawings with pygame by introducing how to draw shapes. This tutorial focus more on the basic shapes like rectangle, squares, circles. However, with these shapes and deliberate overlaying of the images, we can create interesting shapes like Trees and Clouds in the images below.

**Example shapes to create**

<img width="396" alt="Screenshot 2022-12-24 at 11 55 45 AM" src="https://user-images.githubusercontent.com/102406967/209425137-66522ca8-a71a-4d8c-902f-1c2e9fb2bf5b.png">

<img width="403" alt="image" src="https://user-images.githubusercontent.com/102406967/209419802-62b2a86e-2be3-410d-83f0-6e0037659495.png">

# Draw Rectangle

The first shape that we will be creating is a rectangle. A rectangle is a shape that is made of 4 sides and are connected at 90 degrees angle. To draw a rectangle in Python we can begin by creating a pygame rectangle object.

The syntax the creating a pygame.Rect is `Rect(left, top, width, height)`
We will pass in the values of the top left corner followed by the width and height.

We can then draw the rectangle by `pygame.draw.rect(WINDOW, RED, rectangle1)`.

`WINDOW` means the window that the rectangle will be drawn.  
`RED` means `(255, 0, 0)` previously defined above.  
`rectangle1` refers rectangle to be drawn.

```python
        rectangle1 = pygame.Rect(10, 30, 50, 70)
        pygame.draw.rect(WINDOW, RED, rectangle1)
```

We can also create other variation of the rectange by changing the position, dimensions & color.

```python
        rectangle1 = pygame.Rect(10, 30, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, RED, rectangle1)

        rectangle2 = pygame.Rect(50, 70, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, BLUE, rectangle2)

        rectangle3 = pygame.Rect(100, 150, 50, 70) # Rect(left, top, width, height)
        pygame.draw.rect(WINDOW, BLUE, rectangle3, 3)
```

Run the following code to see the variations of rectangle.

```python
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

Before we move to the next section, think about how can we use this function to create square?

# Draw Circle & Ellipses

The syntax the creating a pygame.Rect is `Rect(left, top, width, height)`
We will pass in the values of the top left corner followed by the width and height.

We can then draw the circle by `pygame.draw.circle(WINDOW, BLUE, (50,70), 10)`. For c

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

# Review Questions 

Question 1:
Which Pygame function can be used to manage moving objects in Pygame?  
a) pygame.animate()  
b) pygame.move()  
c) pygame.sprite()  
d) pygame.draw()  

<details>
<summary>Answer</summary>
Answer: b) pygame.move()
</details>

---

Question 2:
What is collision detection in Pygame?  
a) Checking whether two objects have collided  
b) Determining the movement speed of an object  
c) Creating an image in Pygame  
d) Creating animation in Pygame  

<details>
<summary>Answer</summary>
Answer: a) Checking whether two objects have collided
</details>

---

Question 3:
Which Pygame module is used for displaying and managing images?  
a) pygame.image  
b) pygame.sprite  
c) pygame.display  
d) pygame.draw  

<details>
<summary>Answer</summary>
Answer: a) pygame.image
</details>

---

Question 4:
What is an animation in Pygame?  
a) A still image displayed on the screen  
b) A series of still images displayed in a sequence  
c) A moving image on the screen  
d) A sound effect played in the game  

<details>
<summary>Answer</summary>
Answer: b) A series of still images displayed in a sequence
</details>

---

Question 5:
How can you create animation in Pygame?  
a) By creating a single still image and displaying it repeatedly  
b) By using Pygame's built-in animation function  
c) By creating a series of still images and displaying them in a sequence  
d) By using Pygame's built-in collision detection function  

<details>
<summary>Answer</summary>
Answer: c) By creating a series of still images and displaying them in a sequence
</details>
