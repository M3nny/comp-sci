A **quantum annealer** is a special purpose quantum computer, it is _not freely programmable_, meaning that we can't write arbitrary circuits, it just hosts a single algorithm: **quantum annealing**, which solves **optimization problems**.

The algorithm was proposed in 1998 (Kadowaki & Nishimori), while the first hardware, **D-Wave**, appeared in 2012, 14 years later.
![[D-Wave.png|383]]
### Simulated annealing
Recall [[06 - Local search#Simulated annealing|simulated annealing]]: we want to minimize an objective function $f(x)$.

Brute force checks all values, but with $N$ binary variables there are $2^N$ combinations, which is impractical.

**Simulated annealing** is a probabilistic heuristic we can picture it as a _ball rolling on the graph of the function_, falling into valleys (local minima):
1. The ball settles in a valley (a local minimum, not necessarily the best)
2. It then gets a "kick" of energy (a _perturbation_), enough to _climb over a hill_ and look for deeper valleys
3. Repeat: the ball explores several valleys and tends to end in a deep one

![[Simulated annealing.png]]

The name comes from metallurgy: slowly cooling a metal lets atoms settle into a low-energy structure.
>In practice the kicks shrink over time ("cooling").

The main weakness is that the ball **needs enough energy to climb** tall, narrow barriers.

### Quantum annealing: tunnelling
Quantum annealing is "the quantum version" of this.

Its key resource is **quantum tunnelling**: a quantum system can **pass through** an energy barrier _instead of climbing_ over it.
![[Quantum tunneling.png]]


Tunnelling is especially **helpful for tall but thin barriers**, which are hard to climb thermally but easy to tunnel through.

### The adiabatic theorem
A physical system stays in its _instantaneous eigenstate_ if the perturbation acts **slowly enough** and there is a **gap** between that eigenvalue and the rest of the Hamiltonian's spectrum.

In plain words: if we change the Hamiltonian slowly and the system starts in its ground state, it **stays in the ground state** of the _current_ Hamiltonian at every moment.

The condition has two parts:
- **slow enough**
- an **energy gap** between the ground state and the first excited state, the smaller the gap, the slower we must go
>This is the same "energy gap" concept from the VQA.

### How quantum annealing works
1. Start with a simple objective function whose **global minimum is known**, then the system is prepared in its ground state
2. **Slowly deform the function** until it becomes the _real objective function_ we want to minimize, with many valleys
3. By the adiabatic theorem, if the change was slow enough, the system **follows the global minimum** during the whole transformation and ends in the **global minimum of the real problem**
4. Measure the qubits: the result is the solution


In practice, real annealers are _noisy and run for a finite time_, so they do not guarantee the true global minimum, and the guarantee needs a not-too-small gap. 
>Results are therefore usually sampled many times, and the best is kept.

To **talk to an annealer** we need:
1. Objective functions
2. Ising model
3. Quadratic Unconstrained Binary Optimization (QUBO) problems
4. Graphs and embedding

#### Objective functions
The energy is a function of the **binary variables** (one per qubit), where lower energy means better solution.

Sometimes any local minimum is an acceptable answer, for other problems only the optimum is.

Everything must be phrased as a **minimization**, this is always mathematically possible, but can be hard.

D-Wave accepts two (equivalent) formats: **Ising Hamiltonians** and **QUBO**.

### Ising model
The Ising Model is a well-known model in statistical mechanics.
Variables are **spins** $s_i\in\{+1,-1\}$ (up/down).

Energy is defined as:
$$E_{\text{Ising}}(s)=\sum_{i=1}^{N}h_i s_i+\sum_{i=1}^{N}\sum_{j=i+1}^{N}J_{i,j}\,s_is_j$$

- $h_i$ are **biases** (a preference for spin $i$ to be $+1$ or $-1$)
- $J_{i,j}$ are **couplings**: they express correlation or anti-correlation between spins $i$ and $j$
    - $J_{ij}<0$: the energy is lower when $s_i=s_j$ (they want to _agree_)
    - $J_{ij}>0$: the energy is lower when $s_i\ne s_j$ (they want to _disagree_)

>[!Info] Link to Max-Cut
>The [[12 - Variational quantum algorithms#Hamiltonian encoding|Max-Cut Hamiltonian]], $\sum_{(i,j)\in E}s_is_j$, is exactly an Ising model with $h=0$ and $J_{ij}=1$ on edges.
>
>A cut edge has $s_is_j=-1$ (low energy), so minimizing the energy maximizes the cut.

#### QUBO
QUBO (Quadratic Unconstrained Binary Optimization) problems are wll known problems in the field of combinatorial optimization.

Variables are $x_i\in\{0,1\}$:
$$f(x)=\sum_i Q_{i,i}x_i+\sum_{i<j}Q_{i,j}x_ix_j\quad\Longleftrightarrow\quad\min_{x\in\{0,1\}^n}x^TQx$$
- $Q$ is an upper-triangular matrix
- **Diagonal** entries are the linear coefficients (note $x_i^2=x_i$ for binary variables, which is why the diagonal acts as linear terms)
- **Off-diagonal** entries are the quadratic coefficients

**QUBO $\leftrightarrow$ Ising** conversion by a change of variables:
$$s_i=2x_i-1,\qquad x_i=\frac{s_i+1}{2}$$
So $x=0\leftrightarrow s=-1$ and $x=1\leftrightarrow s=+1$.

Any mathematical problem can be mapped to QUBO in principle, and QUBO contains NP-hard problems.
>As in VQA, this doesn't mean it is efficient.

QUBO is **unconstrained by definition**, to enforce a constraint, we add a **penalty term** to the objective that is $0$ when the constraint is satisfied and large when violated.

### Graphs and embedding
A **weighted graph** $G=(V,E)$ corresponds **one-to-one** to a QUBO: node weights are the linear terms $Q_{ii}$ and edge weights are the quadratic terms $Q_{ij}$.

The hardware itself is a graph: qubits are nodes and physical couplers are edges.

D-Wave's older topology was the **Chimera graph**: clusters of 8 qubits, sparsely connected to each other.
>The qubits are not all-to-all connected.

**Embedding** are used to map our problem graph onto the hardware graph:
- If we _need more vertices_ than the hardware has: there is _nothing to do_, we must change the problem or the machine
- If we are _missing edges (couplings)_: we can sometimes fix it by _chaining several physical qubits_ to act as one logical variable

![[Quantum annealing problem.png]]

Let's take as an example the problem above: it is a triangle $a,b,c$ with node weights $-1$ and edge weights $2$.

The hardware is a square (0-4, 4-1, 1-5, 5-0), with no triangle.

Solution: represent $b$ by two physical qubits (0 and 5), joined by a strong coupling that forces them to take the same value.
Then $a\to$ qubit 4, $c\to$ qubit 1, and all three required connections exist.

### Real-valued variables
To handle real numbers in a QUBO, write each real variable in a binary expansion:
$$x=c\sum_{i=0}^{n-1}2^i b_i,\qquad b_i\in\{0,1\},\ c\in\mathbb R$$
This costs $n$ qubits per variable and gives only limited precision, these problems are particularly **hard for annealing**.

