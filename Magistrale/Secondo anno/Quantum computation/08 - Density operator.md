We have formulated quantum mechanics using the language of state vectors.

An **alternate formulation is possible** using a tool known as the **density operator** or _density matrix_.

This alternate formulation is _mathematically equivalent to the state vector_ approach, but it provides a much more convenient language for thinking about some commonly encountered scenarios in quantum mechanics.

### Ensembles of quantum states
State vectors describe a system whose state is known exactly.

Often we only know "the system is in state $\lvert\psi_i\rangle$ with probability $p_i$", this is called an **ensemble** $\{p_i,\lvert\psi_i\rangle\}$.
$$\rho \equiv \sum_i p_i\,\lvert\psi_i\rangle\langle\psi_i\rvert$$
It is a probability-weighted average of the outer products, so it packs the whole ensemble into one matrix, it is also called the **density matrix**.


> [!Example]
>A qubit that $\lvert 0\rangle$ with probability $1/2$ and $\lvert 1\rangle$ with probability $1/2$ has:
>$$
>\rho = \frac{1}{2}
>\begin{pmatrix}
>1 & 0 \\
>0 & 0
>\end{pmatrix}
>+
>\frac{1}{2}
>\begin{pmatrix}
>0 & 0 \\
>0 & 1
>\end{pmatrix}
>= \frac{I}{2}
>$$

The density operator language is _equivalent to the state vector one_, it is just more convenient for some problems.

#### Evolution
If each $\lvert\psi_i\rangle\to U\lvert\psi_i\rangle$, then:
$$\rho \;\longrightarrow\; U\rho U^\dagger$$

#### Measurement
For measurement operators $M_m$ (the mathematical description of a measurement with outcomes $m$):

**Probability of outcome** $m$: $$p(m)=\mathrm{tr}\big(M_m^\dagger M_m\,\rho\big)$$
**State after outcome** $m$:
$$\rho_m=\frac{M_m\rho M_m^\dagger}{\mathrm{tr}(M_m^\dagger M_m\rho)}$$

**If we don't know the outcome** (the measurement happened, but the result was lost), we know "it was outcome $m$ with probability $p(m)$, for some $m$".

That is an ensemble of states $\rho_m$, and an ensemble is exactly what a density operator describes, so we combine them with the mixture rule from earlier, $\rho=\sum_i p_i\rho_i$:
$$  
\rho'=\sum_m p(m)\,\rho_m  
=\sum_m p(m)\,\frac{M_m\rho M_m^\dagger}{p(m)}  
=\sum_m M_m\rho M_m^\dagger 
$$
>This is referred to as _"forgotten measurement"_.
### Pure vs mixed gates
For a **pure state** we know the state exactly, so $\rho=\lvert\psi\rangle\langle\psi\rvert$, and for a **mixed state** we have genuine classical uncertainty, so $\rho$ is a proper mixture of different pure states.

**Purity test**
$\mathrm{tr}(\rho^2)=1$ for a pure state and $\mathrm{tr}(\rho^2)<1$ for a mixed state.
>Some books authors say "mixed state" to mean "pure or mixed".

### Intrinsic characterization
$\rho$ is a density operator of some ensemble iff:
- **Trace condition**: $\mathrm{tr}(\rho)=1$
- **Positivity condition**: $\rho$ is a positive operator

**Consequence**: we can define a state as "a positive operator with trace one" and _restate the [[00 - Postulates of quantum mechanics|postulates]] without state vectors_.

| Postulate             | Density operator version                                                                                            |
| --------------------- | ------------------------------------------------------------------------------------------------------------------- |
| **State**             | $\rho$ positive, $\mathrm{tr}\rho=1$, mixtures: $\sum_i p_i\rho_i$                                                  |
| **Evolution**         | $\rho'=U\rho U^\dagger$                                                                                             |
| **Measurement**       | $p(m)=\mathrm{tr}(M_m^\dagger M_m\rho)$, post-state $\dfrac{M_m\rho M_m^\dagger}{p(m)}$, $\sum_m M_m^\dagger M_m=I$ |
| **Composite systems** | $\rho_1\otimes\rho_2\otimes\dots\otimes\rho_n$                                                                      |

### Different ensembles can give the same $\rho$
Assuming that the eigenvectors and eigenvalues of $\rho$ are "the" ensemble.

For the following:
$$\rho=\tfrac34\lvert0\rangle\langle0\rvert+\tfrac14\lvert1\rangle\langle1\rvert,$$

It's tempting to say "$\lvert0\rangle$ with probability $3/4$, $\lvert1\rangle$ with probability $1/4$", but take:
$$  
\lvert a\rangle=\sqrt{\tfrac34}\lvert0\rangle+\sqrt{\tfrac14}\lvert1\rangle,\qquad  
\lvert b\rangle=\sqrt{\tfrac34}\lvert0\rangle-\sqrt{\tfrac14}\lvert1\rangle
$$

each with probability $1/2$.

The cross terms cancel and we get exactly the same $\rho$, so this ensemble is just one of many.

### The reduced density operator
If two systems $A$ and $B$ are in a joint state $\rho^{AB}$, what is the state of $A$ alone?

The answer is given by the **partial trace**:
$$  
\rho^A\equiv\mathrm{tr}_B(\rho^{AB}),\qquad  
\mathrm{tr}_B\big(\lvert a_1\rangle\langle a_2\rvert\otimes\lvert b_1\rangle\langle b_2\rvert\big)=\lvert a_1\rangle\langle a_2\rvert\;\langle b_2\vert b_1\rangle  
$$
extended linearly.
>In words: for each term, take the ordinary trace of the $B$ part and keep the $A$ part.

**Sanity check (product state)**
We expect that: $\mathrm{tr}_B(\rho\otimes\sigma)=\rho\,\mathrm{tr}(\sigma)=\rho$.

>[!example] Key example: Half of a Bell state
>For
>
>$$
>\lvert\psi\rangle=\frac{\lvert00\rangle+\lvert11\rangle}{\sqrt2}
>$$
>
>The density matrix is
>
>$$
>\rho=\frac12\big(
>\lvert00\rangle\langle00\rvert
>+\lvert11\rangle\langle00\rvert
>+\lvert00\rangle\langle11\rvert
>+\lvert11\rangle\langle11\rvert
>\big)
>$$
>
>Tracing out qubit 2, the cross terms vanish because $\langle0\vert1\rangle=0$, and we get
>
>$$
>\rho^1=\frac12\big(
>\lvert0\rangle\langle0\rvert
>+\lvert1\rangle\langle1\rvert
>\big)=\frac I2
>$$
>
>Since
>
>$$
>\mathrm{tr}\big((I/2)^2\big)=\frac12<1
>$$
>
>this is a **mixed** state.

**Main takeaway** (from the previous example)
The whole system is in a perfectly known pure state, yet each part is maximally uncertain, this is a hallmark of _entanglement_. 

>[!Info] Why the partial trace and nothing else?
>1. A measurement of observable $M$ on A alone corresponds to $M\otimes I_B$ on the whole system (it does nothing to B)
>
>2. Any valid "state of A" must give the same averages as the whole system:
>
>   $$\mathrm{tr}(M\rho^A)=\mathrm{tr}\big((M\otimes I_B)\rho^{AB}\big)$$
>
>3. The partial trace satisfies this, and it is the only map that does. Expanding in a basis of Hermitian operators shows the map is completely determined by this condition
>
>So the partial trace is forced on us by physical consistency, not just a convention.

