In this chapter we're going to quantify _how similar two pieces of information are_ (**static measures**) and _how well a process preserves information_ (**dynamic measures**).

The two main static tools that we're going to use are: **trace distance** and **fidelity**.

### Classical distances
Bit strings can be compared with the [[16 - Approximate pattern matching|Hamming distance]].
It depends on labeling, though, and Hilbert space has no natural labels, so we instead compare **probability distributions** $\{p_x\}$ and $\{q_x\}$.

#### Trace distance (classical)
$$D(p_x,q_x)\equiv\frac12\sum_x\lvert p_x-q_x\rvert$$
It is a true **metric** (symmetric, satisfies the triangle inequality).
It ranges from $0$ (identical) to $1$ (completely distinguishable).

>[!Example]
>For $(p,1-p)$ and $(q,1-q)$, the distance is $\lvert p-q\rvert$.
>
>For $(1,0)$ vs. $(1/2,1/2)$:
>
>$$D=\tfrac12\big(\lvert1-\tfrac12\rvert+\lvert0-\tfrac12\rvert\big)=\tfrac12$$

#### Fidelity (classical)
$$F(p_x,q_x)\equiv\sum_x\sqrt{p_xq_x}.$$
This is **not a metric** (identical distributions give $F=1$, not $0$).
It is **large** when the distributions are similar, geometrically, it is the **inner product** of the vectors $(\sqrt{p_x})$ and $(\sqrt{q_x})$, which lie on a unit sphere, so $F=\cos\sigma$ where $\sigma$ is the angle between them.
![[Geometrical representation of fidelity.png|302]]

>[!Example]
>For $(1,0)$ vs. $(1/2,1/2)$:
>
>$$F=\sqrt{1\cdot\tfrac12}+0=\tfrac{1}{\sqrt2}$$

#### Operational meaning
$$D(p_x,q_x)=\max_S\,\big\lvert p(S)-q(S)\big\rvert ,$$
where $S$ ranges over all subsets of outcomes ("events").

Meaning: the trace distance is the best possible gap between the probability of some event under $p$ versus under $q$.

So **it measures how well we can tell the two distributions apart.**
Fidelity has no equally clear operational meaning, but it is mathematically very useful.

#### Dynamic measure as a special case
A random variable $X$ goes through a noisy channel and becomes $Y$.
The natural measure of preserved information is the error probability $p(X\neq Y)$.

Make a copy $\tilde X=X$ first, then compare the perfectly correlated pair $(\tilde X,X)$ with the pair $(\tilde X,Y)$ after the noise, and finally
$$D\big((\tilde X,X),(\tilde X,Y)\big)=p(X\neq Y).$$

So the channel's error probability is a trace distance.

![[Probability of an error in the channel.png|370]]

This matters because there is **no quantum analogue of $p(X\neq Y)$** (no joint distribution over different times).

The quantum version will instead use **entanglement** in place of the classical copy.

---
### Quantum trace distance
$$D(\rho,\sigma)\equiv\frac12\,\mathrm{tr}\lvert\rho-\sigma\rvert,\qquad \lvert A\rvert\equiv\sqrt{A^\dagger A}.$$

$\lvert A\rvert$ is the "absolute value" of a matrix.

For a Hermitian matrix, take its eigenvalues and replace each by its absolute value. 
So $\mathrm{tr}\lvert A\rvert$ is the sum of the absolute values of the eigenvalues.

**Consistency with the classical case**
If $\rho$ and $\sigma$ commute (diagonal in the same basis, with eigenvalues $r_i,s_i$), then
$$D(\rho,\sigma)=D(r_i,s_i),$$
the classical distance between the eigenvalue distributions.

**Qubit picture (Bloch sphere)**
With $\rho=\frac{I+\vec r\cdot\vec\sigma}{2}$ and $\sigma=\frac{I+\vec s\cdot\vec\sigma}{2}$:
$$D(\rho,\sigma)=\frac{\lvert\vec r-\vec s\rvert}{2}.$$

_The trace distance between two qubit states is half the ordinary Euclidean distance between their Bloch vectors_.
The reason is that $(\vec r-\vec s)\cdot\vec\sigma$ has eigenvalues $\pm\lvert\vec r-\vec s\rvert$, so the sum of absolute eigenvalues is $2\lvert\vec r-\vec s\rvert$.

Rotations of the Bloch sphere preserve Euclidean distance, which suggests (and is true) that unitaries preserve trace distance:
$$D(U\rho U^\dagger,U\sigma U^\dagger)=D(\rho,\sigma)$$

**Operational formula**
$$D(\rho,\sigma)=\max_P\ \mathrm{tr}\big(P(\rho-\sigma)\big)$$
maximized over projectors $P$ (or over positive operators $P\le I$).

Meaning: $\mathrm{tr}(P\rho)$ is the probability of getting the outcome "$P$" if the state is $\rho$.
So _the trace distance is the largest possible difference in the probability of a measurement outcome between $\rho$ and $\sigma$_.
>It is the quantum version of $D(p_x,q_x)$.

**Second interpretation
$$D(\rho,\sigma)=\max_{\{E_m\}}D(p_m,q_m),\qquad p_m=\mathrm{tr}(\rho E_m),\ q_m=\mathrm{tr}(\sigma E_m)$$

maximized over all POVMs (general measurements).

So the quantum trace distance is the largest classical trace distance we can get by measuring the two states.
If it is small, no measurement can tell $\rho$ and $\sigma$ apart well.

