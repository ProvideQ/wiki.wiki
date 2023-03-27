# Welcome!

Hey, if you are searching for ProvideQ documentation, you are at the right spot! <br>
This wiki contains user guides and (in the future) documentation about the ProvideQ API, Frontend, and Backend. <br>
PS: You can find our tool here --> https://provideq.kit.edu

**See more:** <br>
[**Overview (Poster)**](https://github.com/ProvideQ/wiki/blob/main/wiki-resources/poster/ProvideQ%20Poster.svg): Poster giving a short overview of the project <br>
[**Contribution Guide**](https://github.com/ProvideQ/wiki/wiki/Contribution-Guide): How to contribute to ProvideQ <br>
**[User Guide](https://github.com/ProvideQ/wiki/wiki/User-Guide)** How to use the Frontend (work in progress, planned for April 2023) <br>
**Todo:** How to use the API (planned for April 2023) <br>
**Todo:** Frontend Documentation (planned for Q2 / 2023) <br>
**Todo:** Backend Documentation (planned for Q3 / 2023) <be>

# About ProvideQ

The research in quantum computing is thriving, and constant improvements in quantum hardware, new ideas, and advancements in quantum algorithm engineering bring us closer to the age of practical quantum advantage. 
Pioneer quantum architectures such as *Osprey* by IBM already allow calculations using up to 433 qubits, and architectures with more than 1000 qubits are already planned for this year (2023).
However, increasing qubits numbers are not the only challenge that quantum computation faces. 
Quantum hardware still has to deal with high error rates, and engineering quantum software is challenging.
Developers are missing experience, easy-to-use tools, and ideas for testing, just to name a few issues. 
Additionally, they also have to implement software-sided error correction. 

### Our goal
Our goal for ProvideQ is to make quantum solutions available to a broad audience by designing a toolbox that collects quantum solvers for prominent problems, such as *SAT*, *Vehicle Routing*, *Load Balancing*, and *Production Planning*. 
Additionally, we want to implement a novel **meta-solver strategy** approach that allows us to compare multiple quantum and classical solvers to decide which algorithms can be used to find the most optimal solution to a problem in an efficient way. 
A meta-solver strategy analyzes the input given for a specific algorithmic problem and defines characteristic-dependent rules to predict which solver can best solve the problem. 
The solvers included in ProvideQ include best-practices classical solvers (such as Gurobi) and hybrid quantum solvers (such as Grover and QAOA).

### Current state of the Toolbox (Website)
The ProvideQ toolbox is currently in development. 
It is developed open-source. You find the code inside this GitHub organization (https://github.com/ProvideQ). <be>
We regularly deploy new prototypes. 

Stable versions of ProvideQ are available via:
- provideq.kit.edu (Web)
- api.provideq.kit.edu (API)

Beta versions of ProvideQ are available via:
- beta.provideq.kit.edu (Web)
- betaapi.provideq.kit.edu (API)

Our project goal is ambitious, so different stakeholders contribute to different parts of our tool. 
Following is a list of all ProvideQ partners and their roles:

- **Toolbox Developer:** 
[KIT-TVA](https://tva.kastel.kit.edu/forschung_177.php) <br>
Develop the toolbox (Frontend, Backend, API). Host the website. 
- **Toolbox User:** 
[4flow,](https://www.4flow.de/index.html)
[GAMS](https://www.gams.com/) <br>
Provide use cases, are interested in using Website/API for research and commercial applications.
- **Hybrid Algorithm Developer:** 
[LUH,](https://www.itp.uni-hannover.de/de/ag/osborne) 
[TUBS-ALG,](https://www.ibr.cs.tu-bs.de/users/fekete/)
[TUBS-IAA](http://www.iaa.tu-bs.de/timodewolff/), 
[TUBS-IMO](https://www.tu-braunschweig.de/mo/team/stiller) <br>
Develop the hybrid quantum algorithms that are deployed in our tool. 
- **Meta-Solver Strategy Developers:** 
[GAMS,](https://www.gams.com/)
[KIT-TVA,](https://tva.kastel.kit.edu/forschung_177.php)
[TUBS-ALG,](https://www.ibr.cs.tu-bs.de/users/fekete/)
[UzK](https://qi.uni-koeln.de/) <br>
Develop the meta-solver strategies that are implemented in our tool.

<img src="https://github.com/ProvideQ/wiki/blob/main/wiki-resources/home/ProvideQ%20Stakeholder.svg"  width="70%" height="70%">