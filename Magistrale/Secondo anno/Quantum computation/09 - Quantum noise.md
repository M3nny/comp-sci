Until now, systems were **closed**: perfectly isolated, evolving by unitaries.

Real systems are **open**: they _interact with an environment_ (stray charges, heat, etc.).
That **interaction shows up as noise**.

The tool for describing it is the **quantum operation**, a map:
$$\rho' = \mathcal{E}(\rho)$$
It describes a discrete change from initial state to final state, with no explicit time dependence.

### Classical noise
Before jumping into quantum noise, let's make an example of classic noise.

A bit on a hard disk flips with probability $p$.
If $p_0,p_1$ are the initial probabilities of 0 and 1, and $q_0,q_1$ the final ones:
$$\begin{pmatrix}q_0\\q_1\end{pmatrix}=\begin{pmatrix}1-p&p\\p&1-p\end{pmatrix}\begin{pmatrix}p_0\\p_1\end{pmatrix},\qquad \vec q=E\vec p .$$
$E$ is the **evolution matrix** (a table of transition probabilities).
Two requirements make $E\vec p$ a valid probability distribution:
- **Positivity**: all entries of $E$ are $\ge0$
- **Completeness**: each column sums to $1$

**Markov process**
A multi-stage noisy process $X\to Y\to Z$ where each stage's noise comes from an _independent environment_.

The key features (linearity, positivity, completeness) all have quantum analogues:

|Classical|Quantum|
|---|---|
|probability vector $\vec p$|density matrix $\rho$|
|evolution matrix $E$|quantum operation $\mathcal E$|
|columns sum to 1|$\sum_k E_k^\dagger E_k = I$|
|entries $\ge 0$|complete positivity|

