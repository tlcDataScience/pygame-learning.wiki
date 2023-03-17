# Pygame with dynamic bouncing:

## Description

Create a game where the player controls a ball that bounces around the screen. The ball should bounce off the edges of the screen and any obstacles that are placed in its path.

The player can control the direction of the ball by using the arrow keys or WASD keys. The ball should also be affected by gravity, so it gradually loses height as it bounces around the screen.

To make the game more challenging, you can add obstacles that the ball needs to avoid or collect to gain points. The obstacles can be placed randomly on the screen and have different shapes and sizes.

To add dynamic bouncing, you can adjust the bounce of the ball based on the angle and velocity at which it hits a surface. For example, if the ball hits an obstacle at a shallow angle, it should bounce off with a lower velocity than if it hits the obstacle head-on. Additionally, you can add a variable to control the elasticity of the ball, so it bounces differently depending on the surface it hits.

Overall, this game would provide a fun and interactive way to practice Pygame's drawing and animation capabilities, while also introducing some basic physics concepts.

## Code

https://replit.com/@tlcDataScience/DynamicBounce#main.py

This code creates a screen with 10 randomly sized and colored bouncing objects that move randomly around the screen and bounce off the walls. The objects update their position and velocity every frame and are drawn to the screen using Pygame's draw.circle() method. The game loop runs at a frame rate of 60 frames per second, and the clock.tick(60) call at the end of the loop ensures that the game runs smoothly.

## Concepts

In the dynamic bounce Pygame code, the following concepts are used:

Initializing Pygame
- Creating a window with Pygame's display module
- Creating a game loop with Pygame's event module
- Drawing shapes with Pygame's draw module
- Using Pygame's clock module to regulate the game's frame rate
- Detecting collision between two shapes
- Changing the direction of a moving shape upon collision

## Questions
  
What is the purpose of the velocity variable in the code?  
a) To determine the size of the ball  
b) To determine the speed and direction of the ball  
c) To determine the color of the ball  
d) To determine the position of the ball  
Answer: b) To determine the speed and direction of the ball  

What happens when the ball collides with a wall?  
a) The ball disappears  
b) The ball changes color  
c) The ball bounces back in the opposite direction  
d) The ball stops moving  
Answer: c) The ball bounces back in the opposite direction  

Which function is used to update the display in the game loop?  
a) pygame.display.set_mode()  
b) pygame.display.update()  
c) pygame.display.flip()  
d) pygame.display.get_surface()  
Answer: c) pygame.display.flip()  

What is the purpose of the pygame.time.Clock() function?  
a) To set the frame rate of the game  
b) To set the font of the text displayed in the game  
c) To set the color of the background  
d) To set the position of the ball  
Answer: a) To set the frame rate of the game  

What happens when the user clicks the close button on the window?  
a) The game stops running  
b) The ball disappears  
c) The background color changes  
d) The window size changes  
Answer: a) The game stops running  