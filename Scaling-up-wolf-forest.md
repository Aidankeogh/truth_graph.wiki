Set up the forest as a 100 x 100 grid. 

The forest can spawn 9 different types of entities. 

3 bad: {wolves, goblins, dragons}

3 neutral: {foxes, dwarves, turtles}

3 good: {dogs, merchants, fairies}

Each one of these will spawn in a gaussian around their den.

Explorers are also only going to experience things in a gaussian around their current position. So an explorer at [0, 0] will almost never run into a dragon that lives at [100, 100].

Explorers are going to get a positive reward for running into good things, and a negative reward for running into bad things. Their goal is to move through the forest finding the best places to live. 

The goal of the foxes is to keep explorers from setting up near their dens. 