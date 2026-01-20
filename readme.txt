Pacman Algorithm

Game Board:
We will use the map from the previous assignment to create a board with a width of 23 and a height of 21 (as shown in the diagram).
The map will be used to display the game board.
The map will be loaded using the loadMap function from the previous assignment, using a txt file.

Numbers:
0 – represents empty space (black empty tiles)
1 – represents wall blocks
20 – represents the player; the right digit represents the direction the player is facing
(0 – right, 1 – down, 2 – left, 3 – up)
3 – represents a pink dot that needs to be eaten
4 – represents a green dot that needs to be eaten
50 – represents a ghost; the right digit represents the ghost’s color
(0 – red, 1 – pink, 2 – blue, 3 – yellow)
60 – represents a small ghost (after eating a green dot); the right digit represents the ghost’s color
(0 – red, 1 – pink, 2 – blue, 3 – yellow)

Each time, our GUI (which uses StdDraw) will draw the game map according to the data stored in the map.
The GUI will interpret the numbers and convert them into the appropriate visual elements.

Objects:

Superclass – Figure
Represents a character on the board.

Attributes:
int number – the number that appears on the map
Index2D location – the position of the character on the map
boolean isAlive – indicates whether the character is alive or dead

Methods:
Constructor
Getters and setters (methods that return or update each attribute)

Index2D[] validMovePoints(Map map)
A method that receives the current map and returns all positions the character can move to at that moment,
i.e., all adjacent pixels that are not blocked.

PlayerFigure class
Inherits from Figure
Represents the player character.

Additional attributes:
int direction – the direction the player is facing
0 represents right, continuing clockwise up to 3.

Methods:
Constructor – receives no parameters.
Initializes the player at the starting position, sets the initial direction to right,
initializes the number shown on the map according to the definition,
and sets the player to be alive.

void move(Map map, int pressedKey)
Receives the current map and the arrow key pressed by the player,
and moves the player in that direction if possible.
The arrow keys are represented the same way as the player direction
(0 – right, continuing clockwise up to 3).

Algorithm:
Calculate the player’s new position if the move is executed, ignoring blocked pixels.
If the player exits the map boundaries, it should appear on the opposite side of the map (wrap-around).
Update the player’s facing direction.
Call validMovePoints and store the result in an array called points.
Check whether the calculated position exists in the points array.
If it does, update the player’s location to the calculated position.
If not, the player remains in the same location.
Update the player’s direction to match the pressed arrow key.
Update the map: set the new player location to the player value and
set the previous location to 0 (empty).

GhostFigure class
Represents a ghost.

Additional attributes:
int ghostNumber – represents the ghost’s color
0 – red, 1 – pink, 2 – blue, 3 – yellow
boolean isSmall – indicates whether the ghost is small or large

Methods:
Constructor – receives the ghost color.
Initializes the ghost at its starting position, sets isSmall to false,
initializes the number shown on the map according to the definition and color,
and sets the ghost to be alive.

void move(Map map)
Receives the map and moves the ghost to a random valid location.
Returns the ghost’s previous location.

Algorithm:
Call validMovePoints and store the result in an array called points.
Generate a random integer between 0 and the length of the array (random index).
Update the ghost’s location to the point at the chosen index.
Update the map: set the new ghost location to the ghost value and
set the previous location to 0 (empty).

Dot class
Represents a dot that the player needs to collect.

Attributes:
Index2D location – the dot’s location
int color – the dot’s color
3 represents pink, 4 represents green
int number – the number representing the dot on the map

Methods:
Constructor
Getters and setters

Main class:

Attributes:
PlayerFigure pacman – the player character
ArrayList<Dot> dots – list of dots to be collected
ArrayList<GhostFigure> ghosts – list of ghosts
Map2D map – the game board map
double time – time elapsed since the start of the game in seconds (starts at 0)
int score – player score (starts at 0)

Methods (excluding main):

void setupMap(String filename)
Receives the map file name and initializes the map using the loadMap function from the previous assignment.

void setupMapObjects()
Initializes all objects on the map:
the player, a list of four ghosts (one of each color),
and the list of dots by scanning the map and creating a Dot object
for every cell whose value is 3 or 4, according to its color.

GhostFigure checkPlayerTouchGhost()
Checks whether the player’s location is the same as any ghost’s location.
If so, returns the ghost; otherwise, returns null.

