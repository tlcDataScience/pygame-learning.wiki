```python
import pygame


pygame.init()

# Colours
BACKGROUND = (255, 255, 255)

# Game Setup
WINDOW_WIDTH = 400
WINDOW_HEIGHT = 300

WINDOW = pygame.display.set_mode((WINDOW_WIDTH, WINDOW_HEIGHT))

def welcome_screen():
  global WINDOW
  global BACKGROUND
  WINDOW.fill(BACKGROUND)
  
  font = pygame.font.Font('freesansbold.ttf', 32)
  label = "WELCOME"
  TextLabel = font.render(str(label), True, (0,0,0), (255,255,255))
  TextRect = TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))
  WINDOW.blit(TextLabel, TextRect)

  
  pygame.display.update()

def menu_screen():
  # Code for displaying the menu screen goes here
  global WINDOW
  global BACKGROUND
  WINDOW.fill(BACKGROUND)
  
  font = pygame.font.Font('freesansbold.ttf', 20)
  label = "GAME OVER! X_X"
  TextLabel = font.render(str(label), True, (0,0,0), (255,255,255))
  TextRect = TextLabel.get_rect(center=(WINDOW_WIDTH//2, WINDOW_HEIGHT//2))

  font2 = pygame.font.Font('freesansbold.ttf', 15)
  label2 = "High Score"
  TextLabel2 = font2.render(str(label2), True, (0,0,0), (255,255,255))
  TextRect2 = TextLabel.get_rect(center=(WINDOW_WIDTH-10, 20))

  font3 = pygame.font.Font('freesansbold.ttf', 15)
  label3 = "Score"
  TextLabel3 = font3.render(str(label3), True, (0,0,0), (255,255,255))
  TextRect3 = TextLabel.get_rect(center=(WINDOW_WIDTH-10, 20+20))


  for t1, t2 in [(TextLabel, TextRect), (TextLabel2, TextRect2),(TextLabel3, TextRect3) ]:
    WINDOW.blit(t1, t2)
  pygame.display.update()

def game_screen():
  # Code for displaying the game screen goes here
  pass

def game_over_screen():
  # Code for displaying the game over screen goes here
  pass

current_screen = 'menu'

# The main game loop
while True :
    # Get inputs
  for event in pygame.event.get() :
    if event.type == pygame.KEYDOWN:
      if event.key == pygame.K_a:
        current_screen = 'welcome'
      if event.key == pygame.K_s:
        current_screen = 'menu'
      if event.key == pygame.K_d:
        current_screen = 'game'
      if event.key == pygame.K_f:
        current_screen = 'game_over'

      print(current_screen)
        
  # Render elements of the game
  if current_screen == "menu":
    menu_screen()
  elif current_screen == "game":
    game_screen()
  elif current_screen == "game_over":
    game_over_screen()
  elif current_screen == 'welcome':
    welcome_screen()
  
```
