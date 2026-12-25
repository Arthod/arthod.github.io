---
layout: page
title: LP Formulations for TSP in Gurobi
description: Implementation of LP formulations for the travelling salesman problem in Python and Gurobi.
year: 2022
importance: 4
category: Former
related_publications: false
---

[LP-tsp-gurobi](https://github.com/Arthod/LP-tsp-gurobi) is an implementation of several LP formulations to solve TSP in LP using Python and Gurobi. The following formulations are implemented:

- Dantzig, Fulkerson and Johnson (DFJ)
- Miller-Tucker-Zemlin (MTZ)
- Flow
- Dantzig Step

DFJ is implemented to only include subtour constraints if they are not redundant.
