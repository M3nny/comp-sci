A **MAC** is a hash function with a **symmetric key** $k$.
It gives a fixed-size digest of a message that depends on the key.

Without $k$, it is computationally infeasible to find a message $x$ and a tag $y$ such that $\text{MAC}_k(x)=y$.

**Usage**
1. Alice sends $(x,\ \text{MAC}_k(x))$ to Bob
2. Bob recomputes $\text{MAC}_k(x)$ and compares
3. If they match, the message came from Alice (the only other holder of $k$) and was not modified

### CBC-MAC
Run CBC encryption of $x=x_1\dots x_n$ with a **zero IV** and define:
$$\text{MAC}_k(x)=y_n$$
>The last ciphertext block.

Because of chaining, $y_n$ depends on every block and on the key.
Recall [[07 - Block cipher modes#Cipher Block Chaining mode (CBC)|CBC]]: $y_1=E_k(x_1\oplus IV)$ and $y_i=E_k(x_i\oplus y_{i-1})$.

#### Plain CBC-MAC is not secure
**Extension by the MAC itself**
Let $x$ be one block with tag $H=E_k(x)$, then
$$\text{MAC}_k(\text{MAC}_k(x))=E_k(E_k(x))=\text{MAC}_k(x\,\|\,0).$$
So if the attacker asks for the MAC of the one-block message $\text{MAC}_k(x)$, that tag is also a valid MAC for the two-block message $x\|0$.

**Extension with a block of the attacker's choice)**
Take two one-block messages with $H_1=\text{MAC}_k(x_1)$ and $H_2=\text{MAC}_k(x_2)$, then:
$$  
\begin{aligned}  
\text{MAC}_k(x_1\|z) &= E_k(H_1\oplus z)\\  
&= E_k(H_1\oplus H_2\oplus z\oplus H_2)\\  
&= \text{MAC}_k\big(x_2\,\|\,H_1\oplus H_2\oplus z\big)  
\end{aligned}  
$$

>The last step holds because $E_k(H_2\oplus w)=\text{MAC}_k(x_2\|w)$ with $w=H_1\oplus H_2\oplus z$).

The attacker asks for the MAC of $x_2\|(H_1\oplus H_2\oplus z)$ and receives a tag that is _valid for $x_1\|z$_, for any $z$ of their choice.

#### Fix: ISO/IEC 9797-1
Add a transformation to the last block, using a second key $k'$:
$$\text{MAC}_k(x)=E_k\big(D_{k'}(y_n)\big)$$
This stops MACs of shorter messages from being reused for longer ones.

---
### HMAC (hash-based MAC)
It iterates a hash $h$ over blocks of $B$ bytes (typically $B=64$, i.e. 512 bits).
- $\text{ipad}$ = byte `0x36` repeated $B$ times
- $\text{opad}$ = byte `0x5C` repeated $B$ times
- $k_p$ = key $k$ padded with zeros up to $B$ bytes
$$\text{HMAC}_k(x)=h\big(k_p\oplus \text{opad},\ h(k_p\oplus\text{ipad},\ x)\big)$$
Forging HMAC would let an attacker find collisions on the underlying hash (even when it is fed a secret random value), so **if $h$ is collision resistant, HMAC is unforgeable.**

**Provides**:
- Authentication
- Integrity

**Does not provide**:
- Non-repudiation: because both parties hold the same key

---
### MACs vs. signatures
Suppose Alice sends Bob a contract $x$, either signed with her private key ($\text{Sig}_{SK}(x)$) or with a MAC under a key $k$ shared with Bob.

Both convince Bob that it came from Alice, the difference appears if Alice later denies sending it and Bob must convince a judge:
- **Signature**: only Alice knows $SK$, so only she could have produced it, this gives _non-repudiation_
- **MAC**: Bob knows $k$ too, so he could have forged the tag himself, the judge cannot tell, so a _MAC cannot prove authenticity to a third party_

**Summary**
MACs never give non-repudiation, their advantage is that they are much faster than public-key signatures.
