# Modeling and Simulation: Interactive Review Notes

Self-contained, interactive review notes for **MH6501 Modelling & Simulation**. The course asks one question: how do we describe a system that changes over time in mathematics, and then have a computer work out its future?

The notes are written for beginners. They start from basic notation, explain each idea in plain language before giving the formula, and include worked calculations, proofs, common pitfalls and exercises with solutions.

> **Language:** the notes are in Traditional Chinese, with key terms also given in English.

**[Read the notes online](https://claude.ai/artifact/AWX6vJeqAfAo2TM9Q8fdgq)**, or see [How to open](#how-to-open) to run them locally.

## Topics

| Lecture | Theme | What is covered |
| --- | --- | --- |
| 1 | Introduction | Game of Life, calorie counting, predator–prey, SIR on a network, body weight model; the five levels of system specification (L0–L4) |
| 2 | Models vs. simulators | Exponential growth, finite-time blow-up, forward and backward Euler, equilibria and stability of ODE systems |
| 3 | DESS (Differential Equation System Specification) | Formal definition, first-order linear ODEs, the Lotka–Volterra conserved quantity, Van der Pol limit cycle, Lorenz chaos, coupled tanks |
| 4 | DTSS (Discrete Time System Specification) | Formal definition, delay system, body weight model, cruise control, cobweb model, cellular automata |
| 5 | Discrete-event machinery | Time-driven vs. event-driven simulation, event-based Game of Life, the core simulation loop, airport check-in queue |
| 6–7 | DEVS (Discrete Event System Specification) | Atomic DEVS as a seven-tuple; coupled DEVS and its couplings (EIC, IC, EOC), through a taxi queue example |

Lecture 6 has no chapter of its own. Atomic DEVS is covered from the recap that opens Lecture 7.

The notes also contain:

- a course roadmap, a notation primer and an introduction to differential equations
- a collection of 13 step-by-step proofs
- a side-by-side comparison of DESS, DTSS and DEVS
- a last-minute summary of definitions, formulas and pitfalls

## Navigation

The notes are one HTML file, shown one chapter at a time. A sidebar lists the chapters on wide screens, and a scrollable bar replaces it on narrow ones. Every chapter and section has its own `#id`, so any of them can be linked directly, for example `index.html#ch3` or `index.html#ode-7-1`.

## Interactive figures

| Figure | Section | What you can do |
| --- | --- | --- |
| Tangent line | Differential equations | Drag a point along a curve and read the derivative as a slope |
| Euler step size | Differential equations | Change the step size and watch the error grow or shrink |
| Jacobian lab | Differential equations | Set the four entries of a 2×2 matrix and see its eigenvalues, phase portrait and stability type |
| Pesticide effect | Lecture 1 | Vary the spraying strength and see the predator–prey equilibrium move |
| Game of Life | Lecture 2 | Draw cells, step or play, and compare fixed and torus boundaries |
| Euler stability | Lecture 2 | Increase the step size until forward Euler diverges while backward Euler still decays |
| Cobweb model | Lecture 4 | Adjust the response strength and see prices converge, oscillate or diverge |
| Event list | Lecture 5 | Step through a single-server queue one event at a time |
| Taxi queue | Lectures 6–7 | Step through a coupled DEVS model and follow each message |

Most other charts show exact values when you hover over a curve.

## How to open

Clone the repository, then open `index.html` in any modern browser:

```bash
git clone https://github.com/ISX901006/modeling-and-simulation.git
```

There is nothing to install or build. An internet connection is needed for formulas to display properly, because KaTeX and the web fonts load from a CDN.

## About

These are personal study notes, not official course material.
