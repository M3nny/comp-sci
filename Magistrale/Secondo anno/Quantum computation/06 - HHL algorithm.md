The **Harrow-Hassidim-Lloyd (HHL)** algorithm is used to solve linear system problems with exponential speed-up over the classical methods (e.g. [Gaussian elimination](https://en.wikipedia.org/wiki/Gaussian_elimination) takes $O(N^3)$ steps).

---
#### Small refresher
A matrix $A$ transforms vectors, usually it rotates and stretches them, but some special vectors $|u\rangle$ are only _stretched_:
$$A|u\rangle=\lambda|u\rangle$$
$|u\rangle$ is an **eigenvector** and $\lambda$ the **eigenvalue**.

If $A$ is _Hermitian_ (equal to its conjugate transpose, the case assumed here), its eigenvectors form a perpendicular "alternative coordinate system", and
$$A=\sum_i \lambda_i |u_i\rangle\langle u_i| \qquad\Rightarrow\qquad A^{-1}=\sum_i \lambda_i^{-1} |u_i\rangle\langle u_i|$$
**The core trick of HHL** is that in the eigenvector coordinate system, inverting $A$ just means dividing each coordinate by its eigenvalue.

**Unitary matrices**
Quantum gates are unitary matrices: they preserve length (probabilities still sum to 1) and are reversible.

Given a Hermitian $A$, the matrix $U=e^{iAt}$ is automatically unitary, it has the _same eigenvectors_ as $A$, with eigenvalues $e^{i\lambda_j t}$, which are pure phases.

**Entanglement**
A state like $\frac{1}{\sqrt2}(|00\rangle+|11\rangle)$ can't be split into "qubit 1 state × qubit 2 state".
The qubits are correlated, this matters later, because HHL temporarily entangles registers and must then undo it.

---
### The problem
We want to solve $A\vec x=\vec b$, where $A$ is a known $N_b\times N_b$ Hermitian matrix, $\vec b$ is known, and $\vec x=A^{-1}\vec b$ is unknown.

Here $N_b=2^{n_b}$, so we need only $n_b$ qubits to hold a vector with $N_b$ entries.

**Amplitude encoding**: the entries of $\vec b$ become the amplitudes of a quantum state:
$$|b\rangle=\sum_{j}\beta_j|j\rangle$$
**Goal**: produce the state $|x\rangle\propto A^{-1}|b\rangle$ in the b-register.

Writing $|b\rangle$ in the eigenbasis of $A$ gives $|b\rangle=\sum_j b_j|u_j\rangle$, so
$$|x\rangle=A^{-1}|b\rangle=\sum_j \frac{b_j}{\lambda_j}|u_j\rangle$$
The difficulty is that we don't know the $u_j$ or $\lambda_j$ (finding them is as hard as the original problem), and we can't just "divide" with unitary gates.

HHL gets around both problems.

---
### The three registers

| Register                                                                     | Size         | Role                                                                                   |
| ---------------------------------------------------------------------------- | ------------ | -------------------------------------------------------------------------------------- |
| **b-register**                                                               | $n_b$ qubits | holds $\|b\rangle$, ends up holding $\|x\rangle$                                       |
| **c-register** (clock)                                                       | $n$ qubits   | temporarily stores the eigenvalues as binary numbers, more qubits means more precision |
| **Ancilla** (see: [Ancilla bit](https://en.wikipedia.org/wiki/Ancilla_bit) ) | 1 qubit      | helper used to "inject" the $1/\lambda$ factor                                         |

The convention is little-endian: the rightmost qubit in a ket is the least significant bit, and in the circuit diagrams the top wire is the LSB.

### Algorithm pipeline
Quantum states in the algorithm are labelled $|\Psi_0\rangle,\dots,|\Psi_9\rangle$.
![[HHL circuit.png|599]]
This is the schematic of the HHL quantum circuit flowing from left to right.

The circuit is decomposed into top and bottom portions for clarity.

Note that the lowest qubit in the diagram is the most significant bit (MSB) while the top one is the least significant bit (LSB).

#### 1. State preparation
Load $\vec b$ into the b-register: $|\Psi_1\rangle=|b\rangle|0\ldots0\rangle_c|0\rangle_a$.

#### 2. Extract eigenvalues with QPE
[[05 - Quantum Fourier transform#Quantum phase estimation|QPE]] is a standard subroutine, given a unitary $U$ and one of its eigenvectors, it writes the eigenvalue's phase into a register as a binary number.

**Hadamard gates**
Applied on the clock qubits put them in an equal superposition of all values $|k\rangle$, $k=0,\dots,2^n-1$.

**Controlled-$U^{2^r}$ gates**
With $U=e^{iAt}$ and clock qubit $r$ as the control produce the following effect: if the clock qubit is $|1\rangle$, apply $U^{2^r}$ to the b-register, if the b-register is an eigenvector with $U|u_j\rangle=e^{2\pi i\varphi}|u_j\rangle$, this "kicks back" a phase onto the clock, giving:
$$\frac{1}{2^{n/2}}\sum_{k=0}^{2^n-1}e^{2\pi i\varphi k}|k\rangle$$
**Inverse QFT ([[05 - Quantum Fourier transform#Inverse quantum Fourier transform|iQFT]])**
We remember it as a "frequency detector": the clock register holds a wave with frequency $\varphi$, and the transform turns that into a sharp peak at the basis state $|N\varphi\rangle$ (where $N=2^n$).
>Mathematically, all other terms cancel through _destructive interference_.

Since $\varphi=\lambda_j t/2\pi$, the clock now contains (a scaled version of) the eigenvalue.
The important part is that, because everything is linear, this works on a _superposition_ of eigenvectors simultaneously:
$$|\Psi_4\rangle=\sum_j b_j\,|u_j\rangle\,|\tilde\lambda_j\rangle\,|0\rangle_a,\qquad \tilde\lambda_j=\frac{N\lambda_j t}{2\pi}$$
The b-register and clock are now **entangled**: each eigenvector $|u_j\rangle$ is "tagged" with its own eigenvalue, thus we never needed to know the $u_j$ explicitly.

>[!Info] Simplification
>We choose $t$ so that the $\tilde\lambda_j$ are integers.
>
>This is a simplification: in general the encoding is only approximate, and more clock qubits give better accuracy.

#### 3. Controlled rotation of the ancilla
Based on the clock value $\tilde\lambda_j$, rotate the ancilla (using an $R_Y$ gate) so that
$$|0\rangle_a\;\longrightarrow\;\sqrt{1-\frac{C^2}{\tilde\lambda_j^2}}\;|0\rangle_a+\frac{C}{\tilde\lambda_j}\;|1\rangle_a$$
$C$ is a constant, chosen as large as allowed ($C\le\min\tilde\lambda_j$) so that the ancilla is likely to be $|1\rangle$.

The $1/\lambda$ factor is now sitting in the amplitude of the ancilla's $|1\rangle$ branch.

#### 4. Measure the ancilla (post-selection)
Now we measure the ancilla, and if we get $|0\rangle$, we throw the result away and repeat everything, whilst if we get $|1\rangle$, the rest of the state collapses to
$$|\Psi_6\rangle\propto\sum_j \frac{b_jC}{\tilde\lambda_j}\,|u_j\rangle|\tilde\lambda_j\rangle|1\rangle_a$$
This looks like $|x\rangle=\sum_j\frac{b_j}{\lambda_j}|u_j\rangle$, which is what we wanted, but the clock register is still entangled with the b-register, so we can't read out $|x\rangle$ properly yet.

#### 5. Uncomputation (inverse QPE)
Run QPE backwards: QFT, then the controlled-$U^{-1}$ gates, then Hadamards.

This erases the eigenvalue information from the clock, which returns to $|0\ldots0\rangle$ and disentangles from the b-register (unitary gates are reversible, so this is possible).

The final state is:
$$|\Psi_9\rangle=|x\rangle_b\,|0\ldots0\rangle_c\,|1\rangle_a$$
>[Worked numerical example](https://arxiv.org/pdf/2108.09004).

---
### Takeaways
- $A^{-1}$ is easy in the eigenbasis (divide by $\lambda_j$), HHL does this without knowing the eigenbasis
- **QPE** writes eigenvalues into the clock register, and works on superpositions thanks to linearity
- A **controlled ancilla rotation** turns the eigenvalue $\lambda_j$ into an amplitude $\propto 1/\lambda_j$, and **post-selection** on the ancilla keeps the branch where this worked
- **Uncomputation** removes the entanglement with the clock, leaving $|x\rangle$ in the b-register

This algorithm has a complexity of $O(\log N)$.

>[!Attention]
>The speedup holds only under conditions (sparse, well-conditioned $A$, output used as a quantum state), and _current hardware is too noisy_ to run it beyond toy examples