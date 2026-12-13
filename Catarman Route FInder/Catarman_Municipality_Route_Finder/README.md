# Municipality Route Finder — Catarman, Northern Samar

The Municipality Route Finder is a Python console application that models selected street intersections in central Catarman, Northern Samar. It represents the road network as an undirected, unweighted graph and searches for routes using Breadth-First Search (BFS) and Depth-First Search (DFS).

## Project summary

| Item | Project details |
|---|---|
| Municipality | Catarman, Northern Samar |
| Study area | Selected central Catarman street intersections |
| Locations | 15 intersections |
| Road connections | 19 undirected connections |
| Graph representation | Adjacency list |
| Algorithms | BFS and DFS |
| Interface | Interactive console application |
| Runtime dependencies | Python standard library |

## 1. Program features

The application:

1. Displays all 15 locations using numbered choices and full street-intersection names.
2. Accepts a starting point (Point A) and a destination (Point B).
3. Lets the user choose BFS or DFS.
4. Displays the route in order using full location names.
5. Handles unknown location entries and searches where no route exists.
6. Displays the modeled locations and their direct road connections.

Users can select a location by entering its list number or typing its full name.

## 2. Municipality and study area

The project models selected street intersections in central Catarman, Northern Samar. It does not attempt to represent the entire municipality.

Each location represents an intersection of two named streets. Each road connection represents a modeled road segment between two selected intersections. The 15 locations are:

| Choice | Location | BIR schedule section |
|---:|---|---|
| 1 | Bonifacio Street × Roxas Street | ACACIA |
| 2 | Bonifacio Street × J.P. Laurel Street | ACACIA |
| 3 | Bonifacio Street × Osmeña Street | ACACIA |
| 4 | Bonifacio Street × M.L. Quezon Street | ACACIA |
| 5 | Anunciacion Street × Roxas Street | ACACIA |
| 6 | Anunciacion Street × J.P. Laurel Street | ACACIA |
| 7 | J.P. Rizal Street × Roxas Street | ACACIA |
| 8 | J.P. Rizal Street × Osmeña Street | ACACIA / POBLACION* |
| 9 | J.P. Rizal Street × M.L. Quezon Street | ACACIA |
| 10 | E.T. Balite Street × Roxas Street | ACACIA |
| 11 | E.T. Balite Street × M.L. Quezon Street | ACACIA |
| 12 | Mabini Street × Roxas Street | ACACIA |
| 13 | Mabini Street × J.P. Laurel Street | ACACIA / POBLACION* |
| 14 | E. Jacinto Street × Osmeña Street | POBLACION* |
| 15 | Jacinto Street × J.P. Laurel Street | POBLACION* |

`POBLACION*` is the section label used in the BIR zonal-value schedule. It is not presented in this project as the name of an official barangay. The source details and map-data limitations are described in `SOURCES.md`.

## 3. Graph representation

The graph is stored as an adjacency list in `graph.py`. Each location is represented internally by a short key, and the value associated with that key is a list of directly connected locations. The console application displays full street-intersection names rather than the internal keys.

The graph contains 15 locations and 19 road connections. Connections are stored in both directions because the model treats the selected roads as two-way. The adjacency list is also available in `data/catarman_graph.json`, while `nodes.csv` and `connections.csv` provide tabular versions of the graph data.

## 4. Algorithms

### Breadth-First Search (BFS)

BFS is implemented in `bfs.py` using a queue. It explores locations level by level, visiting all locations one road connection away before exploring locations farther away. Because the graph is unweighted, BFS finds a route with the fewest road connections. The implementation records each location's parent so it can reconstruct the route after reaching the destination.

### Depth-First Search (DFS)

DFS is implemented in `dfs.py` using recursion. It follows one branch as far as possible before backtracking to explore another branch. It finds a valid route when one exists, but it does not guarantee the route with the fewest road connections. The implementation records parent locations so it can reconstruct the route.

Both algorithms are implemented in this project without using a ready-made pathfinding library.

