Let's recall the [[Catene di Markov#Random walk|classic random walk]] on a line: we start at $0$, toss a fair coin, and step left or right.

It is **Markovian**: the next step depends only on where we are now, after $t$ steps:
$$P(x,t) = 2^{-t}\binom{t}{\frac{t+x}{2}}$$

This counts the sequences of tosses that end at $x$, divided by all $2^t$ sequences.
>For large $t$ it looks like a _bell curve_ with variance $t$, so we are typically about $\sqrt{t}$ away from the start.

### Quantum walk on a line
The coin is now a quantum state, and each step has two parts.

**Coin** (Hadamard)
$$C|L\rangle = \tfrac{|L\rangle+|R\rangle}{\sqrt2}, \qquad C|R\rangle = \tfrac{|L\rangle-|R\rangle}{\sqrt2}$$

**Shift**
$$S|x\rangle|L\rangle = |x-1\rangle|L\rangle, \qquad S|x\rangle|R\rangle = |x+1\rangle|R\rangle$$

>So $t$ steps are $(S(I\otimes C))^t$.

We **measure only at the end**, measuring at every step would destroy the interference and give us the classical walk.

Starting from $|0\rangle|L\rangle$:
$$\text{Step 1: } \tfrac{1}{\sqrt2}\big(|{-1}\rangle|L\rangle + |1\rangle|R\rangle\big)$$ $$\text{Step 2: } \tfrac12\big(|{-2}\rangle|L\rangle + |0\rangle|R\rangle + |0\rangle|L\rangle - |2\rangle|R\rangle\big)$$ $$\text{Step 3: } \tfrac{1}{2\sqrt2}\big(|{-3}\rangle|L\rangle + |{-1}\rangle|R\rangle + 2|{-1}\rangle|L\rangle - |1\rangle|L\rangle + |3\rangle|R\rangle\big)$$
At step 3, two contributions to $|1\rangle|R\rangle$ cancel ($+1-1=0$), while two contributions to $|{-1}\rangle|L\rangle$ add up.

Classical vs quantum distribution of position after $t$ steps:
![[Distribution of position after t steps in random walk.png|417]]

|Position|-3|-1|1|3|
|---|---|---|---|---|
|Classical|1/8|3/8|3/8|1/8|
|Quantum|1/8|5/8|1/8|1/8|


The **quantum walk spreads much faster**: the typical distance grows like $t$ instead of $\sqrt t$ (variance $t^2$ instead of $t$).

### Walks on graphs
Let's take a graph where every vertex has $d$ neighbors, **classically**, $p^{(t+1)} = \frac1d A\, p^{(t)}$. 

Here $p$ is the list of probabilities per vertex, and $A$ is the adjacency matrix (1 where there is an edge, 0 otherwise).

In the **quantum version**, the coin has $d$ values ("which edge do I take?"), and $S|v\rangle|i\rangle = |N(v,i)\rangle|i\rangle$, where $N(v,i)$ is the $i$-th neighbor of $v$.
The edge labelling must ensure that two different states never land on the same one, so that $S$ is reversible.

The usual choice for $C$ is the **Grover coin**, with $\frac2d - 1$ on the diagonal and $\frac2d$ elsewhere.
>In words: each new amplitude is _twice the average minus the old value_.

A quantum walk **never settles into a steady distribution**, because reversible operations keep it oscillating.

