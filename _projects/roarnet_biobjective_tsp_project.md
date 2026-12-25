---
layout: page
title: Biobjective TSP with ROAR-NET
description: Pareto local search for the biobjective travelling salesman problem built with the ROAR-NET API.
year: 2025
img: assets/img/projects/roarnet-biobjective-tsp.png
importance: 3
category: Former
related_publications: false
---

[roarnetapi-biobjective-tsp](https://github.com/Arthod/roarnetapi-biobjective-tsp) implements a Pareto Local Search (PLS) algorithm for the Biobjective Travelling Salesman Problem, built using the [ROAR-NET API specification](https://github.com/roar-net/roar-net-api-spec) as part of the ROAR-NET Code Fest 2025 development track.

The algorithm first performs a simple two-opt local search based on the sum of the tour costs from both objectives, then runs Pareto Local Search to find a set of non-dominated solutions. Much of the code is adapted from the single-objective TSP example provided in the [ROAR-NET API Python repository](https://github.com/roar-net/roar-net-api-py/blob/main/examples/tsp/tsp.py).

The README includes an example run using `kroA100.tsp` and `kroB100.tsp` as the two objectives.
