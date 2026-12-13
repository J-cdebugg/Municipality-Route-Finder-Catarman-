# Demonstration Guide

The project demonstration covers a successful route using BFS, a successful route using DFS, and a search where no route exists.

## 1. Run the demonstration script

From the project folder, run:

```bash
python demo.py
```

The script:

1. Finds a route from Bonifacio Street × Roxas Street to Jacinto Street × J.P. Laurel Street using BFS.
2. Finds a route between the same locations using DFS.
3. Runs both algorithms on a separate disconnected test graph and confirms that no route exists between its two disconnected parts.

The separate test graph is used only to demonstrate unsuccessful-search handling. It does not change the Catarman road model.

## 2. Demonstrate the interactive application

Run:

```bash
python main.py
```

Choose **Find a route**, select **Bonifacio Street × Roxas Street** as the starting point and **Jacinto Street × J.P. Laurel Street** as the destination, then select BFS. Repeat the search using DFS. The application displays the routes with full location names.

To demonstrate input validation, enter a made-up location such as **Sample Road × Unknown Street**. The application displays an unknown-location message and asks for a valid location.

## 3. Run the automated tests

Run:

```bash
python -m unittest discover -s tests -v
```

The tests include a disconnected graph case that confirms BFS and DFS return no route when the destination cannot be reached from the starting point.

## Explanation of the no-route test

The selected Catarman graph is connected, so every modeled intersection can reach every other modeled intersection. The no-route condition is demonstrated with a separate small disconnected test graph. This verifies the application's unsuccessful-search handling without falsely adding a missing connection to the Catarman map.
