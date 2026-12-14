# Slip-Ring-
I have created a small shooter for two players using HTML, CSS, and JavaScript. Take a friend, play the game in your web browser and use a common keyboard. The playing area is 800 × 500 and the one who scores five hits first wins.


Controls Action   Player 1    Player 2
Move up              W           ↑
Move down            S           ↓
Shoot              Space       Enter
Restart             R            R



 Game mechanics
 - Both of you begin with 5 HP. The colored barse tpcorners will indicate how many HPs you have left.
 - You can only movally and will stay on your sides.
 - The bullets will fly horizontally across the screen. In case if one hits the opponent, he/she loses 1 HP and the bullet is destroyed.
 - There is 20 frames cooldown for shooting (approximately ⅓ of a second at 60 FPS).
 - Missed shots are destroyed after leaving the screen. The bullets go through each other and you cannot shoot yourself.
 - In case if anyone reaches 0 HP, the game displays "p1 wins" or "p2 wins". Press R to rstart the game.