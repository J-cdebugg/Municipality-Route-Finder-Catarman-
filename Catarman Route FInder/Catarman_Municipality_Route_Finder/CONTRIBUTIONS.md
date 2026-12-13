# Team Contributions

**Project:** Municipality Route Finder — Catarman, Northern Samar  
**Programming language:** Python  
**Team size:** Four members

The following record summarizes the work completed by each member of the project team.

| Member | Name | Role | Contribution | Main files and deliverables |
|---|---|---|---|---|
| 1 | **Horca, John Carl B.** | **Project Leader, Lead Programmer, and Graph Designer** | Led the project planning and Python development. Selected the Catarman study area, designed the 15-location graph and its road connections, prepared the graph data and diagram, coordinated the integration of BFS and DFS, and organized the application and project documentation. | `graph.py`, `nodes.csv`, `connections.csv`, `data/catarman_graph.json`, `draw_graph.py`, `docs/graph_diagram.png`, `docs/graph_diagram.svg`, application integration and documentation |
| 2 | **Anterio, Edmund** | **BFS Algorithm Developer** | Implemented Breadth-First Search for the unweighted Catarman graph. Used a queue to explore neighboring locations, recorded parent locations to reconstruct the route, and tested BFS's ability to find a route with the fewest road connections. | `bfs.py`, BFS explanation, BFS-related tests and demonstration |
| 3 | **Gorembalem, Erroul** | **DFS Algorithm Developer** | Implemented Depth-First Search using recursive exploration and backtracking. Recorded parent locations to reconstruct a valid route and tested DFS route results against the graph connections. | `dfs.py`, DFS explanation, DFS-related tests and demonstration |
| 4 | **Quias, Alvin** | **Console Interface, Integration, and Testing Contributor** | Developed and reviewed the console interaction flow. Worked on the location menu, starting-point and destination selection, algorithm selection, route display, and handling of unknown locations and unavailable routes. Tested the application and helped prepare its demonstration materials. | `main.py`, `demo.py`, `DEMO_GUIDE.md`, `SAMPLE_OUTPUT.txt`, console and input-validation tests |

The team's shared work included reviewing the Catarman graph, integrating the two search algorithms with the console application, checking route validity, testing unsuccessful searches, and preparing the final project demonstration.