### Quantum operations
Two things we already know are quantum operations:
- _Unitary evolution_: $\mathcal E(\rho)=U\rho U^\dagger$
- _Measurement outcome $m$_: $\mathcal E_m(\rho)=M_m\rho M_m^\dagger$ (this is the [[08 - Density operator#Measurement|"forgotten measurement"]])

There are **three equivalent ways** to understand quantum operations:
1. _System coupled to environment_: concrete, physical
2. _Operator-sum representation_: best for calculation
3. _Physically motivated axioms_: most general, abstract
![[Approaches to quantum operations.png|512]]

### View 1: environment model
Treat the **principal system** (our qubits) plus an **environment** as one closed system, evolve them with a unitary $U$, then ignore the environment by taking the _partial trace_:
$$\mathcal E(\rho)=\mathrm{tr}_{\text{env}}\!\Big[\,U\big(\rho\otimes\rho_{\text{env}}\big)U^\dagger\Big]$$

The assumption is that system and environment **start uncorrelated** (a product state $\rho\otimes\rho_{\text{env}}$), which is reasonable because preparing a state wipes out correlations.
>If the system has dimension $d$, an environment of dimension at most $d^2$ is enough to model any quantum operation, and it can start in a pure state.

>[!Example] CNOT interaction with the environment
>A CNOT gate with the system as control and the environment as target, starting in $\lvert0\rangle$.
>
>- If the system is $\lvert0\rangle$, the environment stays $\lvert0\rangle$.
>- If the system is $\lvert1\rangle$, the environment flips to $\lvert1\rangle$.
>
>The environment effectively "records" the system's computational-basis value. The resulting quantum channel is
>
>$$
>\mathcal E(\rho)=P_0\rho P_0+P_1\rho P_1,
>$$
>
>where
>
>$$
>P_0=\lvert0\rangle\langle0\rvert,\qquad
>P_1=\lvert1\rangle\langle1\rvert.
>$$

This previous example represents a measurement whose result is lost.
The off-diagonal terms of $\rho$ are destroyed, this process is called **dephasing**.

### View 2: operator-sum representation
Choose a basis $\lvert e_k\rangle$ for the environment, and let it start in $\lvert e_0\rangle$.

Taking the partial trace means summing over $\langle e_k\rvert\cdots\lvert e_k\rangle$:
$$\mathcal E(\rho)=\sum_k \langle e_k\rvert U\big(\rho\otimes\lvert e_0\rangle\langle e_0\rvert\big)U^\dagger\lvert e_k\rangle=\sum_k E_k\,\rho\,E_k^\dagger$$ $$\boxed{E_k\equiv\langle e_k\rvert U\lvert e_0\rangle}$$
The $E_k$ are called **operation elements** (or Kraus operators).

Each $E_k$ is a matrix acting **only on the system**, so the environment disappears from the description.

**Why assume a pure environment?**
A mixed environment can always be made pure by adding a fictitious extra system (a "purification"), that is why it is no loss of generality.

**Completeness relation**
Requiring $\mathrm{tr}\,\mathcal E(\rho)=1$ for all $\rho$ gives
$$\sum_k E_k^\dagger E_k=I$$
This is the quantum analogue of "columns sum to 1".
Operations satisfying it are _trace-preserving_, if instead $\sum_k E_k^\dagger E_k\le I$, the operation is _non-trace-preserving_, it describes a process where a measurement outcome occurred with probability $<1$.

**Physical interpretation**
Imagine measuring the environment in the basis $\lvert e_k\rangle$ after the interaction, we would get outcome $k$ with:
$$p(k)=\mathrm{tr}(E_k\rho E_k^\dagger),\qquad \rho_k=\frac{E_k\rho E_k^\dagger}{p(k)} ,$$

and averaging gives back $\mathcal E(\rho)=\sum_k p(k)\rho_k$, so: a quantum operation randomly replaces $\rho$ by $E_k\rho E_k^\dagger/p(k)$ with probability $p(k)$.
>This is directly analogous to a classical noisy channel.

If we don't look at the environment, we get the mixture.
>The CNOT example confirms it: $E_0=\lvert0\rangle\langle0\rvert$, $E_1=\lvert1\rangle\langle1\rvert$.

**With a measurement afterwards**
If a measurement $P_m$ is also performed on system plus environment, each outcome $m$ gets its own (non-trace-preserving) operation $\mathcal E_m$, with $\mathrm{tr}[\mathcal E_m(\rho)]=p(m)$ and post-state $\mathcal E_m(\rho)/\mathrm{tr}[\mathcal E_m(\rho)]$.
>The operation elements are $E_{jk}=\sqrt{q_j}\,\langle e_k\rvert P_m U\lvert j\rangle$.

**The converse**
Given any set $\{E_k\}$ with $\sum_k E_k^\dagger E_k=I$, a physical model exists.

Define:
$$U\lvert\psi\rangle\lvert e_0\rangle=\sum_k E_k\lvert\psi\rangle\lvert e_k\rangle .$$
This preserves inner products (thanks to completeness), so it can be extended to a full unitary.

In matrix form, the $E_k$ fill the first block column of $U$, and the other columns are chosen freely to make $U$ unitary.

#### View 3: axiomatic approach
Forget the environment, a quantum operation is a map $\mathcal E$ on density matrices satisfying three axioms:

**A1**
$\mathrm{tr}[\mathcal E(\rho)]$ is the probability that the process happens, so $0\le \mathrm{tr}[\mathcal E(\rho)]\le1$. 

The properly normalized output is $\mathcal E(\rho)/\mathrm{tr}[\mathcal E(\rho)]$.

**A2 (convex linearity)**
$\mathcal E(\sum_i p_i\rho_i)=\sum_i p_i\mathcal E(\rho_i)$.

This holds because mixing inputs should mix outputs.

**A3 (complete positivity)**
$\mathcal E$ must map positive operators to positive operators, and must still do so when applied to just one part of a larger system, i.e. $(\mathcal I\otimes\mathcal E)(A)\ge0$.

##### Why complete positivity
The **transpose** map is positive on one qubit, but apply it to half of the Bell state $(\lvert00\rangle+\lvert11\rangle)/\sqrt2$ and we get a matrix with eigenvalue $-\tfrac12$:

$$\tfrac12\begin{pmatrix}1&0&0&0\\0&0&1&0\\0&1&0&0\\0&0&0&1\end{pmatrix}$$

That is not a valid density matrix (i.e. it would give negative "probabilities").

So entanglement forces the stronger condition of complete positivity.
>Transpose is not a physical operation.

##### The bridge between views
$\mathcal E$ satisfies A1-A3 iff:
$$\mathcal E(\rho)=\sum_i E_i\rho E_i^\dagger,\qquad \sum_i E_i^\dagger E_i\le I$$
The three views are therefore equivalent.

---
### Freedom in the representation
Different sets $\{E_k\}$ can give the same operation.

>[!example] Two different Kraus representations of the same channel
>Considering a single qubit:
>
>- $\mathcal E$: Apply $I$ or $Z$ with probability $\tfrac12$ each, with
>  $$E_1=\frac{I}{\sqrt2},\qquad E_2=\frac{Z}{\sqrt2}.$$
>
>- $\mathcal F$: Measure in the computational basis $\{\lvert0\rangle,\lvert1\rangle\}$ and forget the result, with
>  $$F_1=\lvert0\rangle\langle0\rvert,\qquad F_2=\lvert1\rangle\langle1\rvert.$$
>
>Since
>
>$$
>F_1=\frac{E_1+E_2}{\sqrt2},
>\qquad
>F_2=\frac{E_1-E_2}{\sqrt2},
>$$
>
>the cross terms cancel and $\mathcal F=\mathcal E$.
>
>These are two physically different stories with identical effects on the qubit.

**Theorem (unitary freedom)**: $\{E_i\}$ and $\{F_j\}$ give the same operation iff:
$$E_i=\sum_j u_{ij}F_j$$
for a unitary matrix $u$ (padding the shorter list with zero operators).

This is similar to what we've seen in [[08 - Density operator|density operators]] where different ensembles giving the same $\rho$.

Physically, it comes from applying an extra unitary $U'$ to the environment alone, which cannot affect the system.
>It is important for quantum error correction.

Any operation on a $d$-dimensional system needs at most $d^2$ operation elements.
>For a qubit, $d=2$, so at most 4.

