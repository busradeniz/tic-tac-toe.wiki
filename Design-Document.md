#Contents
1. [Overall System Architecture ](#overall-system-architecture)
2. [Server Software Architecture](#server-software-architecture)
  1. [Design Option 1](#design-option1)
  2. [Design Option 2](#design-option2)
  3. [Design Result](#design-result)
3. [Server API methods] (#api-methods)
 1. [Start Game] (#start-game)
 2. [Check Move Validity] (#check-move-validity)
 3. [Move] (#move)
 4. [Check Win Condition] (#check-win-condition)
 5. [End Game] (#end-game)
4. [Basic flow between client and server] (#basic-flow-between-client-and-server)
5. [Internal Server flows] (#internal-server-flows)
 1. [Creation a new game activity diagram] (#creation-a-new-game-activity-diagram)
 2. [Check move validity activity diagram] (#check-move-validity-activity-diagram)
 3. [Move activitiy diagram] (#move-activity-diagram)
 4. [Check win condition] (#check-win-condition-activity-diagram)
 5. [End game] (#end-game-activity-diagram)



# Overall System Architecture 
System architecture will be client-server architecture. 

![Overall system architecture](http://www.busradeniz.com/wp-content/uploads/2016/05/Picture1.png)

# Server Software Architecture
## Design Option#1 

* **XMLRPCServer :**  It is responsible to listen client requests and then trigger TicTacToeController according to request type. XMLRPCServer module includes _xmlrpclib_ in order to achieve communication with clients. _xmlrpclib_ handles each request at  different and new thread. 

API methods are defined in this layer.

* **TicTacToeController :**  It is responsible to handle request which comes from XMLRPCServer and creates new threads for requests. It includes a queue for threads.  According to work on queue, TicTacToeController send the requested move to already initialized game engines in TicTacToeGameEnginePool and wait for response from game engine. 

Also it is responsible to communicate with TicTacToeApp, reads and writes the latest status of active games to TicTacToeApp.

It runs the a job that controls the client activity periodically and removes client which does not send a request in last 60 sec. 


* **TicTacToeApp :** It stores the latest games, game status in the singleton object and communicate with only TicTacToeController. It is initialized with application and alive during server application life. 

* **TicTacToeEnginePool :** It containes initialized game engines in itself and maintain them. 

![Design Option#1 ](http://www.busradeniz.com/wp-content/uploads/2016/05/design_option1.png)
_You can see the description of shapes in [Appendix-A](https://github.com/busradeniz/tic-tac-toe/wiki/Design-Document#appendix---a) _

In this design option, work flow as below : 
* Client sends request and XMLRPCServer module catches the request, 
* TicTacToeController creates a new thread to handle request and add it to request queue
* When the request comes to top of queue, one of the TicTacToeGameEngine which is already initialized in TicTacToeGameEnginePool handles, runs the move and returns to  TicTacToeController.
* TicTacToeController informs XMLRPCServer module and ensures that XMLRPCServer returns response to client

### Pros of Design Option#1
* Memory management : Server never gets out of memory exception since there are initialized game engines. 

### Cons of Design Option#1
* Latency : In case of huge numbers of client, most probably there will be latency while responding client requests.
* Not scalable system


## Design Option#2 
* **XMLRPCServer :**  It is responsible to listen client requests and then trigger TicTacToeController according to request type. XMLRPCServer module includes _xmlrpclib_ in order to achieve communication with clients. _xmlrpclib_ handles each request at  different and new thread. 

API methods are defined in this layer.

* **TicTacToeController :**  It is responsible to handle request which comes from XMLRPCServer. Since coming requests are in different threads by means of _xmlrpclib_, this design option is multithread. TicTacToeController communicate with TicTacToeApp to get the latest status of game and then creates a new game engine. After game engine sends the response of current move, game engine is killed. 

Also it is responsible to communicate with TicTacToeApp, reads and writes the latest status of active games to TicTacToeApp.

It runs the a job that controls the client activity periodically and removes client which does not send a request in last 60 sec. 


* **TicTacToeApp :** It stores the latest games, game status in the singleton object and communicate with only TicTacToeController. It is initialized with application and alive during server application life. 

![Design Option#1 ](http://www.busradeniz.com/wp-content/uploads/2016/05/design_option2.png)
_You can see the description of shapes in [Appendix-A](https://github.com/busradeniz/tic-tac-toe/wiki/Design-Document#appendix---a) _

In this design option, work flow as below : 
* Client sends request and XMLRPCServer module catches the request, 
* TicTacToeController creates a new thread to handle request and add it to request queue
* When the request comes to top of queue, one of the TicTacToeGameEngine which is already initialized in TicTacToeGameEnginePool handles, runs the move and returns to  TicTacToeController.
* TicTacToeController informs XMLRPCServer module and ensures that XMLRPCServer returns response to client

### Pros of Design Option#1
* No latency : Since each request has own thread and game engine, there will not be latency caused by request queue and returns response in normal execution time
* More scalable system

### Cons of Design Option#1
* Memory management : In case of huge numbers of clients, there will be memory out of bound errors and the system becomes unable to respond.

##Design Result 
[Design Option#2 ](https://github.com/busradeniz/tic-tac-toe/wiki/Design-Document#design-option2) will be implemented in this project. 

This [Tic Tac Toe engine](https://github.com/doronrk/tic-tac-toe-AI) will be used in project.


# API methods
## Start Game
Starts a new game and returns a game id value to be able to call the other API methods related with active game.
> 
int game_id = new_game()


## Check move validity
Checks move validity and return boolean value to client
> 
boolean isInvalid = is_move_invalid(int game_id, int move)  
 

## Move 
Makes move and returns the latest board (the opponent side makes move) 
> 
array board = new_move(int game_id, int move) 

## Check win condition
Checks win condition and returns int value 
>
int winner = check_win(int game_id) 

* if winner equals to -1 = no winner, game should contunie 
* if winner equals to 1 = winner is X
* if winner equals to 0 = winner is O  

## End game  
Ends and deletes game
> 
boolean isEnded = end_game(game_id) 


# Basic flow between client and server 

![](http://www.busradeniz.com/wp-content/uploads/2016/05/Basic_LifeCycle_Game-1.png)


# Internal server flows 

## Creation a new game activity diagram
![Creation a new game](http://www.busradeniz.com/wp-content/uploads/2016/05/New_Game_Creation_Activity_Diagrams.png)


## Check move validity activity diagram
![Check Move Validity](http://www.busradeniz.com/wp-content/uploads/2016/05/Check_Move_validity.png)

## Move activity diagram
![Move](http://www.busradeniz.com/wp-content/uploads/2016/05/Move_activity_diagram.png)

## Check win condition activity diagram
![Check win condition](http://www.busradeniz.com/wp-content/uploads/2016/05/Check_win_condition.png)

## End game activity diagram
![End game](http://www.busradeniz.com/wp-content/uploads/2016/05/end_game.png)


# Appendix - A
| Shape | Description                                                                                            |
|:--------------------:|---------------------------------------------------------------------------------------------|
|   ![](http://www.busradeniz.com/wp-content/uploads/2016/05/game_engine.png) | Tic Tac Toe engine instance                                                                         |
|   ![](http://www.busradeniz.com/wp-content/uploads/2016/05/request.png) | Request  
|   ![](http://www.busradeniz.com/wp-content/uploads/2016/05/request_queue.png) | Request queue  