## Brief explanation of Genetic Algorithms
Genetic Algorithms (GA) are a class of _Evolutionary Algorithms_ (EA).
EA is based on Darwin's Evolutionary Theory, in which individuals more adapted to their environment have a greater chance of reproducing fertile offspring and passing their genes.

Usually, evolutionary algorithms follow a sequence of procedures:

1. Iniciate a random population
2. Evaluate each individual of the population. (The output of the evaluation function is a number value called _fitness_)
3. Rank and select individuals of the population according to their fitness
4. Generate offspring from pairs of selected individuals
5. Repeat from 2 until a stopping condition is achieved

GA follows the same idea. Here, the individual is represented by its gene. Here, you can think of an individual’s genes as any possible combination of variables. For example, an individual (player character) can have in their genes a life range (from 1 to 10), an attack damage range (from 4 to 20), a double jump mechanic (false or true), etc.

The evaluation function (step 2) uses the individual’s genes as parameters. In step 4, selected individuals cross their genes to produce new individuals.

The environment is the Search Space, which includes all possible _gene_ configurations. Notice that the number of possibilities could be infinite or computationally infeasible to always choose the greatest fitnesses. That's the strength of GA, which makes it feasible to identify a quality and a diverse population.

## Overlord and GA
In Overlord, we use evolutionary algorithms to generate enemies and levels. For enemy generation, we fixed genes containing enemy parameters: six numeric status variables, one numeric weapon/damage value, one fixed list of enemy movements, and one fixed list of enemy weapons/damage mechanics.

Feel free to modify its status as you wish for your game. Also, try to create a new class extending the IFitness class to evaluate individuals according to your game.

## Learn more about GA
### Free Sources in Portuguese
https://scholar.google.com/citations?view_op=view_citation&hl=pt-BR&user=Jx_5GrgAAAAJ&citation_for_view=Jx_5GrgAAAAJ:_Re3VWB3Y0AC


