In [[11 - Quantum error correction|quantum error correction]] we've discussed how to deal with error in quantum computing, but here's the catch: we can't do that with today's devices, since it needs many extra qubits, which we don't have.

In this chapter we're going to see what useful things we can do with noisy small machines, thus leading to **Variational Quantum Algorithms (VQA)**.

### NISQ devices
**Noisy Intermediate-Scale Quantum (NISQ)** devices have _three limitations_:

|Limitation|Meaning|
|---|---|
|Qubit number|the "width" of the computation|
|Gate fidelity|how accurately each gate acts|
|Coherence time|how long quantum information survives|

**Consequences**:
- _Quantum error correction_ and fault-tolerant computation are _not feasible in the near term
- _Output quality degrades_ with width, number of gates, and depth (the number of sequential layers of gates, i.e. time)
- _Topology matters_: if qubits only interact with neighbours, we need extra gates (e.g. SWAPs) to make distant qubits interact, which adds more noise
- Past a certain size the output is essentially _random_, and even before that it may not beat classical methods

>[!Info] Typical numbers of superconducting hardware
>About 1000 qubits, depth about 100, errors around $10^{-3}$ for 1-qubit gates, $6\times10^{-3}$ for 2-qubit gates, and $3\times10^{-2}$ for measurement.
>
>Note that errors multiply: with 100 layers of gates at ~$10^{-3}$ error each, the overall result is already substantially corrupted.

### Hybrid quantum-classical
Instead of running a whole algorithm on a quantum computer:
- Do **most of the work classically**
- Use the quantum device only for **one expensive subroutine**
- Keep each quantum run **short** (low coherence requirement) and **repeat it many times**

The general recipe is: take a classical algorithm, replace its expensive subroutine with a quantum one.

This gives _heuristics with potential speed-ups_, with no guarantee.

### The mathematical task
Given a **Hermitian matrix** $\mathcal H$ (the _Hamiltonian_), we find its **smallest eigenvalue** (the _ground state energy_).

- A Hamiltonian is just a matrix describing the "energy" of a system
- An **eigenvector** $|v\rangle$ of $\mathcal H$ satisfies $\mathcal H|v\rangle=\lambda|v\rangle$, and $\lambda$ is its energy
- The eigenvector with the smallest $\lambda$ is the **ground state**
- It is the lowest-energy configuration, so this is essentially a _minimization problem_

Variants of this problem are: find the ground state itself, find other eigenvalues, or compute the **expectation value** (the "average energy") of a given state:
$$E(|\psi\rangle)=\langle\psi|\mathcal H|\psi\rangle$$

An important property is: for any state, $\langle\psi|\mathcal H|\psi\rangle \ge \lambda_{\min}$.
So **any state's energy is an upper bound on the ground energy**, and minimizing over states gets us to it.

This is the **variational principle**, and it's why the algorithm is called "variational".

