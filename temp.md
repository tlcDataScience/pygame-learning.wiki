```html
<!DOCTYPE html>
<html>
    <head>
        <title>Charles Fung Portfolio</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
        <style>
             /* Basic styling for the card */
            .card {
                width: 80%;
                border: 1px solid #ccc;
                border-radius: 8px;
                overflow: hidden;
                margin: auto;
                box-shadow:10px 10px 30px -20px;
                /* box-shadow: 0 4px 8px rgba(0, 0, 0, 0.1); */
                
            }

            /* Styling for the card header */
            .card-header {
                background-color: #0b390b; /*#f1f1f1;*/
                color: #ffffff;
                padding: 10px;
                text-align: center;
                font-weight: bold;
                font-size: 32px;
            }

            /* Styling for the card content */
            .card-content {
                padding: 30px;
            }
            
            /* Code */
            pre {
                background-color: #f4f4f4;
                padding: 10px;
                border-radius: 5px;
                overflow-x: auto;
                white-space: pre-wrap;
            }

            code {
                font-size: 14px;
            }

            /* Image */
            img {
                width: 50%;
                margin: auto;
            }

            .center-wrapper {
                text-align: center;
            }

            .center-wrapper img {
                display: block;
                margin: auto;
            }
        </style>
    </head>
    <body>
        <header>
            <h1>Charles Fung</h1>
        </header>
    
        <main>
            <section id="Myself">
                <h1>Bio</h1>
                <div class="card">
                    <div class="card-header"></div>
                    <div class="card-content">
                        <div class="center-wrapper"><img src="" alt="Description of the image"></div>
                        <p>Hey there! I'm diving into the world of Python programming, and I couldn't be more excited! As a student eager to learn and explore the realm of coding, I've chosen Python as my starting point. It's known for its simplicity, readability, and versatility, making it a fantastic language for someone like me who's just beginning this journey.</p>
                    </div>
                </div>
                <br/>
                
            </section>

            <section id="Projects Done">

            <h1>Projects Done</h1>

            <div class="card">
                <div class="card-header">Project 1 - Miner-haven</div>
                <div class="card-content">
                    <h1>Description:</h1>
                    <p>It is a game that is made using words and symbols using python. It is about mining for items in the ground and I try to add a bit of detail by drawing with symbols and numbers. It uses the random library for the item drop rates.</p>
                    <h1>Code:</h1>
                    <iframe src="https://replit.com/@his91/Miner-haven?embed=true" width="100%" height="500"></iframe>
                </div>
            </div>
            <br/>

            <div class="card">
                <div class="card-header">Project 2 - Dice Stats</div>
                <div class="card-content">
                    <h1>Description:</h1>
                    <p>This is written using the random library, this code allows you to either roll 1 or 2 dice a hundred times and take the give the results it also shows the number which is rolled the most, the min number, the mean and the median.</p>
                    <h1>Code:</h1>
                    <iframe src="https://replit.com/@his91/DiceStats?embed=true" width="100%" height="500"></iframe>
                </div>
            </div>
            <br/>

            <div class="card">
                <div class="card-header">Project 3 - TicTacToe</div>
                <div class="card-content">
                    <h1>Description:</h1>
                    <p>This game has a single player and a multiplayer, for the single player the player is playing against a bot which randomly picks a space on the tic tac toe board that is not taken up. Meanwhile the multiplayer one is just a pass and play.</p>
                    <h1>Code:</h1>
                    <iframe src="https://replit.com/@his91/tic-tac-toe?embed=true" width="100%" height="500"></iframe>
                </div>
            </div>
            <br/>

            <div class="card">
                <div class="card-header">
                    Project 4 - "Team Performance Analysis Dashboard"
                </div>
                <div class="card-content">
                    <h1>Commentary / Analysis:</h1>
                    <p>Code uses Matplotlib to create a bar plot comparing the hours played by players in two different teams (A and B). The x-axis represents the players, the y-axis represents the hours played, and there are two sets of bars for each player, one for each team. The legend distinguishes between the two teams.</p>
                    <div class="center-wrapper"><img src="https://github.com/tlcDataScience/tlcDataScience.github.io/blob/main/dataset/Team-Performance-Analysis-Dashboard/Team%20Performance%20Analysis%20Dashboard.png?raw=true"></div>
                    <h1>Code:</h1>
            
                    <pre>
<code># Importing necessary libraries
import matplotlib.pyplot as plt
import pandas as pd
import numpy as np

# Defining data for player stream A and B
playerstreamA = [
    {'name':'player1a','hours':15},
    {'name':'player2a','hours':45},
    {'name':'player3a','hours':32}
]

playerstreamB = [
    {'name':'player1b','hours':115},
    {'name':'player2b','hours':145},
    {'name':'player3b','hours':132}
]

# Creating DataFrames for player streams A and B using pandas
df_playerstreamA = pd.DataFrame(playerstreamA)
df_playerstreamB = pd.DataFrame(playerstreamB)

# Displaying the DataFrames
df_playerstreamA
df_playerstreamB

# Creating an array of evenly spaced values for the x-axis based on the length of player stream A
x = np.arange(len(df_playerstreamA))

# Creating a subplot with one plot (fig1) and one set of axes (ax1)
fig1, ax1 = plt.subplots(1, 1)

# Creating bar plots for player streams A and B on the same axes
# Bars for team A are positioned slightly to the left (shifted by -0.2) and have a width of 0.4
ax1.bar(x - 0.2, df_playerstreamA.hours, width=0.4, align='edge', label='TeamA')

# Bars for team B are positioned slightly to the right (shifted by 0.2) and have a width of 0.2
ax1.bar(x + 0.2, df_playerstreamB.hours, width=0.2, align='edge', label='teamB')

# Adding labels and title to the plot
ax1.set_xlabel('X-axis')
ax1.set_ylabel('Y-axis')
ax1.set_title('Random Sample')

# Setting x-axis ticks with player names
plt.xticks(x, df_playerstreamA.name)

# Adding a legend to the plot
plt.legend()

# Displaying the plot
plt.show()</code>
                    </pre>
            </div>
        </div>

            <br/>
            <div class="card">
                <div class="card-header">
                    Project {} - {Lesson}
                </div>
                <div class="card-content">
                    <h1>Commentary / Analysis:</h1>
                    <p>{Description}</p>
                    <div class="center-wrapper"><img src="" alt="Description of the image"></div>
                    <h1>Code:</h1>
                    <pre><code>Write Code Here</code></pre>
                </div>
            </div>

            <br/>
            <div class="card">
                <div class="card-header">
                    Project {} - {Lesson}
                </div>
                <div class="card-content">
                    <h1>Commentary / Analysis:</h1>
                    <p>{Description}</p>
                    <div class="center-wrapper"><img src="" alt="Description of the image"></div>
                    <h1>Code:</h1>
                    <pre><code>Write Code Here</code></pre>
                </div>
            </div>

            <br/>
            <div class="card">
                <div class="card-header">
                    Project {} - {Lesson}
                </div>
                <div class="card-content">
                    <h1>Commentary / Analysis:</h1>
                    <p>{Description}</p>
                    <div class="center-wrapper"><img src="" alt="Description of the image"></div>
                    <h1>Code:</h1>
                    <pre><code>Write Code Here</code></pre>
                </div>
            </div>

            <br/>
            <div class="card">
                <div class="card-header">
                    Project {} - {Lesson}
                </div>
                <div class="card-content">
                    <h1>Commentary / Analysis:</h1>
                    <p>{Description}</p>
                    <div class="center-wrapper"><img src="" alt="Description of the image"></div>
                    <h1>Code:</h1>
                    <pre><code>Write Code Here</code></pre>
                </div>
            </div>

            <br/>
            <div class="card">
                <div class="card-header">Project {} - Pygame</div>
                <div class="card-content">
                    <h1>Description:</h1>
                    <p>Body</p>
                </div>
                <div class="card-content">
                    <h1>Code:</h1>
                    <iframe src="https://replit.com/@his91/Pygame?embed=true" width="100%" height="500"></iframe>
                </div>
            </div>
            <br/>

        </main>
    </body>
```