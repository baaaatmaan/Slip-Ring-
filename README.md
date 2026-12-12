# Slip-Ring-
 Local multiplayer shooter created using HTML, CSS, and JavaScript. Two players use the same keyboard to shoot at each other on an 800 x 500 canvas until one runs out of health points.

 Open the game in a browser. And just paly it.

 Actions                 Players 1                 Player 2 
Move up                    W                        ↑  ( Arrow up )
Move down                  S                         ↓  ( Arrow down )
Shoot                    Space                      Enter 
Restart                       R ( after the win )


- At the start of the game, each player has **5 HP** (indicated by colored bars in the top corners).
- The movement of players is vertical; each one remains on their respective sides of the screen.
- Firing launches a bullet horizontally across the arena. If the bullet touches the opponent, 1 HP is deducted, and the bullet vanishes.
- Shots have a brief cooldown period (20 frames, roughly a third of a second at 60 FPS). This prevents the player from firing continuously.
- Any bullet that exits the screen is destroyed. There is no bullet-to-bullet collision, and it’s impossible to shoot yourself.
- The player whose HP drops to 0 loses the game. The overlay displays either “p1 wins” or “p2 wins”. Hit the `R` key to restart the game.