#### Complexity context 
- **BQP**: problems a quantum computer _solves_ efficiently (quantum analogue of [[Teoria della NP completezza#Classe P|P]]).
- **QMA**: problems whose solutions a quantum computer can _verify_ efficiently (quantum analogue of [[Teoria della NP completezza#Classe NP|NP]]), it contains both BQP and NP

 **$k$-local Hamiltonian problem**: find the ground energy of $\mathcal H=\sum_i\mathcal H_i$ where each term acts on at most $k$ qubits.
 >It is **QMA-complete** (like [[Teoria della NP completezza#Il problema CIRCUIT-SAT|k-SAT]] for NP).

So in principle VQA can encode all of NP and BQP, but that doesn't mean it is practical: running time and probability of success may be terrible.
>This has applications in: optimization, quantum chemistry, quantum simulation, many-body physics, quantum machine learning.

### The four steps of VQA
1. **Hamiltonian encoding**: express the problem as "find the ground state of $\mathcal H$"
2. **Energy estimation** (the only quantum part): given copies of $|\psi\rangle$, estimate $\langle\psi|\mathcal H|\psi\rangle$
3. **Ansatz** (German for "educated guess"): choose a family of parametrized states $|\psi(\theta)\rangle$ hoping one member is close to the ground state
4. **Classical optimizer** find the parameters $\theta^*$ minimizing
$$C(\theta)=\langle\psi(\theta)|\mathcal H|\psi(\theta)\rangle$$

The loop is:
1. The classical computer proposes $\theta$
2. The quantum device prepares $|\psi(\theta)\rangle$ and estimates the energy
3. The classical computer updates $\theta$
4. Repeat

---
### Hamiltonian encoding
We're going to use the Max-Cut problem in order to show the four steps of VQA.

Given a graph, split the vertices into two sets $S,T$ so that the number of edges between the sets (the "cut") is as large as possible.

It's [[Teoria della NP completezza#Classe NPC|NP-hard]], with uses in circuit design (VLSI), computer vision, etc.
>A weighted version exists with the same analysis.

**Encoding as energy**
1. Give each vertex a spin $s_v\in\{+1,-1\}$: $+1$ means set $S$, $-1$ means set $T$
2. Define the cost
$$\mathcal H(s)=\sum_{(i,j)\in E}s_is_j$$
3. Each edge contributes $+1$ if its endpoints are in the same set (same sign) and $-1$ if they are in different sets (cut edge), therefore, with $E^C$ the set of cut edges: $$\mathcal H(s)=|E|-2|E^C|$$
4. Maximizing the cut $|E^C|$ is therefore the same as minimizing $\mathcal H$

**Moving to qubits**
Map $+1\to|0\rangle$ and $-1\to|1\rangle$.
The key fact is that the Pauli $Z$ matrix is diagonal:
$$Z=\begin{pmatrix}1&0\\0&-1\end{pmatrix},\qquad Z|x\rangle=(-1)^x|x\rangle$$
so $Z_i\otimes Z_j|x\rangle=(-1)^{x_i+x_j}|x\rangle$.

Hence on a computational basis state $|x\rangle$:
$$\mathcal H=\sum_{(i,j)\in E}Z_i\otimes Z_j\quad\Longrightarrow\quad\langle x|\mathcal H|x\rangle=|E|-2|E^C|$$

The **smallest eigenvalue** of this $\mathcal H$ encodes the **maximum cut**.

Note that this $\mathcal H$ is diagonal, and its eigenvectors are the basis states $|x\rangle$.
Each eigenvector is a candidate partition and the eigenvalue is its (rescaled) cut size.

>[!Info] What we still need
>We still need an efficient way to compute $\langle\psi|\mathcal H|\psi\rangle$, and a way to find the minimum **without searching the whole Hilbert space** (which has dimension $2^n$).

### Energy estimation
1. Decompose $\mathcal H$ into a sum of Pauli strings.
2. Prepare many copies of $|\psi\rangle$.
3. Measure each Pauli term enough times.
4. Combine the results.

**Pauli decomposition**
Any Hermitian operator on $n$ qubits can be written as:
$$\mathcal H=\sum_{i_1,\dots,i_n}c_{i_1\dots i_n}\,P_1^{i_1}\otimes\cdots\otimes P_n^{i_n},\qquad P\in\{I,\sigma_X,\sigma_Y,\sigma_Z\}$$
These tensor products form an **orthonormal basis** for matrices (like $x,y,z$ axes for vectors), with respect to the inner product $\langle A,B\rangle=2^{-n}\mathrm{Tr}(A^\dagger B)$.

So the coefficients are found by "projecting":
$$c_{i_1\dots i_n}=\langle P_1^{i_1}\otimes\cdots\otimes P_n^{i_n},\mathcal H\rangle$$
>Here $\mathrm{Tr}$ is the trace, the sum of the diagonal entries.

Pauli observables have eigenvalues $\pm1$, so each measurement returns $+1$ or $-1$.

>[!example] Example (slide 20)
>$H=\frac1{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}$, the Hadamard matrix.
>
>Computing the four inner products gives $\alpha=\gamma=0$ and $\beta=\delta=\frac1{\sqrt2}$, so
>
>$$H=\tfrac1{\sqrt2}\sigma_X+\tfrac1{\sqrt2}\sigma_Z$$
>
>**Check**:
>
>$$\frac1{\sqrt2}\begin{pmatrix}0&1\\1&0\end{pmatrix}+\frac1{\sqrt2}\begin{pmatrix}1&0\\0&-1\end{pmatrix}=\frac1{\sqrt2}\begin{pmatrix}1&1\\1&-1\end{pmatrix}\quad\checkmark$$

>For Max-Cut the Hamiltonian is already a sum of Pauli strings ($Z_iZ_j$), which is why it's a convenient example.


**Estimating one Pauli observable**
Prepare and measure $N$ times, each outcome is $o_i\in\{+1,-1\}$; the estimate is the sample mean:
$$\bar o=\frac1N\sum_{i=1}^N o_i\approx\langle\psi|P|\psi\rangle$$

By the [[09 - Concentration bounds#Chernoff-Hoeffding|Chernoff-Hoeffding]] inequality, the probability of being off by $\epsilon$ or more shrinks exponentially in $N$.

Requiring accuracy $\epsilon$ with confidence $\delta$ gives:
$$N=O\!\left(\epsilon^{-2}\log\delta^{-1}\right)$$

To halve the error we need 4$\times$ more repetitions.
>This is the same as polling: more samples, more accuracy.

**Total energy**
$$E(|\psi\rangle)=\sum_{i_1\dots i_n}c_{i_1\dots i_n}\langle\psi|P_1^{i_1}\otimes\cdots\otimes P_n^{i_n}|\psi\rangle$$

Total accuracy depends on both the accuracy of each term and _how many terms_ there are.

>[!Info] Why accuracy matters
>Hard problems (NP-complete, QMA-complete) can't be solved in polynomial time by this method either.
>
>They typically have a tiny **energy gap** (the difference between the ground energy and the first excited energy).
>
>To tell them apart we need accuracy finer than the gap, which means a **super-polynomial number of repetitions**.
>
>---
>
>High accuracy is also needed to find a direction to move in the parameter space when gradients are tiny (flat regions), and to see through the noise.

### The ansatz
Searching all states of the Hilbert space is infeasible, so we restrict to a **parametrized circuit**:
$$|\psi(\theta)\rangle=U(\theta)|0\rangle$$
$U(\theta)$ must be NISQ-friendly: short depth, few qubits.

**Hardware-efficient ansatz**
- Generic, works for any Hamiltonian.
- Aims to cover the Hilbert space evenly and produce lots of entanglement
- Built from layers: single-qubit rotations (the parameters are the angles) followed by entangling gates (CNOTs) arranged according to the chip's connectivity

![[Hardware efficient ansatz.png]]

This circuit represents Hadamards, rotations $R(\theta_1..\theta_3)$, a cascade of CNOTs, then rotations $R(\theta_4..\theta_6)$, giving a 6-parameter family on 3 qubits.

**Problem-specific ansatz**
- Built from the problem's own Hamiltonian (examples: unitary coupled cluster, adiabatic-inspired)
- Doesn't cover the space evenly, but hopefully is dense near where the ground state lies
- Theoretically more promising, but not designed for the hardware, so it may be noisier in practice

**Trade-off**
- _Hardware-efficient_: easy to run, but may not contain a good solution
- _Problem-specific_: better chance of a good solution, but harder to run

### Classical optimization
The cost $E(\theta)=\langle\psi(\theta)|\mathcal H|\psi(\theta)\rangle$ is just a function of real numbers $\theta$, computed (noisily) by the quantum device.

Any classical optimizer works:
- Gradient descent
- Monte Carlo methods,
- Nelder-Mead
- COBYLA
- Any other deterministic/stochastic global optimizer
>The result may be a local minimum, not the global one.

