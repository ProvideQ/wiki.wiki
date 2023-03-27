This page explains how you (as a researcher) can contribute to ProvideQ. <br>
You can contribute the following aspects:

- **General Ideas:** ... of things that we can implement in the frontend/backend or API.
- **Problem Masks:** requests for algorithmic problems that should be integrated into the website and API.
- **Solver:** implementations, pointers, or ideas to classical or quantum solvers for a specific problem. 
- **Meta-Solver Strategies:** knowledge, facts, or ideas that can be used in a meta-solver strategy.

You can contribute your ideas by (preferably) creating an issue with the "idea" tag in this wiki repo. <br>
Otherwise, you can write an e-mail to provideq@lists.kit.edu. <br>
We are happy about every contribution and appreciate your support! :)

More details on how to contribute to the previously listed aspects are listed below:

## General Ideas:

There is no template for committing general ideas. Just contact us.

## Problem Masks:

If you want to request the addition of a problem mask, please provide the following information:

1. **Problem Name:**
2. **Problem Description:**
3. **Input Format (Optional):**
4. **Output Format (Optional):**
5. **Additional Information (e.g. possible Solver):**

Points 1-4 will influence the visualization in the frontend and API. <br>
Submitting suggestions for input and output formats helps us to include your request in the frontend and API. <br>
In some cases, our toolbox might already support an input format for your problem type. <br>
For instance, we support GML for Graphs, Dimacs for boolean formulas, and extended UVL for feature models. <br>
You could check this beforehand.

When you request the addition of a problem mask, please consider also proposing at least one solver (classical or quantum) for this problem. 

**Example:**
1. **Problem Name:** SAT
2. **Problem Description:** For a given Boolean formula, this algorithm checks if an interpretation satisfies it.
3. **Input Format (Optional):** Dimacs Standard
4. **Output Format (Optional):** Dimacs Standard
5. **Additional Information (e.g. possible Solver):** 
This solver is slow but easy to use: https://www.sat4j.org/ <br>
This python solver is super cool: https://pysathq.github.io/

## Solver:

If you want to contribute a solver, please provide the following information:

1. **Solves Problem:**
2. **Programming Language & Requirements:** 
3. **Input Format:**
4. **Output Format:**
5. **Additional Information:**
6. ... code of the solver ...

Please make sure that the solved problem is already included in the toolbox. <br>
You can check our website (https://provideq.kit.edu) to see which problems are currently supported. <br>
In points 2 and 3, please describe (in detail) the input and output formats your solver uses; and how the solver can be used programmatically (e.g. python library, terminal call with parameters, ...). <br>
In point 4, you can include information about the performance of the solver that is relevant to meta-solver strategies. For instance, your solver is fast when specific characteristics of an input are given.

**Example:**
1. **Solves Problem:** SAT
2. **Programming Language & Requirements:** Implemented in Python 3, requires the *pysat* library.
3. **Input Format:** Uses the Dimacs Standard. The solver can be called via the terminal. 
Call the main and pass the absolute path to a dimacs file as an argument. 
4. **Output Format:** Given the Dimacs Standard as a String
5. **Additional Information:** My solver uses the Schöning Algorithm to solve the formula. For 3-SAT formulas, it has the runtime ....
Any other SAT formula that is not in 3-SAT will be transformed to a 3-SAT first. In this case, our algorithm is very slow and should not be used. 
6. GitHub Repo of my solver: https://example.github./blablabla (do not click, its just an example)

## Meta-Solver Strategies

There is no template for submitting anything regarding meta-solver strategies. You provide us a nice overview of the information that you want to contribute. Preferably, you also include sources for your knowledge. 