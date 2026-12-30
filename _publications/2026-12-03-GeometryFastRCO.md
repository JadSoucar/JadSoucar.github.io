---
title: "Geometry of Fast Robust Combinatorial Optimization"
collection: publications
category: manuscripts
permalink: /publication/2026-12-03-GeometryFastRCO/
abstract: >-
  Robust combinatorial optimization (RCO) can yield decisions that are robust to data corruption, but the resulting problems can be hard to solve. Standard scenario generation methods alternate between finding the best decision for the scenarios generated so far and finding a worst-case scenario for the current decision. Both steps can be combinatorial and time-consuming. We propose a heuristic for RCO problems with an additive objective that exploits the separability of the loss to construct perturbed data sets one observation at a time. After each change, the decision variables are updated using convex hull relaxation or influence function updates at the perturbed point. The updated decision guides the choice of the next perturbation, yielding a fast heuristic that applies across a range of RCO instances and allows for the construction of robust paths. We introduce a cost–gain set for each observation to motivate the heuristic’s design and derive bounds on the optimality gap of the returned solution. The cost–gain geometry also yields a new geometric proof of the known O(1/m) bound on the gap between the optimal values of the robust optimization problem and its Wasserstein distributionally robust counterpart, where m is the number of observations. We conclude with numerical experiments in robust risk scores, where our heuristic produces higher-quality solutions than standard benchmarks under the same time limit on real-world data and recovers high-fidelity robust paths on synthetic instances with known optimal solutions.
date: 2027-12-03
authors:
  - Jad Soucar
  - Miles Frank
publication_status: "Submitted, Under Review"
paperurl: '/files/GeometryFastRCO.pdf'
---
