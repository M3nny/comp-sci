
| Paper signature                                  | Consequence for digital signatures                                                                                 |
| ------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------ |
| Physically part of the document                  | The signature must **depend on the document**, so it can't be cut-and-pasted onto another one                      |
| Verified against an official reference signature | Need a mechanism that verifies a signature for **any** document against the **signer's identity** (the public key) |
| Hard to copy                                     | Digital data is trivially copied, so applications like e-commerce need extra **anti-replay** mechanisms            |

Assume everyone knows Bob's public key and only Bob knows his private key:
- **To sign** we need the **private key**
- **To verify** we need the **public key**
>This is the reverse of encryption, where anyone encrypts with the public key and only the owner decrypts.

A **signature scheme** has two functions:
- $\text{Sig}_{SK}(x)$ produces the signature $y$ of message $x$
- $\text{Ver}_{PK}(x,y)\in\{\text{true},\text{false}\}$ checks whether $y$ is valid for $x$

**Requirements**:
- Both are _easy to compute_ given the right key
- _Correctness_: $\text{Ver}_{PK}(x,\text{Sig}_{SK}(x))=\text{true}$
- _Security_: without $SK$, it is computationally infeasible to find any pair $(x,y)$ with $\text{Ver}_{PK}(x,y)=\text{true}$

**Desired properties**:
- _Authenticity_: the origin of the message is correctly identified
- _Non-repudiation_: the sender cannot deny having sent it
- _Integrity_: the message can be modified only by authorized entities

### Naive RSA signature
With $PK=(b,n)$ and $SK=(a,n)$:
$$\text{Sig}_{SK}(x) = D_{SK}(x) = x^a \bmod n$$ $$\text{Ver}_{PK}(x,y)=\text{true} \iff E_{PK}(y) = y^b \bmod n = x$$

**Signing** "decrypts" the message with the private key, while **verifying** "encrypts" the signature with the public key and compares with $x$.

This works because RSA encryption and decryption are the same kind of function and invert each other.

>[!Example]
>$p=7,\ q=13,\ n=91$, $PK=(5,91)$, $SK=(29,91)$, $x=2$.
>
>- $\text{Sig}(2) = 2^{29} \bmod 91 = 32$
>- $\text{Ver}(2,32)$: $32^5 \bmod 91 = 2 = x$

#### Attacks and problems on naive RSA signature
**Existential forgery of a "random" message**
Pick any $y$ and compute $x=E_{PK}(y)$, then $\text{Ver}_{PK}(x,y)$ is true by definition.
The message $x$ is probably meaningless, but this is harmful if the expected message is just a number.

**Multiplicative forgery**
From valid pairs $(x_1,y_1)$ and $(x_2,y_2)$, the pair
$$\big(x_1x_2 \bmod n,\ y_1y_2 \bmod n\big)$$
is also a valid pair, again thanks to the multiplicative property. It is very effective when messages are unformatted numbers.

**Size**
The signature is at least as long as the message, so we send at least twice the data.

**Integrity of long messages**
Messages larger than $n$ must be split into blocks, and then the attacker can remove, reorder or swap blocks.

None of the symmetric encryption modes gives sufficient integrity, so message and signature could be manipulated together.

**Speed**
Asymmetric crypto is much slower than symmetric, so doing many RSA operations per long file is impractical.

---
### Cryptographic hash functions
A hash function $h: X\to Z$ maps an arbitrarily long message to a **fixed-length digest**.

#### Hash-based RSA signature
$$\text{Sig}^h_{SK}(x) = D_{SK}\big(h(x)\big)$$
$$\text{Ver}^h_{PK}(x,y)=\text{true} \iff E_{PK}(y)=h(x)$$

In words: sign the hash of the message with the private key, then to verify, apply the public key to the signature, recompute the hash of $x$, and compare.

**Benefits**
- If the digest is smaller than the modulus, every signature has the same length as $n$ and needs _one RSA operation_ (plus a hash), whatever the size of $x$, this solves the size, block-splitting and speed problems
- The hash also depends on the entire message, which covers integrity

**Forgery in the hash-based scheme**
The earlier forgery becomes: pick a random $y$, compute $E_{PK}(y)$, which now plays the role of the hash value.

To forge a signed message we would need an $x$ with $h(x)=E_{PK}(y)$.
This is why the hash must have _preimage resistance_.

### Security properties of cryptographic hash functions
#### Preimage resistance
Given $z$, it is infeasible to find $x$ with $h(x)=z$.

>[!Example] Example of a bad hash
>$h(x)=x_1\oplus x_2\oplus\dots\oplus x_n$ (XOR of all $k$-bit blocks). Given a digest $z$, preimages are trivial to build:
>- $z$ itself (one block)
>- $z\,\|\,0$ (append a zero block)
>- $z\,\|\,x\,\|\,x$ (append any block twice, since $x\oplus x=0$)
>- $z\,\|\,x\,\|\,y\,\|\,x\oplus y$, and so on

**It blocks the multiplicative forgery**
In the naive scheme, from $(x_1,y_1)$ and $(x_2,y_2)$ the attacker gets a valid signature $y_1y_2 \bmod n$.

Now that signature corresponds to a hash $z=h(x_1)h(x_2) \bmod n$, to exploit it the attacker needs a message $x$ with $h(x)=z$, which is a preimage, and that is infeasible.

