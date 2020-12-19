## Explanation about the smart algorithm to collect the pokemon.

**in this repository i used this algorithm to check which pokemon sholud the agent go:**

   private static CL_Pokemon WhichPokeToGo2(List<CL_Pokemon> ffs,  directed_weighted_graph gg, int src) {

**// calculate the ratio between the pokemons value to the length of the way the agent must go to him**

    way = poke.getValue()*100 / ga.shortestPathDist(src, poke.get_edge().getDest()); 

    for(CL_Pokemon poke1 : ffs) {

    if (poke1.isOnMe(poke1) == false) {
 **//check in no agent is headed to this pokemon**

    way1 = poke.getValue() * 100 / ga.shortestPathDist(src, poke1.get_edge().getDest());

    if (way1 > way) { way=way1; **// if it better to go to another pokemon,change destination to that pokemon**

**//remmember poke1 as poke**

    }//close if
    } // close for
    return poke;  }

*****************************

## Explanation about what road should the agent go:
in every run the agent need to know only the next node he headed for

    private static int goToPokemon(CL_Pokemon poke, directed_weighted_graph gg, int counter, CL_Agent ag) {

    int way = poke.get_edge().getDest();

**//using dijkstra algorithm to calculate weighted graph**

    List<node_data> longWay = ga.shortestPath(ag.getSrcNode(), way); 

    if (longWay.size() > counter) {

    a = longWay.get(counter).getKey(); 

**// get the next node of the list towards the destination**

    else {
          
**//if the agent came from the wrong end of an edge to eat the pokemon, go to the source of that edge**

    ag.setNextNode(poke.get_edge().getSrc()); 
          
    return poke.get_edge().getSrc();
        }
    }