### The hypercube
In a [hypercube](https://en.wikipedia.org/wiki/Hypercube_graph), vertices are $n$-bit strings, connected if they differ in one bit, and the goal is to get from $00\ldots0$ to $11\ldots1$.
![[hypercube graph.png]]

**Classical**
Track only $k$, the number of 1s, we go to $k-1$ with probability $k/n$ and to $k+1$ with probability $1-k/n$.
We are always pushed back toward the middle, so reaching the far end takes _exponential_ time (at least $2^n-1$).

**Quantum**
After about $\frac{\pi}{2}n$ steps we are at $11\ldots1$ with probability close to 1.
That is _linear_ time, the number of steps must have the same parity as $n$, since each step flips exactly one bit.

**Why it can be analyzed**
By symmetry, all vertices with the same $k$ can be grouped together. $|v_k,L\rangle$ is the equal mix of "weight $k$, about to flip a 1". $|v_k,R\rangle$ is the same for flipping a 0.
This shrinks $n2^n$ states to just $2n$, giving a walk on a line where the coin depends on $k$.

### Algorithms based on quantum walks

**Search**: find the one marked string among $N=2^n$. 

1. Walk on the hypercube, starting in a superposition of all vertices
2. Use the Grover coin on unmarked vertices and a different coin on the marked one

This perturbation makes amplitude pile up on the marked vertex after about $\sqrt{N}$ steps, versus about $N$ checks classically.

**Element distinctness**: are there duplicates among $N$ elements?

Classically we need about $N$ reads.
The quantum walk moves over subsets of size $M$ (or $M+1$), keeping their values in memory:
1. Loading the first subset costs $M$ queries
2. Each step swaps elements, so we only need to query what changed
3. A vertex is "marked" if its subset contains a duplicate

With $M=N^{2/3}$, the total is $O(N^{2/3})$ queries, which is optimal, the price is memory for $N^{2/3}$ elements.

The same technique helps with _triangle finding_ ($O(n^{1.3})$) and _checking whether $A\times B=C$_ ($O(n^{5/3})$).

---

### Representing a graph as matrices
To run a walk on a graph $G = (V, E)$, we first turn the graph into grids of numbers (matrices):

- **Adjacency matrix ($A$)**: entry $a_{ij} = 1$ if nodes $i$ and $j$ are connected, and $0$ otherwise
- **Degree matrix ($D$)**:  diagonal matrix where $d_{ii}$ is the number of neighbors (degree) of node $i$
- **Laplacian matrix ($L = D - A$)**: captures how connected each node is relative to its neighbors
- **Normalized Laplacian ($\tilde{L} = D^{-1/2}(D - A)D^{-1/2}$)**: scaled version of the Laplacian so that nodes with many connections don't dominate the math

**Eigendecomposition ($M = \Phi \Lambda \Phi^T$)**
We can think of this as factoring a graph matrix into its fundamental "frequencies" or "modes."

$\Lambda$ is a diagonal matrix of  _eigenvalues_ ($\lambda_1, \lambda_2, \dots$), and $\Phi$ is a matrix whose columns are the corresponding _eigenvectors_ ($\phi_1, \phi_2, \dots$).
>This decomposition is the main trick used to compute the formulas in the following sections.

### From discrete-time to continuous-time walks
We previously said that a walker flips a coin and takes discrete steps $t = 1, 2, 3, \dots$.

In a **continuous-time** walk, there is no coin, the walker flows smoothly across the graph over continuous time $t$.

| Feature                   | Classical Continuous-Time Walk                                                                   | Continuous-Time Quantum Walk (CTQW)                                                                                                        |
| ------------------------- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ |
| **State representation**  | Real-valued probabilities $p(t)$ summing to $1$                                                  | Complex-valued amplitudes $\vert{}\psi_t\rangle = \sum_{u \in V} \alpha_u(t)\vert{}u\rangle$ with $\sum_u \vert{}\alpha_u(t)\vert{}^2 = 1$ |
| **Differential equation** | Heat equation: $\frac{d}{dt}p(t) = -L p(t)$                                                      | Schrödinger equation: $\frac{d}{dt}\vert{}\psi_t\rangle = -i A \vert{}\psi_t\rangle$                                                       |
| **Solution at time $t$**  | $p(t) = e^{-Lt} p(0)$                                                                            | $\vert{}\psi_t\rangle = e^{-iAt} \vert{}\psi_0\rangle = \Phi e^{-i\Lambda t} \Phi^T \vert{}\psi_0\rangle$                                  |
| **Behavior**              | Irreversible, ergodic, settles into a stationary distribution (like [[01 - PageRank\|PageRank]]) | Reversible, non-ergodic, oscillates forever due to wave interference (no limiting distribution)                                            |

This matters for algorithms because quantum amplitudes are complex numbers, different paths can cancel out (destructive interference) or add up (constructive interference).

On graphs with high symmetry, like the **hypercube** or [glued binary trees](https://www.gluedtrees.com/) (a graph construction made by taking two binary trees of depth/height $n$ and joining their leaves), this interference cancels out backtracking paths, letting the quantum walker cross the graph _exponentially faster than a classical walker_.

![[Glued binary tree.png|457]]

### Density operators & von neumann entropy
To compare two quantum walks or measure the "complexity" of a graph, we introduce two tools from quantum information theory.

**Density Operator ($\rho$)**
Instead of a single pure quantum state $\vert{}\psi\rangle$, imagine a probabilistic mix (ensemble) of states $\vert{}\psi_i\rangle$ each occurring with probability $p_i$, we package that into a matrix:
$$\rho = \sum_i p_i \vert{}\psi_i\rangle\langle\psi_i\vert{}$$

For a continuous-time walk, it evolves as $\rho_t = e^{-iAt} \rho_0 e^{iAt}$.
Since a quantum walk never settles down, we take the _time-averaged density matrix_ over $[0, T]$:
$$\overline{\rho}_T = \frac{1}{T} \int_0^T \rho_t \, dt$$
As $T \to \infty$, all the oscillating terms cancel out, leaving a clean static matrix built from the graph's eigenspaces.

**Von Neumann Entropy ($H_N(\rho)$ or $S(\rho)$)**
This is the quantum version of Shannon entropy. If $\lambda_i$ are the eigenvalues of $\rho$, then:
$$S(\rho) = -\operatorname{Tr}(\rho \ln \rho) = -\sum_i \lambda_i \ln \lambda_i$$
It measures how "mixed" or uncertain the state is (a pure state has entropy $0$, a mixed state has entropy $> 0$).

**Graph Entropy**
If we normalize a graph's Laplacian ($L$) or Normalized Laplacian ($\tilde{L}$) so its diagonal sums to $1$, it becomes a valid density matrix.

Its Von Neumann entropy acts as a _structural complexity measure_.

Because computing exact eigenvalues is slow on big graphs, we use **quadratic approximations** that depend only on node degrees:
-  For $L$: adding edges between _low-degree_ nodes increases entropy the most
- For $\tilde{L}$: connecting _high-degree_ nodes increases entropy

### Quantum graph kernels
In machine learning, **graph kernels** let us feed graphs into vector-based algorithms (like [[03 - Support vector machines|SVMs]]) by defining a similarity score between two graphs $G_1$ and $G_2$.

**Quantum Jensen-Shannon divergence ($D_{JS}$)**
Measures how distinguishable two density matrices $\rho$ and $\sigma$ are (bounded between $0$ and $1$):
$$D_{JS}(\rho, \sigma) = H_N\!\left(\frac{\rho + \sigma}{2}\right) - \frac{1}{2}H_N(\rho) - \frac{1}{2}H_N(\sigma)$$

**Detecting symmetries with anti-phase walks**
If we start two walks in _in-phase_ ($\vert{}\psi_0^+\rangle = \frac{\vert{}u\rangle + \vert{}v\rangle}{\sqrt{2}}$) and _anti-phase_ ($\vert{}\psi_0^-\rangle = \frac{\vert{}u\rangle - \vert{}v\rangle}{\sqrt{2}}$), destructive interference kills the amplitude along symmetry axes.

If nodes $u$ and $v$ are symmetrically placed, their average density matrices have maximum divergence: $D_{JS}(\rho_T, \sigma_T) = 1$.

**The alignment problem & alignment-less kernel**
Directly comparing $\overline{\rho}_T^{G_1}$ and $\overline{\rho}_T^{G_2}$ requires knowing which node in $G_1$ maps to which node in $G_2$ (a hard combinatorial problem).

To avoid this, we merge $G_1$ and $G_2$ into a single superstructure, run an in-phase walk and an anti-phase walk across the merged graph, and compute their $D_{JS}$.
- If $G_1$ and $G_2$ are isomorphic (identical structure), the symmetry is maximal and the kernel value is $1$
- Using the Graph Laplacian as the Hamiltonian, this kernel measures _co-spectrality_ (shared eigenvalues) and is guaranteed to be positive-definite (a requirement for valid ML kernels)