Dot checkPlayerTouchDot()
Checks whether the player’s location is the same as any dot’s location.
If so, returns the dot; otherwise, returns null.

void returnPointsToMap()
Iterates over all dots.
If a dot’s location is not the same as a ghost’s location,
it updates the map to display the dot.
This function exists because when a ghost stands on a dot,
the dot disappears from the map and must be restored after the ghost moves away.

Main method:

Start by calling drawMap from the previous assignment,
modified to match the description above.

Create two additional variables related to green dots:
boolean greenEffect – indicates whether a green dot effect is active, initialized to false
int greenEffectTime – duration of the green effect, initialized to 0

A while loop runs as long as both conditions are met:

The dots list is not empty (the player has not collected all dots)

The player is still alive

If condition 1 fails, the player wins.
If condition 2 fails, the player loses.
In both cases, the game ends and a message is displayed indicating win or loss.

During each iteration of the loop:
The system pauses for one second.
Check whether a green dot effect is active.
If so, increment greenEffectTime by 1 and check if it is greater than 10
(the green dot effect lasts 10 seconds).
If it is greater than 10, disable the effect and reset the timer.

If the player pressed an arrow key during this second,
store the key and call the player’s move method.

Call the move method for each ghost.
Then call returnPointsToMap.

Check whether the player touches a ghost.
If not, continue.
If yes, check whether a green dot effect is active.
If it is active, mark the ghost as dead, remove it from the list,
and update the map so the ghost’s location becomes empty.
If it is not active, the player loses, which will end the loop.

If the player is not on a ghost, check whether the player is on a dot.
Iterate over all remaining dots and check if any dot shares the player’s location.
If found, remove the dot from the list and increase the score by 1.
If the dot is green, activate the green effect, reset greenEffectTime to 0,
and shrink all ghosts (both in their objects and on the map).

After all updates, call drawMap again to display the updated board.

Unspecified edge case:
If a ghost passes through the player, the player should die.
Create a function that checks whether the player and a ghost swapped positions.
The function receives the ghost, the ghost’s previous location,
and the player’s previous location, and checks whether:
the ghost’s previous location equals the player’s current location
and the player’s previous location equals the ghost’s current location.

BotTurn Class – Since the bot’s process is long and uses a variety of functions, we will create a separate class whose purpose is this process.

Properties:
path – the path we want the bot to take toward the next point, type: list of points
map – our map
pacman – the player’s character
dots – the list of dots

Methods:
Constructor – receives all the properties and assigns them in the class

ArrayList<Index2D> arrayToList(Pixel2D[] arr) – receives an array of points and returns the same array as a list of points

int getDirectionFromPoints(Index2D p1, Index2D p2) – receives the current position of the bot and the point it wants to reach, and returns the direction the bot should move in, according to our definitions

boolean hostileGhostInPixel(Index2D pixel) – receives a certain pixel and returns true if there is a ghost in that pixel

boolean hostileGhostsAroundPixel(Index2D pixel) – receives a certain pixel and returns true if there is a ghost in one of the pixels around this pixel

ArrayList<Index2D> getSafeMoves() – a method that calculates all the points the bot can move to without certainly dying. Such a point must satisfy three conditions:

A ghost can reach it by moving one pixel

There is no ghost in this point

There is no ghost anywhere around this point, so no ghost can reach it by moving one pixel

public int getBotMove() – calculates the bot’s next move and returns the direction it should move in order to perform the next step

Algorithm:
First, we look at our list of points, Path. If the list is null or empty, we reassign it by calculating, using the shortestPath function from the previous assignment, the shortest path it needs to take in order to reach the first collecting point in our list of collecting points.

We take the first point from the path list, which is the first pixel the bot must move to in order to reach some collection point. We will call this pixel nextExpectedMove (not in the actual code, just for explanation).

We call getSafePoints, which, as already described, returns all the legal and safe moves the bot can make.

We iterate through this list. If the pixel nextExpectedMove is in that list, it means that move is safe. We calculate using getDirectionFromPoints the direction the bot should move in order to reach that pixel, and we return that direction.

If that pixel is not in the list, we return the direction to some pixel from the safePoints list, and we set path to null, so that next turn the code will recalculate a new path.
