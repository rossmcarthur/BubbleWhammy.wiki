Welcome to the BubbleWhammy wiki!

## MVP:
* Start, pause and reset buttons.
* Game board which has a hexagonal grid of multi-colored bubbles in the top half.
* Pointer/lever that the user will control to aim a single bubble to shoot onto the grid. (Possible visual aimer for an easy-mode feature)
* Controls and rules/timer on one side.
* High score on the other side.

## Technologies and Architecture
* Javascript, Canvas, HTML 5

board.js: handles all logic involved in the creation and population of the board and bubbles required to start the game, and which will evolve and re-render to the DOM as progress is made in the game.

pointer.js: handles everything involved in the pointer/controller that the user will use the shoot bubbles onto the board.

game.js: handles most of the game, score, and time logic required to play.

## Wireframes:
Bubble Whammy will consist of a single screen with game board, game controls, and nav links to the Github, my LinkedIn, and the About modal. Game controls will include Start, Pause, and Reset buttons as well as a pointer/lever to aim the outgoing bubbles and display the current and upcoming bubble colors. On the left, a high-score table will be displayed. On the right, the controls will be displayed. 

See link for visual wireframe.

## Implementation Timeline:
### Day 1:
Setup necessary node modules including getting webpack up and running with the app. Create the basic entry files. Spend a good amount of time familiarizing myself with Canvas and how it will be integrated into my project.

### Day 2:
Spent familiarizing myself with the necessary game logic and how it will all come together. Most of the time will be dedicated to creating the board populated with a randomized hexagonal grid of multicolored bubbles. Begin creating the logic involved in the board's movement towards the bottom of the page.

### Day 3: 
Create the pointer/lever and accompanying logic including the mouse controller, and finish up all game logic concerning bubbles coming off of the board, scores and scoreboards, time settings etc. 

### Day 4:
Tie up all loose ends required to make the game fully functional and add styling (possibly music/mute).