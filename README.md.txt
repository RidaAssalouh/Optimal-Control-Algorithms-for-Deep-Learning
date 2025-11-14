# Deep Learning Optimization via Pontryagin's Minimum Principle

This repository contains work from a **3-month research project** conducted with **Zakaria Baba**, under the supervision of **Professor Pascal Bianchi**, to whom we express our gratitude.

In this work we propose a new framework for training deep learning algorithms by formulating the
minimization problem as an optimal control problem. Specifically, we are investigating necessary conditions of
optimality using Pontryagin’s Minimum Principle (PMP). While earlier works have focused on solving weaker
conditions than PMP, we are exploring a variant of the Method of Successive Approximations (MSA) based on
perturbations of the control on small optimal intervals during each iteration of the algorithm. This approach
provides theoretical guarantees for convergence and error estimation. However, the current method requires
fine meshes, which can impact computational efficiency. To address this, we have opted for heuristics, which
accelerate the algorithm. Why this formalization? This method is particularly interesting because it does not
require calculating gradients with respect to model parameters, making it suitable for cases where the parameter
space is discrete. Additionally, as MSA typically has a steeper descent than traditional gradient-based algorithms,
our formalization ensures faster convergence.
