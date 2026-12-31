# Tabu search for the traveling salesman problem

A tabu search written from scratch in Python. It improves a route by reversing sections of it (2-opt moves) and remembers recent moves so it does not go in circles.

Course project for CL 603 Optimization at IIT Bombay (autumn 2024), by Tejas Wandile and Ayush Singh.

## What it includes

- 2-opt neighborhood search
- A tabu list of recent moves
- Aspiration: a tabu move is allowed if it gives a new best route
- Random changes to the route when progress stalls

## Result

The notebook solves a 5-city example and finds a route of length 105, which is the best possible (confirmed by checking every route). It is a small teaching example, and the starting route in the code is fixed for these 5 cities.

The report explains the method and discusses how it differs from local search, simulated annealing and genetic algorithms.

## Run it

```bash
pip install numpy notebook
jupyter notebook tabu_search_tsp.ipynb
```

## Files

| File | What it is |
|---|---|
| `tabu_search_tsp.ipynb` | The implementation and example |
| `docs/report.pdf` | Report |
| `docs/slides.pdf` | Slides |

The assignment handout is on the `archive` branch.