#### Second-preimage resistance
Given $x_1$, it is infeasible to find $x_2\neq x_1$ with $h(x_1)=h(x_2)$.

Hashes compress arbitrary messages to fixed length, so collisions must exist.
If $h(x_1)=h(x_2)$ then $\text{Sig}(x_1)=\text{Sig}(x_2)$.

Given a signed $(x_1,y_1)$, an attacker who finds such an $x_2$ has forged a signature on a message of their choice.

#### Collision resistance
It is infeasible to find any two different $x_1\neq x_2$ with $h(x_1)=h(x_2)$.

Why is this needed even though second-preimage resistance exists?

Here the attacker chooses both messages, this is the **"contract" attack**:
1. The attacker prepares two documents that look alike but differ in a crucial detail (e.g. a reasonable price in $x_1$, an outrageous price in $x_2$) with $h(x_1)=h(x_2)$
2. The victim is persuaded to sign the reasonable $x_1$
3. The same signature is valid for $x_2$

**Theorems**
- **Collision resistant $\implies$ second-preimage resistant**
	If we could find a second preimage of a given $x_1$, we would have a collision.

- **Collision resistant $\implies$ preimage resistant**, under the assumption $|X|\ge 2|Z|$
	At least twice as many messages as digests, which is always true for real hashes.

So _collision resistance is the strongest property_, and it implies the other two.

**Theorem 1 and its proof**
Let $h:X\to Z$ be collision resistant with $|X|\ge 2|Z|$, then $h$ is preimage resistant.

**Proof by contrapositive**
If $h$ is not preimage resistant, it is not collision resistant, so suppose an algorithm $\text{Invert}(z)$ breaks preimage resistance, then a Las Vegas algorithm finds a collision:

```
FindCollisions:
    choose a random x1 in X
    z  = h(x1)
    x2 = Invert(z)
    if x1 != x2: output (x1, x2)     # collision found
    else: FAIL
```

- If $x_1\neq x_2$, they have the same hash, so it is a collision
- Failure means $\text{Invert}$ returned exactly $x_1$, so think of the $|Z|$ messages that $\text{Invert}$ returns, one per digest, those are the only "unlucky" starting points, so there are at most $|Z|$ bad cases out of $|X|$:
$$P(\text{success}) \ge \frac{|X|-|Z|}{|X|} \ge \frac{|X|-\tfrac12|X|}{|X|}=\frac12$$
This uses $|Z|\le |X|/2$. So $P(\text{fail})\le \tfrac12$.

**Repeating $r$ times** gives failure probability $\le 1/2^r$ (as for any Las Vegas algorithm).

In words: a hash that can be inverted would let us find collisions almost for free, so collision resistance cannot hold without preimage resistance.

---
### The birthday paradox
We've seen that **collision resistance** is the strongest hash property, the question is how much brute force it takes to find a collision, and the answer is far less than expected.

In a group of just **23 people**, the probability that two share a birthday is about $50\%$. 
With **41 people** it is about $90\%$.

**Analogy with hashing**
- "Birthday" is a hash function from people to a fixed set of 365 digests
- Two people with the same birthday is a _collision_
- Assumption: values are spread _uniformly_, this fits good cryptographic hashes, which try to behave that way

The probability that $k$ people have **no shared value** (with $n$ possible digests, $n=365$ for birthdays):
$$P(\text{no collision}) = \prod_{i=0}^{k-1}\frac{n-i}{n} = \prod_{i=0}^{k-1}\left(1-\frac{i}{n}\right)$$
The first person can have any value (probability 1), the second must avoid one value ($\tfrac{n-1}{n}$), and so on, therefore:
$$P(\text{collision}) = 1-\prod_{i=0}^{k-1}\frac{n-i}{n}$$

>This gives $\approx 0.507$ for $k=23$ and $\approx 0.903$ for $k=41$.

**Deriving the cost of a brute-force attack**
For small $x$, $1+x\approx e^{x}$ (from the Taylor series $e^x = 1+x+\tfrac{x^2}{2!}+\dots$).
So $1-\tfrac in\approx e^{-i/n}$ and:
$$\epsilon \approx 1-\prod_{i=0}^{k-1}e^{-i/n} = 1-e^{-\frac{k(k-1)}{2n}}$$
where $\epsilon$ is the collision probability.

Solving for $k$:
$$\ln(1-\epsilon)\approx-\frac{k(k-1)}{2n}\ \Rightarrow\ k^2-k \approx 2n\ln\frac{1}{1-\epsilon}\ \Rightarrow\ k\approx\sqrt{2n\ln\frac{1}{1-\epsilon}}$$
>The step from $k^2-k$ to $k^2$ drops the lower-order term $k$.

For $\epsilon=\tfrac12$ this gives:
$$k\approx\sqrt{2\ln 2}\,\sqrt n \approx 1.17\sqrt n .$$

So, with $n$ possible digests, a collision is found with probability $0.5$ after about $\sqrt n$ attempts.

**Consequence for hash length**
A 128-bit hash has $n=2^{128}$, so a collision takes only about $\sqrt{2^{128}}=2^{64}$ trials.
_To get the security of a 128-bit cipher_ (about $2^{128}$ work), _a hash needs double the length: 256 bits_.