**It is a metric** since it is symmetric, and $D=0$ iff $\rho=\sigma$, and the _triangle inequality_ is respected: choose the optimal $P$ for $(\rho,\tau)$, then
$$\mathrm{tr}(P(\rho-\tau))=\mathrm{tr}(P(\rho-\sigma))+\mathrm{tr}(P(\sigma-\tau))\le D(\rho,\sigma)+D(\sigma,\tau)$$

#### Quantum operations are contractive
For any **trace-preserving** quantum operation $\mathcal E$:
$$D(\mathcal E(\rho),\mathcal E(\sigma))\le D(\rho,\sigma).$$
_No physical process can make two states easier to distinguish_.

![[Trace-preserving quantum operations cause a contraction on the space of density operators.png|254]]

Noise can only bring states closer together.

The **partial trace** is trace-preserving, so:
$$D(\rho^A,\sigma^A)\le D(\rho^{AB},\sigma^{AB}).$$

As an analogy we can say tat covering part of two paintings makes them harder to tell apart.

![[Less distinguishable objects with partial information.png|650]]

Looking at only a subsystem can only lose distinguishability.

---
### Fidelity
$$F(\rho,\sigma)\equiv\mathrm{tr}\sqrt{\rho^{1/2}\sigma\rho^{1/2}} .$$
It doesn't look symmetric, but it is.
The square root of a positive matrix works as for trace distance: take the square root of each eigenvalue.

**Special cases**
_Commuting states_ ($\rho=\sum r_i\lvert i\rangle\langle i\rvert$, $\sigma=\sum s_i\lvert i\rangle\langle i\rvert$): $$F(\rho,\sigma)=\sum_i\sqrt{r_is_i}=F(r_i,s_i),$$
the classical fidelity of the eigenvalue distributions.

_Pure state vs arbitrary state_: $$F(\lvert\psi\rangle,\rho)=\sqrt{\langle\psi\rvert\rho\lvert\psi\rangle}$$
The fidelity is the square root of the overlap of $\rho$ with $\lvert\psi\rangle$.
If both are pure, this is $\lvert\langle\psi\vert\varphi\rangle\rvert$.



**Fidelity properties**
- _Joint concavity_: $F\big(\sum_ip_i\rho_i,\sum_ip_i\sigma_i\big)\ge\sum_ip_iF(\rho_i,\sigma_i)$
- _Concavity in one argument_: $F\big(\sum_ip_i\rho_i,\sigma\big)\ge\sum_ip_iF(\rho_i,\sigma)$

Mixing states can only make them more similar (higher fidelity on average).

---
### Relationship between trace distance and fidelity
The two measures look very different but are **qualitatively equivalent**.

**Pure states: exact relationship**
For pure states $\lvert a\rangle,\lvert b\rangle$, choose a basis with $\lvert a\rangle=\lvert0\rangle$ and $\lvert b\rangle=\cos\theta\lvert0\rangle+\sin\theta\lvert1\rangle$.
Then $F=\lvert\cos\theta\rvert$ and $D=\lvert\sin\theta\rvert$, so:
$$D(\lvert a\rangle,\lvert b\rangle)=\sqrt{1-F(\lvert a\rangle,\lvert b\rangle)^2}$$
>Same as $\sin^2\theta+\cos^2\theta=1$.

**Mixed states: upper bound on $D$**
Take purifications $\lvert\psi\rangle,\lvert\varphi\rangle$ of $\rho,\sigma$ with $F(\rho,\sigma)=\lvert\langle\psi\vert\varphi\rangle\rvert$.

>[!Info]
>A **purification** is a pure state of a larger system whose partial trace gives $\rho$ (such purifications exist since the partial trace can't increase $D$).

$$D(\rho,\sigma)\le D(\lvert\psi\rangle,\lvert\varphi\rangle)=\sqrt{1-F(\rho,\sigma)^2}.$$

High fidelity implies small trace distance.

**Mixed states: lower bound on $D$**
Pick a POVM $\{E_m\}$ achieving $F(\rho,\sigma)=\sum_m\sqrt{p_mq_m}$, then:
$$\sum_m(\sqrt{p_m}-\sqrt{q_m})^2=2-2F(\rho,\sigma)$$
Also:
$$\sum_m(\sqrt{p_m}-\sqrt{q_m})^2\le\sum_m\lvert\sqrt{p_m}-\sqrt{q_m}\rvert\,\lvert\sqrt{p_m}+\sqrt{q_m}\rvert=\sum_m\lvert p_m-q_m\rvert=2D(p_m,q_m)\le2D(\rho,\sigma).$$

Combining the two gives $1-F\le D$.

**The sandwich**
$$\boxed{\,1-F(\rho,\sigma)\ \le\ D(\rho,\sigma)\ \le\ \sqrt{1-F(\rho,\sigma)^2}\,}$$

- $F\approx1\Rightarrow D\approx0$ (states nearly identical)
- $F\approx0\Rightarrow D\approx1$ (states nearly perfectly distinguishable)

For many purposes we can use either one.

>[!Tip] Channel quality
>The question now is: **how well does a quantum channel $\mathcal E$ preserve a state $\lvert\psi\rangle$?**
>
>This comes up for quantum memories (noise over time) and for quantum communication channels.
>
>The obvious approach is to compare $\lvert\psi\rangle\langle\psi\rvert$ with $\mathcal E(\lvert\psi\rangle\langle\psi\rvert)$ using the static measures above.

