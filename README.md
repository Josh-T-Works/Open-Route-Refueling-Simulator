# Gas Station Routing & Optimization

A Python simulation that models a directed network of gas stations with randomized fuel prices and distances, visualizes the graph, computes all-pairs shortest paths using the Floyd-Warshall algorithm, and compares seven different routing strategies based on stops taken, total fuel cost, and total gallons used.

## Features

- **Random Graph Generation:** Builds a directed acyclic graph of gas stations (`nodes`) where each station has a randomized fuel price and up to 3 forward connections whose probability decays with distance.
- **Graph Visualization:** Renders the directed station network using `NetworkX` and `Matplotlib` (`kamada_kawai_layout`).
- **Matrix Computation:** Generates the initial distance matrix, runs the **Floyd-Warshall** algorithm for all-pairs shortest distances, and builds a next-hop adjacency matrix for path reconstruction.
- **Routing Strategy Comparison:** Implements seven traversal algorithms from the starting station (`Node 0`) to the destination (`Node N-1`), returning `(stops, total_cost, total_gallons)`:
  - `furthestPath()` — Always moves to the furthest reachable station.
  - `shortestPath()` — Always moves to the closest reachable station.
  - `greedyPath()` — Always moves to the reachable station with the lowest fuel price.
  - `floydWarshallPath()` — Follows the shortest-distance path using the Floyd-Warshall next-hop matrix.
  - `randomPath()` — Selects a random reachable neighbor at each step.
  - `mixedPath()` — First half of path: Always moves to the furthest reachable station; Second half of path: Always moves to the reachable station with the lowest fuel price.
  - `balancedPath()` — Always moves the the station with the best distance:price ratio.

(Test results are also stored in this repo.) 

## Dependencies

- Python 3.x
- `numpy`
- `networkx`
- `matplotlib`

Install the required packages via `pip`:

```bash
pip install numpy networkx matplotlib
