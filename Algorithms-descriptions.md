Genetic Algorithm

Our genetic algorithm works with an array of 100 gladiators, each gladiator has 5 main attributes, 4 are characteristics used for calculating the fifth main attribute called resistance, this GA has the objective of generating gladiators with constant growth of gladiators.

The first step of GA is generating an initial population to fill the array of 100 gladiators, for doing this it uses a system of probabilities to form different types of gladiators. It has a 20% chance to form a weak gladiator, a 60% chance to form a normal gladiator and a 20% chance to form a strong gladiator, a gladiator type is just a range of possible values used to create the gladiators characteristics.

After creating the initial population it defines the fitness of each gladiator on the array, that from this point on we'll be calling population. The fitness is calculated using the gladiator resistance, because what we are looking for are gladiators with the highest amount of resistance. After that the population is ordered in increasing order of fitness.

When the population is ordered we take the top 20 gladiators, make 10 pairs and create 2 gladiators from each pair that replace the first 20 gladiators, which are the weakest in the population, by doing that we create a new generation.

The gladiator reproduction is made by creating bit sets of each of the 4 characteristics of gladiators needed for calculating the resistance from both parents. After that we cross the bit sets of each characteristic from the the parents, the cross is made by comparing each bit from the bit sets and choosing the best bit with a 65% chance, this chance goes lower with each position in the bit set it moves, meaning that when comparing the fifth bit it has only a 45% chance to choose the best bit. After creating 4 new bit sets from the cross we convert the bit sets to integers and calculate the resistance of the new child. We do that twice for each pair.

When we have the new gladiator it has a 25% chance to mutate and change one bit of the resistance to 1 and a 1% chance to invert itself and change all of its bits to the contrary state
