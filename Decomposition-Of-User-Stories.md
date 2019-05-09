1.1 Create the menu window<br/>
1.2 Set a thematic background to the menu<br/>
1.3 Add the start game and exit functional buttons to the menu<br/>
1.4 Create the game window<br/>
1.5 Create the statistics window<br/>
***
2.1 Display a graphic showing the fitness behaviour for each population<br/>
2.2 Create a functional exit button<br/>
2.3 Create a new population button<br/>
***
3.1 Display the grid<br/>
3.2 Create a list containing all the grid’s squares coordinates<br/>
3.3 Create a gladiator member in the game window<br/>
3.4 Display the animated gladiator<br/>
3.5 Create a method to animate the gladiator movement between squares<br/>
3.6 Create a method that receives the turn movements and displays them<br/>
***
4.1 Create the class VisualTower<br/> 
4.2 Create the class VisualTower in a way that the type is specified in the constructor (normal, fire or explosive)<br/>
4.3 Set skins to the arrows and towers according to the type choosed<br/>
4.4 Create a method that shoots an arrow from one given tower to a given gladiator<br/>
***
5.1 Create a window sub division for information display<br/>
5.2 Get and display the gladiators information<br/>
5.3 Update the gladiators information when a change occur<br/>
***
6.1 Create an A* algorithm using Manhattan heuristics for finding the path of gladiator one<br/>
6.2 Create a BackTracking algorithm for finding the path of gladiator two<br/>
***
7.1 Take two fixed route coordinates identified as start and end, the initial and final nodes where the gladiator will start the journey<br/>
7.2 Based on the area of ​​intimidation, identify the types of obstacles that may appear along the way<br/>
7.3 Identify how to mark a node as visited in the zone of intimidation for when it has to be devoured because there are towers this path<br/>
7.4 For gladiators who have gone through a selection process, they must take and try to take them safely to the lower right corner of the intimidation zone<br/>
***
8.1 Search for the configuration file within the respective directory<br/>
8.2 Read configuration.txt and figure out what my ip and port is going to be<br/>
8.3 Send a request to connect to the IP and port in question<br/>
8.4 Receive a confirmation that the server acknowledges<br/>
8.5 Start my simulations window<br/>
***
9.1 Figure out a place to put that instance of client<br/>
9.2 Calculate the initial population and routes for the client to follow<br/>
9.3 Parse the information in a JSON file for it’s transmission<br/>
9.4 Send the information through the socket connect we have with client<br/>
***
10.1 Unpacked the data back from it’s JSON string form<br/>
10.2 Draw the new path onto the canvas and draw towers if necessary<br/>
10.3 If not finish or neither or 1 player player is death and neither or 1 has reached the ending request a new update to the server<br/>
10.4 If the message received is completion then I erase everything from the intimidation zone and wait for a new population and route to arrive from the server<br/>
***
11.1 Prepare a finish message for the client if both gladiators are done<br/>
11.2 Parse the message in JSON<br/>
11.3 If another gladiator is still left calculate it’s route and parse it with the finish message<br/>
11.4 Send the message through the socket<br/>
***
12.1 Create a method for the client to ask the server for the information each turn<br/>
***
13.1 Create a method for generating a random population of gladiators<br/> 
13.2 Create a fitness function that indicates which gladiator form the population is the most fit to try to survive the intimidation zone<br/>
13.3 Create appropriate crossover, mutation and inversion methods to be applied to the gladiators with the most fitness<br/>
13.4 Create a way to make a new generation based on the best gladiators in the previous generation<br/>








