---
permalink: /method/
title: "Method"
mathjax: true
---

# Simulating the inputs

I will simulate the teleportation process computationally. 

The inputs will be 1000 random logical qubit states. I will apply a damping parameter to each state to ensure it has finite energy. A smaller damping parameter means the grid peaks are sharper and the state has higher energy. 

# Preparing the teleportation resources

The two teleportation methods prepare their entanglement resources differently.

* **The continuous variable method** uses a two-mode squeezed vacuum. I can reduce the noise in the teleportation by increasing a property called the squeezing parameter.
* **The discrete variable method** prepares two finite-energy GKP states and applies a quantum logic gate to entangle them.

# Measurement and output

The teleportation protocol combines the input state with one half of the entangled resource. A measurement is then performed which produces two classical results.

These results are used to adjust the other half of the resource state. 
* The output position is shifted by the first measurement result
* The output momentum is shifted by the second measurement result

The simulation will sample these measurement results, apply the necessary shifts, and average the outcomes to find the final output state.

# Evaluating performance

I will compare the original input state to the final output state. 

The performance metric is the Wigner overlap fidelity, which measures how closely the output matches the input. A fidelity of 1 means that the teleportation was perfect. 

I will test a range of energy levels and calculate the fidelity for both methods.
