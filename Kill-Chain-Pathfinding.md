# Asset Graph & Kill-Chain Pathfinding Engine

## 1. Asset Graph (`engine/graph/core.py`)
The Asset Graph ingests raw discovery findings (hosts, services, subdomains) and builds an in-memory topological network. 
- **Degree Centrality:** Automatically calculates neighbor connectivity ratios to rank assets by operational importance, isolating high-value target assets (Crown Jewels).

## 2. Kill-Chain Pathfinding (`engine/killchain/pathfinder.py`)
Utilizing **Dijkstra's Shortest Path Algorithm**, the engine computes the Least Resistance Attack Path from a designated Entry Point to a Crown Jewel asset.
- **Vulnerability Chaining:** Automatically synthesizes multi-step lateral movement and pivoting steps (e.g., Exposed Web Service ➔ Initial Access ➔ Credential Harvesting ➔ Database Exfiltration).
