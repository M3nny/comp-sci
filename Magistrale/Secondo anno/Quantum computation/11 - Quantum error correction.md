Quantum computers are very fragile: any interaction with the environment ("noise") corrupts the state.

In this chapter we're going to see that we can protect quantum information by **encoding** it redundantly, **detecting** which error happened, and **recovering**, without ever learning or destroying the data itself.

### Classical error correction 
**Binary symmetric channel**: each transmitted bit is flipped with probability $p$.
![[Binary symmetric channel.png]]

**Repetition code**: send each bit three times.
$$0\to 000,\qquad 1\to 111$$
The receiver uses _majority voting_, it fails only if 2 or 3 bits flip:
$$p_e = 3p^2(1-p)+p^3 = 3p^2-2p^3$$
This beats sending the bit unprotected ($p_e<p$) exactly when $p<1/2$.
The key idea is **redundancy**.

### Why this is hard for qubits
There are three main obstacles for what it concerns qubits:
- **No-cloning**: we can't copy an unknown quantum state, so we can't make "three copies of $|\psi\rangle$"
- **Continuous errors**: a qubit can be disturbed by any tiny rotation, not just "flipped or not", it seems we'd need infinite precision to fix that
- **Measurement destroys information**: looking at the qubits to check for errors collapses the superposition


### The three-qubit bit-flip code
**Noise model**: with probability $p$, $X$ is applied to a qubit.

**Encoding**
$$a|0\rangle+b|1\rangle \;\longrightarrow\; a|000\rangle+b|111\rangle$$
$|000\rangle=|0_L\rangle$ and $|111\rangle=|1_L\rangle$ are the "logical" 0 and 1.

![[Encoding circuit for the three qubit bit flip code.png]]

The circuit uses two CNOT gates.

**Error correction in two steps**
1. _Syndrome diagnosis_: measure which error happened, not what the state is.

For this diagnosis we have four projectors:

|Projector|Meaning|
|---|---|
|$P_0=\lvert000\rangle\langle000\rvert+\lvert111\rangle\langle111\rvert$|no error|
|$P_1=\lvert100\rangle\langle100\rvert+\lvert011\rangle\langle011\rvert$|flip on qubit 1|
|$P_2=\lvert010\rangle\langle010\rvert+\lvert101\rangle\langle101\rvert$|flip on qubit 2|
|$P_3=\lvert001\rangle\langle001\rvert+\lvert110\rangle\langle110\rvert$|flip on qubit 3|

If qubit 1 flipped, the state is $a|100\rangle+b|011\rangle$.
It lies entirely in the subspace of $P_1$, so the outcome is certain and **the state is not disturbed**.
The outcome says nothing about $a$ and $b$, and that is why the superposition survives.

2. **Recovery**: apply $X$ again to the qubit indicated by the syndrome

**Equivalent view with parity checks**
Measure the observables $Z_1Z_2$ and $Z_2Z_3$.
Each gives $\pm1$: $+1$ if the two qubits are equal, $-1$ if they differ.
>$Z$ is the phase flip: $Z(a|0\rangle+b|1\rangle)=a|0\rangle-b|1\rangle$.

|$Z_1Z_2$|$Z_2Z_3$|Diagnosis|
|---|---|---|
|$+1$|$+1$|no flip|
|$-1$|$+1$|qubit 1 flipped|
|$+1$|$-1$|qubit 3 flipped|
|$-1$|$-1$|qubit 2 flipped|

Both codewords $|000\rangle$ and $|111\rangle$ give the same parity results, so the measurement cannot tell $a|000\rangle$ from $b|111\rangle$, it only reveals the error.

It fails only if $\ge 2$ qubits flip, so again $p_e=3p^2-2p^3$, which is an improvement for $p<1/2$.

**Fidelity (a better way to measure quality)**
The fidelity $F=\sqrt{\langle\psi|\rho|\psi\rangle}$ measures how close the actual state $\rho$ is to the ideal state $|\psi\rangle$ ($F=1$ is perfect).

