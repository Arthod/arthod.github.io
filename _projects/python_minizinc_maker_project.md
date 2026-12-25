---
layout: page
title: Python MiniZinc Maker
description: Generate MiniZinc models programmatically from Python.
year: 2023
#img: assets/img/projects/python-minizinc-maker/banner.jpg
importance: 2
category: Current
related_publications: false
---

- GitHub Repository: [https://github.com/Arthod/python-minizinc-maker](https://github.com/Arthod/python-minizinc-maker)
- PyPI Package: [https://pypi.org/project/pymzm/](https://pypi.org/project/pymzm/)

Python MiniZinc Maker is an open-source library that allows developers to build pure [MiniZinc](https://www.minizinc.org/) models directly from Python code. Instead of manually writing `.mzn` files, users can define variables, constraints, objectives, and global constraints using a Python API and automatically generate valid MiniZinc models that can be solved using any MiniZinc-compatible solver.

The library was designed to make optimization and constraint modeling more accessible for Python developers while preserving the flexibility and solver-independence offered by MiniZinc. MiniZinc itself is a high-level constraint modeling language that supports a wide range of optimization and satisfaction problems across multiple solver backends.

## Example

We give below an example of defining the classic [8-queens problem](https://en.wikipedia.org/wiki/Eight_queens_puzzle), writing it to MiniZinc and solving it using [Gecode](https://www.gecode.dev/).

```python
import pymzm
model = pymzm.Model()

n = 8
q = model.add_variables("q", range(n), val_min=0, val_max=n-1)

model.add_constraint(pymzm.Constraint.alldifferent(q))
model.add_constraint(pymzm.Constraint.alldifferent([q[i] + i for i in range(n)]))
model.add_constraint(pymzm.Constraint.alldifferent([q[i] - i for i in range(n)]))

model.set_solve_criteria("satisfy")
model.generate()

import minizinc
gecode = minizinc.Solver.lookup("gecode")
result = minizinc.Instance(gecode, model).solve(all_solutions=False)
# queen on column i is in row results[0, f"q_{i}"]
```
