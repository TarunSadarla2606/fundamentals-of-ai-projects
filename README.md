# Fundamentals of AI — Course Projects (Spring 2025)

> Three AI projects covering utility-based agents, genetic algorithms, and reinforcement learning.

[![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)](https://python.org)
[![NetworkX](https://img.shields.io/badge/NetworkX-3.x-green)](https://networkx.org)
[![Course](https://img.shields.io/badge/UNT-Fundamentals%20of%20AI%20Spring%202025-00853E)]()

**Team:** Tarun Sadarla (11804628) · Ramyasri Murugesan (11810784) — Team 42 / Group 4 / Group 6

---

## Project 1 — Warehouse Robot Simulation (Utility-Based Agent)

**Folder:** `project1-warehouse-robot/`

**Objective:** Design and implement a utility-based agent that controls a fleet of robots navigating a warehouse graph to service customer orders, minimising average processing time across a 24-hour simulation.

### Environment
- Warehouse modelled as a weighted graph (10 stations, 15 links)
- N robots start at dispatch station (node 1)
- Orders arrive probabilistically each clock tick
- Robots carry items in an **out-tray** (capacity = 5); only dispatch once full or queue is empty
- 24-hour simulation = 1,440 clock ticks

### Implementation (Part B — R2)
- **Graph construction** using `networkx`
- **Dijkstra's algorithm** for shortest path calculation (`nx.dijkstra_path`)
- **A* search** for robot-to-order assignment (assigns nearest robot to each incoming order)
- **Order dispatch logic:** robots navigate to pickup station → place in out-tray → return to dispatch (node 1) when out-tray full or in-tray empty
- **Metrics:** Average order processing time (dispatch handover − order request time) and total completed orders over 24 hours

### Part A Pseudocode (Team 42 — Tarun + Ramyasri)
Covers four functional requirements:
1. Generation of customer orders
2. Allocation of robots to orders (nearest-robot assignment)
3. Robot navigation and order servicing
4. Driver routine — 1,440-tick simulation loop with metrics computation

### Files
| File | Description |
|------|-------------|
| `Team42_PartB.ipynb` | Full Python implementation with graph, Dijkstra, A*, simulation loop |
| `docs/Team42_PartA_pseudocode.pdf` | **Part A** — pseudocode for all 4 functional requirements |
| `docs/Team42_PartB_report.pdf` | Part B written report and analysis |
| `docs/Team42_PartB_notebook.pdf` | Notebook exported as PDF |
| `docs/project_spec.pdf` | Project specification (Spring 2025) |
| `docs/tutorial.pdf` | Tutorial 1 — foundational algorithms |

---

## Project 2 — Genetic Algorithm for Job Shop Scheduling

**Folder:** `project2-genetic-algorithm/`

**Objective:** Apply a Genetic Algorithm (GA) to minimise the **makespan** (total completion time) of a Job Shop Scheduling problem — a classic NP-hard combinatorial optimisation problem.

### Problem
- J jobs scheduled across M machines
- Each job has N operations executed sequentially
- Operations assigned to machines via **round-robin** strategy
- Minimise makespan = time at which last machine finishes

### Implementation (Part B)

| Component | Description |
|---|---|
| Chromosome encoding | Permutation of job indices [1..N] |
| Initial population | 300 random permutations |
| Fitness | Inverse makespan (lower makespan = higher fitness) |
| Parent selection | Fitness-proportionate (roulette wheel) |
| Crossover | **Interval-based crossover** — copy interval from parent1; fill remaining from parent2 |
| Mutation | Swap mutation, rate = 0.03 (3%) |
| Generations | 100 (default) |

### Tarun's Contributions (R2, R4, R5)
- **R2:** Pseudocode for computing the fitness value (makespan) of a chromosome
- **R4 + R5:** New function for displaying makespans of best vs. random chromosomes; coded `ComputeMakespan()` and random chromosome generation; experimented with different random selection strategies
- Experiments: tested fewer generations (10–100) and higher mutation rate (30%) and compared effect on solution quality

### Ramyasri's Contributions (R2, R3, R6)
- **R2:** Pseudocode for interval-based crossover
- **R3:** Python code for computing optimal makespan for given job schedule
- **R6:** Reflections and documentation

### Results
| Requirement | Result |
|---|---|
| R3 — Best makespan (5 jobs, 2 machines) | **30** (matches optimal from tutorial) |
| R4 — Best chromosome makespan (10 jobs, 3 ops, 5 machines) | **298** vs random=302 vs initial=348 |
| R5 — Best chromosome makespan (10 jobs, 5 ops, 3 machines) | **900** |

### Files
| File | Description |
|------|-------------|
| `Group4_PartB.ipynb` | Full GA implementation with R3–R6 and experiments |
| `docs/Group4_PartA_pseudocode.pdf` | **Part A** — pseudocode for chromosome encoding, fitness, crossover, mutation, main GA loop |
| `docs/Group4_PartB_report.pdf` | Part B written report with results |
| `docs/project_spec.docx` | Project specification (Spring 2026 — equivalent to Spring 2025 version) |
| `docs/discussion_document.docx` | Detailed discussion document |

> **Note on spec files:** The specification documents are from Spring 2026 but are equivalent (or identical) to those used in Spring 2025. The notebook and reports are the original Spring 2025 submissions.

---

## Project 3 — Reinforcement Learning: Grid World Navigation

**Folder:** `project3-reinforcement-learning/`

**Objective:** Implement **Value Iteration** and simulate an agent navigating a stochastic grid world with hazards, obstacles, and rewards — using the Bellman equation and an 80-10-10-0 transition rule.

### Environment (R1 — 4×3 Grid)
- 4 columns × 3 rows grid
- Target: (2,3) reward = +1.0 | Trap: (1,3) reward = −1.0 | Obstacle: (1,1) impassable
- Stochastic navigation: 80% intended direction, 10% each perpendicular, 0% opposite
- Discount factor γ = 0.99

### R1 — Value Iteration Results
```
Grid of Utilities and Directions (3 rows × 4 columns):

  0.64 →    0.74 →    0.85 →     1.00  (target)
  0.57 ↑      -       0.57 ↑    -1.00  (trap)
  0.49 ↑    0.43 ←    0.48 ↑    0.28 ←
```

### Environment (R2 — 10×10 Grid)
- 10×10 grid with 10 randomly placed targets (+1000 reward), 3 traps, 1 obstacle
- Value iteration on stochastic navigation

### R2 Results
| Metric | Value |
|--------|-------|
| Convergence | **22 iterations** |
| Success rate (all start positions) | **86/86 = 100%** |
| Experiment: A=0.67 | Converged in 36 iterations, 100% success |
| Experiment: A=0.79 | Converged in 27 iterations, 100% success |
| Experiment: r=−1 (negative living reward) | Converged in 18 iterations, 100% success |

### Files
| File | Description |
|------|-------------|
| `Group6_PartB.ipynb` | Full value iteration implementation for 4×3 and 10×10 grids, experiments |
| `docs/project_spec.docx` | Project specification (Spring 2026 — equivalent to Spring 2025) |
| `docs/tutorial.docx` | Tutorial strategy document |

> **Note:** Project 3 had only a Part B submission (no Part A pseudocode requirement).

---

## Repository Structure

```
fundamentals-of-ai-projects/
├── README.md
├── .gitignore
│
├── project1-warehouse-robot/
│   ├── Team42_PartB.ipynb                  ← Dijkstra + A* warehouse simulation
│   └── docs/
│       ├── Team42_PartA_pseudocode.pdf     ← Part A: 4-function pseudocode
│       ├── Team42_PartB_report.pdf         ← Part B written report
│       ├── Team42_PartB_notebook.pdf       ← Notebook PDF export
│       ├── project_spec.pdf                ← Spring 2025 specification
│       └── tutorial.pdf                    ← Tutorial 1
│
├── project2-genetic-algorithm/
│   ├── Group4_PartB.ipynb                  ← Full GA: encoding, crossover, makespan
│   └── docs/
│       ├── Group4_PartA_pseudocode.pdf     ← Part A: pseudocode (created for this repo)
│       ├── Group4_PartB_report.pdf         ← Part B written report
│       ├── project_spec.docx               ← Project specification
│       └── discussion_document.docx        ← Detailed discussion document
│
└── project3-reinforcement-learning/
    ├── Group6_PartB.ipynb                  ← Value iteration, 4×3 and 10×10 grids
    └── docs/
        ├── project_spec.docx               ← Project specification
        └── tutorial.docx                   ← Tutorial strategy
```

---

## Setup

```bash
pip install networkx matplotlib numpy pandas
```

All notebooks run on standard CPU (no GPU required).

---

*Fundamentals of Artificial Intelligence — University of North Texas, Spring 2025*
*Instructor: Prof. Russel Pears*
