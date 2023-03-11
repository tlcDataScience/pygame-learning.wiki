# Replit - Online IDE
## Create an account
- https://replit.com/

## Create a new replit
- Create new replit
- Use a pygame template 

# Local Setup
## Setting up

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
import pygame

pygame.init()
screen = pygame.display.set_mode((400, 300))
running = True

while running:
    for event in pygame.event.get():
        if event.type == pygame.QUIT:
            running = False
    
    screen.fill((255, 255, 255))
    font = pygame.font.Font(None, 36)
    text = font.render("Hello, World!", 1, (0, 0, 0))
    screen.blit(text, (100, 150))
    pygame.display.update()

pygame.quit()
```