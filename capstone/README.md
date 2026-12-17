# cos470-dblanchard - Plinko Clearing

A mix between plinko and something like "Peggle", where you drop a ball into a
board and clear pegs until there are none left to win. 

A rendered 3D plinko board with a textured ball you can aim & drop to clear pegs. 
Pegs change color when colliding with the ball and disappear when the ball resets, 
you 'win' when every peg is cleared. 

I predominantly relied on weeks 9, 11, and 12 for my implementation. 
I utilized the texture logic and UV attribute from week 9,
fragment shaders, point light, and Blinn-Phong specular from week 11, 
and the deltatime logic, key logic, 3D mesh, MVP, and depth testing from week 12. 

Outside of the course concepts, I implemented a sphere mesh, collision physics & detection. 

You can move the ball at the top with the right and left arrow keys,
and drop it into the pegs with spacebar. 

If I had more time to work on this, I'd want to implement an
actual win/lose condition, a way to restart the scene, and
UI elements for the game. Maybe a better 'board' for clearing
pegs, as a plinko layout isn't the best game experience. 