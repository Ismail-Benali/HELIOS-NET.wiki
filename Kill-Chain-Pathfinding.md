# Asset Graph & Pathfinding Engine

## 1. Asset Graph (`engine/graph/core.py`)
The Asset Graph ingests raw discovery findings (hosts, services, subdomains) and builds an in-memory topological network. 
- **Degree Centrality:** Automatically calculates neighbor connectivity ratios to rank assets by operational importance, isolating high-priority assets.

## 2. Pathfinding (`engine/killchain/pathfinder.py`)
Utilizing **Dijkstra's Shortest Path Algorithm**, the engine computes the Least Resistance path from a designated entry point to a priority asset.
- **Path Modelling:** Synthesizes multi-step engagement mappings (e.g., Exposed Web Service ➔ Reachable Service ➔ Data Store) to guide authorized test coverage.
