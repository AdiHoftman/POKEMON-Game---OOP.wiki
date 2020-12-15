1.[What is a directed weighted graph?](https://github.com/AdiHoftman/Ex2--OOP/wiki/What-is-a-directed-weighted-graph%3F#what-is-a-directed-weighted-graph)

2.[What is the "Pokemons Game"?](https://github.com/AdiHoftman/Ex2--OOP/wiki/What-is-a-directed-weighted-graph%3F/_edit#what-is-the-pokemons-game)

3.[What is the purpose of the "Pokemons Game"?](https://github.com/AdiHoftman/Ex2--OOP/wiki/What-is-a-directed-weighted-graph%3F/_edit#purpose)


# What is a directed weighted graph?

A directed weighted graph is a graph that is made up of a set vertices connected by edges, where the edges have a direction associated with them.

The edges have a weight.

### Example for a directed weighted graph:

![](https://i0.wp.com/algorithms.tutorialhorizon.com/files/2018/03/Weighted-Graph.png?ssl=1)

# What is the "Pokemons Game"?

This is a game that uses the graph interface we built in the first part of the exercise.
There are agents and there are pokemons that the Agents need to catch, the pokemons are located on the edges of the graph so each of them has its own numerical value, the agents go over the edges on the graph and catch the pokemons as fast as they can before the time run out.
The game has 24 levels, each one has a unique graph or different number for the agents or the pokemons. (for example level 0 has 1 pokemon and 1 agent,
level 11 has 6 pokemons and 3 agents.) after an agent catch a pokemon there is a new pokemon on a random location over the graph.
After an agents catch an amount of pokemon he can travel faster over the map,
all agents start with speed of 1, and get as much as speed 5.



![WhatsApp Image 2020-12-14 at 18 22 37](https://user-images.githubusercontent.com/73074680/102109393-a9a42980-3e3c-11eb-92d4-3db4f89f9a60.png)




# purpose 
The purpose of the "pokemons game" it to try and catch as many pokemon as u can in the limited time u get for every level.
Each pokemon the agents catch granted him an amount equals to the pokemon value and a better score to a sum amount for all the agents has catches.
The algorithm work by calculate the 2 pokemons with the most value, and between them calculate the shortest path to them with dijkstra algorithm and return the pokemon with less way to travel to him.

