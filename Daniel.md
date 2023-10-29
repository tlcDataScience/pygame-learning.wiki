```python
import pygame
import random

class Screen:
    def __init__(self, width, height):
        self.width = width
        self.height = height
        self.surface = pygame.Surface((width, height))
        self.surface.fill((255, 255, 255))

    def render(self, screen):
        screen.blit(self.surface, (0, 0))

class Game:
    def __init__(self):
        # Initialize Pygame
        pygame.init()

        # Set up the game window
        self.width, self.height = 800, 400
        self.window = pygame.display.set_mode((self.width, self.height))
        pygame.display.set_caption("Blocks")

        # Set up colors
        self.WHITE = (255, 255, 255)
        self.AVATAR = (0, 0, 0) # AVATAR COLOR
        self.ENEMY = (255, 0, 0) # ENEMY COLOR
        self.FRIENDLY = (0, 255, 0) # FRIENDLY COLOR

        # Set up the player
        self.player_width, self.player_height = 50, 50
        self.player_x = 50
        self.player_y = self.height - self.player_height
        self.player_vel_x = 0
        self.player_vel_y = 0

        # Set up the objects
        self.object_width, self.object_height = 50, 50
        self.object_x = self.width
        self.object_y = self.height - self.object_height
        self.object_color = self.ENEMY

        # Set up game variables
        self.score = 0
        self.is_jumping = False

        # Load game fonts
        self.font = pygame.font.Font(None, 36)

        self.clock = pygame.time.Clock()

    def run(self):
        running = True
        while running:
            for event in pygame.event.get():
                if event.type == pygame.QUIT:
                    running = False

                if event.type == pygame.KEYDOWN:
                    if event.key == pygame.K_SPACE and not self.is_jumping:
                        self.player_vel_y = -15  # Increase jump height
                        self.is_jumping = True

                    if event.key == pygame.K_LEFT:
                        self.player_vel_x = -5  # Move Left

                    if event.key == pygame.K_RIGHT:
                        self.player_vel_x = 5  # Move Right
                
                else:
                    self.move_x = False
                        

            self.update_player()
            self.update_object()
            self.check_collision()
            self.check_pass()
            self.render()

            self.clock.tick(60)

        pygame.quit()

    def update_player(self):
        # Update player position
        self.player_y += self.player_vel_y
        self.player_vel_y += 1  # Apply gravity

        self.player_x += self.player_vel_x

        if self.player_vel_x > 0:
            self.player_vel_x -= 0.1
        if self.player_vel_x < 0:
            self.player_vel_x += 0.1

        # Check for collision with the ground
        if self.player_y >= self.height - self.player_height:
            self.player_y = self.height - self.player_height
            self.player_vel_y = 0
            self.is_jumping = False

    def update_object(self):
        # Update object position
        self.object_x -= 5

    def check_collision(self):
        # Check for collision with the object
        if self.player_x + self.player_width > self.object_x and self.player_x < self.object_x + self.object_width \
                and self.player_y + self.player_height > self.object_y:
            if self.object_color == self.ENEMY:
                self.game_over()
            elif self.object_color == self.FRIENDLY:
                self.score += 1
                self.object_x = self.width
                self.object_y = self.height - self.object_height
                self.object_color = self.ENEMY if random.random() < 0.5 else self.FRIENDLY

    def check_pass(self):
        # Check if the object has passed the player
        if self.object_x + self.object_width < 0:
            self.object_x = self.width
            self.object_y = self.height - self.object_height
            self.object_color = self.ENEMY if random.random() < 0.5 else self.FRIENDLY

    def render(self):
        # Clear the screen
        self.window.fill(self.WHITE)

        # Draw the player
        pygame.draw.rect(self.window, self.AVATAR, (self.player_x, self.player_y, self.player_width, self.player_height))

        # Draw the object
        pygame.draw.rect(self.window, self.object_color, (self.object_x, self.object_y, self.object_width, self.object_height))

        # Display the score
        score_text = self.font.render("Score: " + str(self.score), True, self.AVATAR)
        self.window.blit(score_text, (10, 10))

        # Update the display
        pygame.display.update()

    def game_over(self):
        pygame.quit()

game = Game()
game.run()
```


Title: Blocky

Description:

Blocky is a simple yet addictive game where players control a blocky character and aim to avoid obstacles while collecting points. The game features a clean and minimalist design, with vibrant colors that provide a visually appealing experience.

Gameplay:

Controls: Players can control the blocky character using the left and right arrow keys for horizontal movement. The spacebar allows the character to jump, providing a crucial mechanic for navigating obstacles.
Objective: The objective of the game is to collect as many points as possible by avoiding red obstacles and colliding with green ones.

Scoring: Players earn points each time they successfully pass a green obstacle. The score is displayed at the top left corner of the screen.

Obstacles: Obstacles come in two colors: red and green. Red obstacles must be avoided, as colliding with them will end the game. Green obstacles, on the other hand, provide points upon successful passage.

Movement: The blocky character moves horizontally at a constant speed. Jumping is the only way to navigate vertically, and players must time their jumps carefully to clear obstacles.

Difficulty: As the game progresses, the speed and frequency of obstacles increase, adding an element of challenge and excitement.
Game Over:

The game ends when the blocky character collides with a red obstacle. At this point, the player can choose to restart the game.

Features:

Scorekeeping: The game keeps track of the player's score, providing an incentive for replayability and competition.
Dynamic Obstacle Generation: Obstacles are generated dynamically, ensuring a different experience in each playthrough.
Smooth Animation: The game features smooth animations and responsive controls, enhancing the overall gameplay experience.

Clean UI: The user interface is minimalistic, displaying only essential information such as the score.
Target Audience:

Blocky is suitable for players of all ages who enjoy casual and challenging arcade-style games. Its simple controls and engaging gameplay make it accessible to both beginners and experienced gamers.