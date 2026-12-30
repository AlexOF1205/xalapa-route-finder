# Xalapa Route Finder

Finds the shortest driving route between two points in Xalapa, Mexico, using the city's real street map. A* and Dijkstra's algorithm are both written from scratch and draw each intersection they explore.

## How it works

The street map is loaded as a graph: intersections are nodes and streets are edges, weighted by their length in meters.

| Algorithm | What it explores first |
|---|---|
| Dijkstra | The intersection closest to the start |
| A* | The intersection with the lowest distance traveled plus estimated distance to the destination |

A* uses the straight-line distance to the destination as its estimate. Both algorithms look for the shortest route, but A* usually explores fewer intersections because it moves toward the destination.

On the map:

- 🟢 Start
- 🔴 Destination
- 🟠 Explored intersections
- 🔵 Final route

## Usage

```bash
pip install osmnx matplotlib folium scikit-learn
python A.py
python Dijkstra.py
```

Each script shows the map and prints the route and its total distance in meters.

To try another route, change `nodo_inicio` (start) and `nodo_fin` (destination) in the script. To find intersection IDs, run `python Mapa_nodos.py`, open `xalapa_nodo.html` and click on any point.

## Files

- `A.py`: A* search.
- `Dijkstra.py`: Dijkstra's algorithm.
- `Mapa_nodos.py`: creates an interactive map with the ID of each intersection.
- `xalapa.graphml`: Xalapa street map.

## Limitations

- The start and destination are set in the code, not entered as addresses.
- It optimizes distance, not travel time or traffic.
- The list of intersections is sorted at every step; a priority queue (`heapq`) would be faster.

## Data

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright), downloaded with [OSMnx](https://github.com/gboeing/osmnx).
