## Genetic Algorithm

Our genetic algorithm works with an array of 100 gladiators, each gladiator has 5 main attributes, 4 are characteristics used for calculating the fifth main attribute called resistance, this GA has the objective of generating gladiators with constant growth of gladiators.

The first step of GA is generating an initial population to fill the array of 100 gladiators, for doing this it uses a system of probabilities to form different types of gladiators. It has a 20% chance to form a weak gladiator, a 60% chance to form a normal gladiator and a 20% chance to form a strong gladiator, a gladiator type is just a range of possible values used to create the gladiators characteristics.

After creating the initial population it defines the fitness of each gladiator on the array, that from this point on we'll be calling population. The fitness is calculated using the gladiator resistance, because what we are looking for are gladiators with the highest amount of resistance. After that the population is ordered in increasing order of fitness.

When the population is ordered we take the top 20 gladiators, make 10 pairs and create 2 gladiators from each pair that replace the first 20 gladiators, which are the weakest in the population, by doing that we create a new generation.

The gladiator reproduction is made by creating bit sets of each of the 4 characteristics of gladiators needed for calculating the resistance from both parents. After that we cross the bit sets of each characteristic from the the parents, the cross is made by comparing each bit from the bit sets and choosing the best bit with a 65% chance, this chance goes lower with each position in the bit set it moves, meaning that when comparing the fifth bit it has only a 45% chance to choose the best bit. After creating 4 new bit sets from the cross we convert the bit sets to integers and calculate the resistance of the new child. We do that twice for each pair.

When we have the new gladiator it has a 25% chance to mutate and change one bit of the resistance to 1 and a 1% chance to invert itself and change all of its bits to the contrary state

## A* Algorithm

The A* algorithm goes as follow. We need the x and y values in the matrix, for both the initial point (start) and the final point (finish). After these we have to calculate the neighbors for each nodes so that we can run the algorithm. After calculating the neighbors we initialized both an open list which where going to constantly iterate over, and a closed list where we put the nodes that we've already analyzed.

We start by adding the start node neighbors to the open list. After this we analyzed each neighbors and figure out what which is the best node to go to next by calculate both, the distance between him (the neighbor being analyzed) and the distance between him and finish. We repeat this steps until either our open list is empty completely (no more nodes to analyzed) or the current node turns out to be the end and we can return out path based on the parents of each node.
## Backtracking Pathfinding
The Backtracking algorithm was thought in a recursive way.
Its general purpose is to move to the right through a play area and then to the right, when an obstacle appears in the path, this recursively tries to skirt the tower to continue later with its right movement and downwards.
When paths appear where you need to go back to the beginning, recursive calls are going to concern you.
Now, the first recursive movement will be the one to the right, if there are no obstacles, when it reaches the limit value it stops and makes the sentence to the value of the next recursive call and add the path in a list with pointers type zones.
If there are obstacles, the algorithm begins to call back every value that is necessary until surrounding that tower, once that is done, the path list is updated with the following values ​​of the algorithm.
