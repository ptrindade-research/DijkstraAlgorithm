# DijkstraAlgorithm

A small Python implementation of Dijkstra's shortest-path algorithm, written in 2019 to avoid
working out shortest paths by hand. It favours clarity over speed. Kept here as archived work;
it is not maintained.

**The code is Python 2** (it uses `print` statements). Run it with `python2`, or change the
`print` lines to `print(...)` for Python 3.

## Usage

```bash
python2 Example.py
```

`Example.py` loads the graph in `Edges.txt`, prints the cost from node `A` to every other node,
and then the shortest path from `A` to `5`.

In your own code:

```python
from Dijkstra import Graph, edges_from_file

edges = [("A", "2", 10), ("2", "3", 5), ("A", "3", 6)]   # (start, end, cost)
# or: edges = edges_from_file("Edges.txt")

g = Graph(edges)
g.dijkstra_all("A")              # prints and returns the costs from A to every node
cost, path = g.dijkstra("A", "3")
```

## Edge file format

One edge per line: start node, end node and cost, separated by whitespace. Edges are
directed (from start to end); add both directions for an undirected graph.

```
A   2   10
2   3   5
3   5   2
```

## License

BSD 3-Clause. See [LICENSE](LICENSE).
