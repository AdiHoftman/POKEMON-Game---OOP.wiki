## Explanation about the smart algorithm to collect the pokemon.

in this repository i used this algorithm to check which pokemon sholud the agent go.
`
private static CL_Pokemon WhichPokeToGo2(List<CL_Pokemon> ffs,  directed_weighted_graph gg, int src) {
        dw_graph_algorithms ga = new DWGraph_Algo();
        ga.init(gg);
        CL_Pokemon poke = ffs.get(0);
        for(CL_Pokemon poke1 : ffs) {
            if(poke1.isOnMe(poke1) == false){
                poke = poke1;
            }
        }
        double way; double way1;
        if (poke.getType() > 0) {
            way = poke.getValue()*100 / ga.shortestPathDist(src, poke.get_edge().getDest());
        }
        else {
            way = poke.getValue()*100 / ga.shortestPathDist(src, poke.get_edge().getSrc());
        }
        for(CL_Pokemon poke1 : ffs) {
            if (poke1.isOnMe(poke1) == false) {
                if (poke.getType() > 0) {
                    way1 = poke.getValue() * 100 / ga.shortestPathDist(src, poke1.get_edge().getDest());
                } else {
                    way1 = poke.getValue() * 100 / ga.shortestPathDist(src, poke1.get_edge().getSrc());
                }
                if (way < way1) {
                    way = way1;
                    poke = poke1;
                }
            }
        }
        return poke;
    }
'