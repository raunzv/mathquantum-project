---
permalink: /expected/
title: "Expected Results"
mathjax: true
---

# Comparing at equal energy

The primary goal is to compare the two methods when their total resource energy is perfectly matched. 

The discrete variable fidelity should improve when the input state has higher energy and broader peaks. This happens because broader peaks are less sensitive to small errors. 

However, continuous variable teleportation is expected to have a higher overall fidelity across the tested energy range when the resource budgets are matched.

# Why the methods perform differently

The expected difference comes from the type of noise each method introduces.

* **Discrete variable noise** shifts the entire GKP grid. While an ideal infinite grid is unaffected by a full period shift, a finite-energy grid is damaged because the shift moves its overall envelope. This directly lowers the fidelity.
* **Continuous variable noise** adds random displacement noise centered at zero rather than shifting the whole grid structure.

In the tested energy range, adding random displacement noise is expected to preserve the delicate finite-energy grid better than shifting the entire envelope. 

# Finding the equivalent squeezing

The project will also calculate exactly how much continuous variable squeezing is needed to match the discrete variable performance. 

This will provide a clear translation between the two approaches, showing precisely how much continuous resource energy is required to achieve the same fidelity as the discrete resource.
