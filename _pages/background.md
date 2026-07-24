---
permalink: /background/
title: "Background"
mathjax: true
---

# Continuous variables and the GKP code

There are two main ways to build quantum systems. Discrete variable systems use distinct energy levels. Continuous variable systems use properties that can take any value, such as an oscillator's position and momentum.

The Gottesman Kitaev Preskill code, or GKP code, bridges these two worlds. It stores a discrete logical qubit inside the continuous position and momentum of an oscillator. The information is encoded as a repeating grid pattern. This grid structure is highly useful because it allows the system to detect and correct small errors.

# The finite energy problem

An ideal GKP state has a perfectly sharp grid that extends forever. However, creating this would require infinite energy. 

To make the state physical in the real world, we must limit its energy. This creates a finite-energy GKP state that has a rounded envelope over a limited portion of the grid. Because the grid is no longer perfect, operations like teleportation can introduce new types of errors. 

# Two ways to teleport

This project compares two different approaches for teleporting these finite-energy states.

* **Continuous variable teleportation** uses a continuous entangled resource called a two-mode squeezed vacuum. This is often called Braunstein Kimble teleportation.
* **Discrete variable teleportation** uses a specially prepared entangled grid state as the resource. This is known as Knill teleportation.

Creating these entangled resources costs energy. To make a fair comparison, I will limit both teleportation methods to the exact same energy budget.