It matters because some states are hurt by an error more than others (e.g. $X$ doesn't change $|+\rangle$ at all but turns $|0\rangle$ into $|1\rangle$).
- Without a code, the worst-case fidelity is $\sqrt{1-p}$
- With the code, it is at least $\sqrt{1-3p^2+2p^3}$
>Same conclusion: better when $p<1/2$.

### The three-qubit phase-flip code
There is no classical analogue of phase flips, but there is a trick. In the $|+\rangle,|-\rangle$ basis, $Z$ swaps $|+\rangle\leftrightarrow|-\rangle$, so it acts like a bit flip.

So use the same code in that basis:
$$|0_L\rangle=|{+}{+}{+}\rangle,\qquad |1_L\rangle=|{-}{-}{-}\rangle$$
- **Encoding**: bit-flip encoding, then a Hadamard on each qubit
- **Syndrome**: measure $X_1X_2$ and $X_2X_3$ (the Hadamard-conjugated $Z_1Z_2$, $Z_2Z_3$), these _compare the signs_ of neighbouring qubits
- **Recovery**: e.g. to fix qubit 1, apply $HXH = Z$ on it

The two channels are **unitarily equivalent** (one becomes the other by conjugating with $H$), so all performance results carry over.

### The Shor code
It is used to protect against **arbitrary errors** on one qubit, using 9 qubits.

The idea is **concatenation**: encode with the phase-flip code, then encode each of those three qubits with the bit-flip code.
$$|0_L\rangle=\frac{(|000\rangle+|111\rangle)(|000\rangle+|111\rangle)(|000\rangle+|111\rangle)}{2\sqrt2},\quad |1_L\rangle=\frac{(|000\rangle-|111\rangle)(|000\rangle-|111\rangle)(|000\rangle-|111\rangle)}{2\sqrt2}$$

- **Bit flips**: within each block of 3, compare qubits ($Z_1Z_2$, $Z_2Z_3$, etc.) and fix as before
- **Phase flips**: a $Z$ on any qubit of a block flips the sign of that block, compare the signs of blocks 1 vs 2 and 2 vs 3 (this equals measuring $X_1X_2X_3X_4X_5X_6$ and $X_4X_5X_6X_7X_8X_9$), then fix the odd block (e.g. applying $Z_1Z_2Z_3$)
- **Both at once** ($ZX$ on a qubit): the two procedures fix each part independently

#### Why arbitrary errors are corrected (discretization)
Any error on qubit 1 is described by operation elements $E_i$ (matrices).

Any $2\times2$ matrix can be written as a combination of the four Pauli matrices:
$$E_i = e_{i0}I+e_{i1}X_1+e_{i2}Z_1+e_{i3}X_1Z_1$$

So the corrupted state $E_i|\psi\rangle$ is a **superposition** of four possibilities: no error, bit flip, phase flip, both.

The syndrome measurement **collapses** this superposition to exactly one of them, and we know how to undo each.

The continuum of errors is thus handled by correcting only a **discrete** set.

If noise hits several qubits, two ideas apply:
- If noise is independent and weak, single-qubit errors dominate and correction leaves only much smaller higher-order terms
- Otherwise use codes that correct multi-qubit errors

---
### Theory of quantum error-correction
- A **code** is a subspace $C$ of a bigger space, with projector $P$
- Noise is a quantum operation $\mathcal E$ with operation elements $\{E_i\}$ ("the errors")
- Correction is a trace-preserving operation $\mathcal R$ such that for every state $\rho$ in the code:
$$(\mathcal R\circ\mathcal E)(\rho)\propto\rho$$
![[The packing of Hilbert spaces in quantum coding.png]]

The idea is that each error maps the code space to a different subspace.
For correction to work, these subspaces must be:
- **Orthogonal**, so the syndrome measurement can distinguish them
- **Undeformed**, so no information is garbled

#### Quantum error-correction conditions
A correcting $\mathcal R$ exists iff:
$$P E_i^\dagger E_j P=\alpha_{ij}P$$
for some Hermitian matrix $\alpha$ of numbers.

$\alpha_{ij}$ is just a number, not an operator.
So within the code space, the "overlap" of any two errors is the same for every codeword, which means errors can't tell codewords apart.
If they could, the environment would learn about the encoded data.

#### Discretization
If $\mathcal R$ corrects errors $\{E_i\}$, it also corrects any noise whose operation elements are **linear combinations** $F_j=\sum_i m_{ji}E_i$ of them.

Since every single-qubit operator is a combination of $I,X,Y,Z$, to show a code corrects any single-qubit error we only need to check the condition for those four.

>[!Tip]
>Quantum error correction is much more like classical _digital_ correction (finite number of error syndromes) than classical _analog_ correction (infinitely many).

