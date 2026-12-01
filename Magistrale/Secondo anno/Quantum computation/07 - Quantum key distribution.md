Quantum key distribution (QKD) is a protocol which is _provably secure_, by which
private key bits can be created between two parties over a **public channel**, and its security rests only on the laws of physics.

The only requirement is that the qubit _channel's error rate stays below a threshold_.

The idea is that Eve **cannot learn anything** from the qubits without disturbing them:
1. She _can't copy them_ ([[02 - Quantum gates#Can we copy qubits?|no-cloning theorem]])
2. _Distinguishing_ non-orthogonal states necessarily _disturbs them_

**Proof: information gain implies disturbance**
Eve wants to learn whether the state is $|\psi\rangle$ or $|\varphi\rangle$ (non-orthogonal).

Any measurement can be modeled as a unitary interaction with an auxiliary qubit system (an _ancilla_) that starts in a standard state $|u\rangle$.

Suppose she does not disturb the states:
$$|\psi\rangle|u\rangle \to |\psi\rangle|v\rangle, \qquad |\varphi\rangle|u\rangle \to |\varphi\rangle|v'\rangle$$
She wants $|v\rangle \neq |v'\rangle$, because then the ancilla "remembers" which state it was.
But unitaries preserve inner products, so taking the inner product of the two left sides and of the two right sides gives:
$$\langle v|v'\rangle\langle\psi|\varphi\rangle = \langle u|u\rangle\langle\psi|\varphi\rangle \;\Rightarrow\; \langle v|v'\rangle = \langle u|u\rangle = 1$$
>We divided by $\langle\psi|\varphi\rangle \neq 0$, which is where non-orthogonality is used.

Two normalized vectors with inner product $1$ are identical, so $|v\rangle = |v'\rangle$ and Eve learns nothing.

So **any information gain must change at least one of the states**, and _that change is detectable_.

#### How it's used
Alice and Bob send non-orthogonal states and sacrifice some **check qubits**, randomly mixed in with data qubits, to measure the disturbance.

This bounds the noise or eavesdropping on the data qubits too, then they apply reconciliation and privacy amplification.

The maximum tolerable error rate is set by how good those two procedures are.

### The BB84 QKD protocol
Alice encodes classical bits into one of four states, where the bit $a_k$ is the data and the bit $b_k$ chooses the basis:

|$a_k b_k$|State|Basis|
|---|---|---|
|00|$\lvert 0\rangle$|$Z$|
|10|$\lvert 1\rangle$|$Z$|
|01|$\lvert +\rangle$|$X$|
|11|$\lvert -\rangle$|$X$|

The four states are not all mutually orthogonal, so no measurement can identify them all perfectly.

1. **Alice picks $(4+\delta)n$ random data bits** $a$ and random basis bits $b$.

2. **She encodes each qubit** following the table above and sends them all to Bob (e.g. she encodes each data bit as $\{|0\rangle, |1\rangle\}$ if the corresponding bit of $b$ is $0$ or $\{|+\rangle, |−\rangle\}$ if $b$ is $1$).

3. **Bob** receives them, **announces that he received them**, and measures each in a random basis $b'$, getting results $a'$.

4. Only now does **Alice announce $b$**, here the order matters: if Alice revealed $b$ earlier, Eve could measure in the correct basis and go undetected, without $b$, Eve must guess the basis, and a wrong guess disturbs the state Bob receives.

5. **Sifting**: they keep only positions where $b_k = b'_k$ (same basis), so about half of them. There, $a'_k = a_k$ if there's no noise. The extra $\delta$ in $(4+\delta)n$ ensures that at least $2n$ bits remain with overwhelming probability. They keep exactly $2n$.

6. **Check**: Alice picks $n$ of the $2n$ bits at random, and they compare them publicly, if more than $t$ disagree, they **abort**.

7. On the remaining $n$ bits they do reconciliation and privacy amplification to get $m$ key bits.

### The B92 QKD protocol
B92 shows that _two non-orthogonal states are enough_.

1. Alice picks a random bit $a$ and sends $|\psi\rangle = |0\rangle$ if $a=0$, or $|+\rangle$ if $a=1$

2. Bob picks a secret random bit $a'$. If $a'=0$ he measures in the $Z$ basis, and if $a'=1$ in the $X$ basis. His outcome is $b$.

3. Bob **announces $b$** (but not $a'$), then they keep only the cases where $b=1$.

**Why this works**
If $a = a'$ (Bob measures in the basis where Alice's state is an eigenstate), he always gets the "$|0\rangle$ or $|+\rangle$" outcome, so $b = 0$ always.

If $a \neq a'$ (e.g. Alice sent $|0\rangle$ and Bob measures $X$), he gets the "$|-\rangle$" outcome with probability $1/2$, so $b=1$ happens only with probability $1/2$.

So $b=1$ is a conclusive event that implies $a' = 1-a$.
Alice's key bit is $a$ and Bob's is $1-a'$, and these are _perfectly correlated_

>[!Tip] From where the security comes from
>Security comes from the impossibility of perfectly distinguishing non-orthogonal states.
>
>Noise or eavesdropping breaks the perfect correlations, which they can detect.

