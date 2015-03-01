# Servers
I try to describe (in short points) how I see the working of DistributedSnake.
It is a work-text for discussion and reflection and has no intention to be complete.

## ticker
Goal: sends every time-period (1s) an event 'tick' to his subscribers
There is only 1 general ticker (discussable)
* \+ subscribe(Pid)
* \+ unsubscribe(Pid)
* \* tick()

## board
Goal: contains info about the neighbour-boards (up/down/left/right)
* \+ connectBoard(up/down/left/right. Pid)
* \+ disconnectBoard(up/down/left/right. Pid)
* \- Dimensions (height/width)

## snakeController
Goal: steers the snake, sends messages about the direction how to move
* \+ steer(up/down/left/right)

## snake
Goal: snake contains the bussines-logic of the movement
* \- positionHead(x,y) of the head
* \- positionHistory(list of (x,y)) describes the whole snake on the current board
* \- length: length of the snake
* \- currentDirection(up/down/left/right)
* \* draw(list of (x,y)): msg to draw the snake a GUI
* \# reacts on ticker:tick-msg: do the next move
 * check for collisions with hisself
 * check for board-borders: crash to a border or transfer to next board
 * check for insect-coordinates
* \# reacts on snakeController:steer-msg: update currentDirection

## insect
* \- positionHead(x,y) of the head

## boardManager
Goal: manages the board-positions to each-other
There is only 1 general boardManager

## insectManager
Goal: manages the insect processes
There is 1 insectManager/board

