# Part 2:
## The algorithm:
**We send the approach agent to the pokemon by using shortestpath function, At the same time we will not allow several agents to going to the same pokemon in order to get efficiency and score as many points in the game as possible.**
* **static void run();** starts the game and counter, connects the game to the result server.
* **directed_weighted_graph load_Graph(String s);** to load different scenarios for the game.
* **void init(game_service game);** this function is initialized the game by create an arena.
the arena have list of agents and pokemons that will appear in the game.
this method also calls for myFrame class.
* **static void moveAgents(game_service game);** moves each agent.
* **Void add_levels(int game number,thread client, JTextField userText, String level, int i, int j);**
We do 24 button and each button entered the client to scenario,this function to add the buttons.
* **static List<node_data> shortest_path(int mySrc, int id, double sp, long timeToEnd);**
 this function find the shortest path from an agent to a pokemon.
