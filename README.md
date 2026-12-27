# Pathfinding and Travelling Salesman Visualiser

An Unreal Engine project that draws five classic algorithms in 3D while they work. Two of them find the shortest route between two points, and three look for a short round trip through every point (the travelling salesman problem).

I wrote it in C++ in October 2022 as a mandatory assignment ("Oblig 3") during my bachelor's degree at Inland Norway University of Applied Sciences (Høgskolen i Innlandet).

**Built with:** Unreal Engine 5.0 · C++ · Blueprints for the user interface

## The algorithms

| Problem | Algorithm | How it works here |
| --- | --- | --- |
| Shortest path | Dijkstra | Visits every node, always continuing from the cheapest one |
| Shortest path | A* | Adds the straight-line distance to the goal, so it can stop after visiting fewer nodes |
| Travelling salesman | Genetic algorithm | Evolves a population of routes through crossover, mutation and new random routes |
| Travelling salesman | Ant colony optimisation | Each ant picks its next node at random, favouring short connections with a lot of pheromone. Shorter routes leave more pheromone for later ants |
| Travelling salesman | Nearest insertion | Starts with three nodes and inserts the remaining ones into the loop one at a time |

## What you see

The nodes are placed at random inside a cube, and the camera circles slowly around them.

**Shortest path.** The space is divided into eight sectors. Nodes in the same sector are all connected, and each sector is linked to one shared hub node. Moving along a connection costs its length plus a random cost for the node you arrive at. A random start and goal are picked for each run.

| Line colour | Meaning |
| --- | --- |
| White | Connection |
| Red | Best known way to reach a node |
| Green | The finished route from start to goal |

**Travelling salesman.** Every node is connected to every other node. The current route is drawn as the algorithm runs, and the user interface shows the iteration and the best length so far.

## Technical highlights

- **One step per frame.** The shortest-path searches expand one node per frame, and the genetic algorithm runs one generation per frame. This keeps the program responsive and lets you follow the search. ([`MainController.cpp`](Source/Oblig3/MainController.cpp))
- **Crossover that keeps routes valid.** A child takes a section of one parent's route and the remaining nodes in the order of the other parent, so every node is still visited exactly once. ([`CreateOffspring`](Source/Oblig3/MainController.cpp))
- **A mixed population.** Relative to the population size, each generation adds 75 % offspring, 20 % mutated routes and 5 % new random routes. The random ones help the search avoid getting stuck. ([`RunGeneticAlgorithm`](Source/Oblig3/MainController.cpp))
- **Easy to experiment with.** Node count, population size, iterations and evaporation rate can all be changed in the Unreal editor without recompiling. ([`MainController.h`](Source/Oblig3/MainController.h))

## Getting started

You need Windows, [Unreal Engine 5.0](https://www.unrealengine.com/download) and Visual Studio with the *Game development with C++* workload.

1. Clone the repository (about 600 MB):
   ```sh
   git clone https://github.com/Aleksthor/PathfindingOblig3.git
   ```
2. Open `Oblig3.uproject` and answer yes if Unreal asks to rebuild the module.
3. The scene `Content/Scene` opens automatically. Press Play.

Everything is controlled with the on-screen buttons. The program starts with nodes for the shortest-path algorithms. To switch to the travelling salesman algorithms, delete the nodes and spawn the travelling salesman nodes instead.

### Settings

Select the `MainController` in the scene to change these:

| Setting | Value in the scene | Used by |
| --- | --- | --- |
| `NodeAmount` | 35 | All |
| `population` | 200 | Genetic algorithm |
| `iterations` | 1500 | Genetic algorithm, ant colony |
| `evaporation` | 0.2 | Ant colony |
| `slowDownInsertion` | Off | Nearest insertion |

Turn on `slowDownInsertion` to watch nearest insertion add one node per second instead of one per frame.

## Code structure

| File | Contents |
| --- | --- |
| [`MainController`](Source/Oblig3/MainController.cpp) | Spawns the nodes and runs the algorithms |
| [`PathfindNode`](Source/Oblig3/PathfindNode.cpp) | A node: its connections, costs, pheromone and line drawing |
| [`Chromosome`](Source/Oblig3/Chromosome.cpp) | One route in the genetic algorithm, and its length |

## Credits

Made by Aleksander Thorset. `Content/StarterContent` is Epic Games' Starter Content.