## 5. Assumptions and limitations

- Each location represents a selected street intersection, not a building entrance or GPS coordinate.
- The graph is undirected; modeled road connections are treated as two-way.
- The graph is unweighted; every road connection counts as one step, regardless of its physical length.
- The graph diagram is a topological drawing and is not to geographic scale.
- Street names and street-range descriptions were checked against the BIR zonal-value schedule. The selected intersections and exact graph connections are the project's simplified model, cross-checked against the DepEd town map and the Google Maps screenshots used during map design.
- The graph does not include live traffic, one-way rules, road closures, turn restrictions, sidewalks, distances, or travel times.

The Catarman graph is connected. The no-route behavior is tested separately with a small disconnected test graph so the project does not incorrectly mark a Catarman road connection as missing just to create an unsuccessful search.

## 6. Project files

```text
Catarman_Municipality_Route_Finder/
├── main.py                  # Interactive console application
├── graph.py                 # Graph locations, connections, and adjacency list
├── bfs.py                   # Breadth-First Search implementation
├── dfs.py                   # Depth-First Search implementation
├── demo.py                  # BFS, DFS, and no-route demonstration
├── nodes.csv                # Location data
├── connections.csv          # Road-connection data
├── data/
│   └── catarman_graph.json  # Machine-readable graph data
├── tests/
│   ├── __init__.py
│   └── test_project.py      # Automated tests
├── draw_graph.py            # Graph diagram generator
├── requirements.txt         # Runtime requirements
├── requirements-drawing.txt # Optional diagram-generation requirement
├── docs/
│   ├── graph_diagram.png    # Graph diagram
│   └── graph_diagram.svg    # Scalable graph diagram
├── SOURCES.md               # Map and source references
├── CONTRIBUTIONS.md         # Team contribution record
├── DEMO_GUIDE.md            # Demonstration instructions
├── SAMPLE_OUTPUT.txt        # Example demonstration output
├── TEST_RESULTS.txt         # Automated test results
├── START_PROGRAM.bat        # Windows application launcher
├── RUN_DEMO.bat             # Windows demonstration launcher
├── RUN_TESTS.bat            # Windows test launcher
├── run_app.sh               # macOS/Linux application launcher
├── run_demo.sh              # macOS/Linux demonstration launcher
└── run_tests.sh              # macOS/Linux test launcher
```

## 7. Running the application

Python 3.9 or newer is required. The console application uses only the Python standard library.

**Windows:** Double-click `START_PROGRAM.bat`, or open a terminal in the project folder and run:

```bash
py -3 main.py
```

**macOS / Linux:** Run `run_app.sh`, or use:

```bash
python3 main.py
```

The main menu contains three options:

```text
1. Find a route
2. View all locations and road connections
3. Exit
```

To find a route, choose option 1, select the starting point and destination, then choose BFS or DFS. The application prints the route using the full location names.

## 8. Testing

Run the automated tests from the project folder:

```bash
python -m unittest discover -s tests -v
```

The test suite checks the number of locations and connections, graph symmetry and connectivity, consistency between the graph data files, route validity for BFS and DFS, BFS shortest-route behavior, invalid location handling, and the no-route case. The latest test results are recorded in `TEST_RESULTS.txt`.

## 9. Demonstration

Run the demonstration script:

```bash
python demo.py
```

The script displays a successful BFS route, a successful DFS route, and a no-route test using a separate disconnected graph. `DEMO_GUIDE.md` contains the demonstration sequence, and `SAMPLE_OUTPUT.txt` shows the resulting output.

A sample route is:

```text
Starting point: Bonifacio Street × Roxas Street
Destination: Jacinto Street × J.P. Laurel Street

Choose an algorithm:
1. BFS
2. DFS

Route found:
Bonifacio Street × Roxas Street -> Bonifacio Street × J.P. Laurel Street
-> Anunciacion Street × J.P. Laurel Street
-> Mabini Street × J.P. Laurel Street
-> Jacinto Street × J.P. Laurel Street
```
