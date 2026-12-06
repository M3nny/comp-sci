Let's recall the RSA setup: $n = pq$, $\varphi(n) = (p-1)(q-1)$, encryption is $E_{PK}(x) = x^b \bmod n$, and the private exponent $a$ satisfies $ab \equiv 1 \pmod{\varphi(n)}$.

If someone could compute $\varphi(n)$, they could recover $p$ and $q$ by solving:
$$n = pq, \qquad \varphi(n) = (p-1)(q-1)$$

### Computing the private exponent is as hard as factoring
Given an algorithm that computes the private exponent $a$, one can build a probabilistic **Las Vegas algorithm** that factors $n$ with probability at least $1/2$.
- **Monte Carlo**: may be wrong with small probability
- **Las Vegas**: never wrong, it either gives the correct answer or reports failure, so it can simply be rerun

**Consequences**:
- Breaking a private key is as hard as factoring $n$
- If a private key leaks, the modulus $n$ is compromised
- Therefore _never reuse $n$ for different key pairs_, always generate a new modulus for each key pair

---
### Attacks on textbook RSA

#### Small encryption exponent
Implementations often use a small public exponent for speed (typically $2^{16}+1 = 65537$), with a very small one, like $e=3$, there are attacks.

**Scenario**
The same message $m$ is sent to three recipients with public keys $(3,n_1),(3,n_2),(3,n_3)$, giving $c_i = m^3 \bmod n_i$.

**Attack**
1. The moduli are almost certainly _pairwise coprime_, since they don't share prime factors
2. The _Chinese Remainder Theorem (CRT)_ says: if $n_1,\dots,n_k$ are pairwise coprime and $N=\prod n_i$, then for any $a_i$ with $0\le a_i<n_i$ there is exactly one $x$ with $0\le x<N$ and $x \bmod n_i = a_i$ for all $i$, it can be computed efficiently
3. Apply CRT to the $c_i$ to get $x < n_1n_2n_3$ with $x \equiv c_i \pmod{n_i}$
4. Since $m<n_i$, we have $m^3 < n_1n_2n_3$, and $m^3$ itself satisfies all the congruences, and by uniqueness, $x = m^3$ exactly (no modular reduction)
5. Take the ordinary integer cube root: $m = \sqrt[3]{x}$

>[!Example]
>$m=2$, moduli $3,5,7$.
>- $c_1 = 8 \bmod 3 = 2$, $c_2 = 8 \bmod 5 = 3$, $c_3 = 8 \bmod 7 = 1$
>- The unique $x<105$ with $x\equiv2 \pmod 3$, $x\equiv3 \pmod 5$, $x\equiv1 \pmod 7$ is $x=8$, and $\sqrt[3]{8}=2=m$


**Generalization**
With exponent $e$, we need $e$ encryptions of the same message under different keys. 
>With $e = 65537$ the attack is impractical.

**Defense: randomized padding**
PKCS#1 v1.5 turns $m$ into
$$EM = \texttt{0x00} \,\|\, \texttt{0x02} \,\|\, PS \,\|\, \texttt{0x00} \,\|\, m,$$
where $PS$ is random nonzero bytes.

Each encryption of $m$ then encrypts a different plaintext, however, PKCS#1 v1.5 enables _padding-oracle attacks_ and is superseded by _OAEP (Optimal Asymmetric Encryption Padding)_.

#### Small messages
With $e=3$, if $m^3 < n$ then no modular reduction occurs, so $y = m^3$ over the integers. 

The attacker just computes $\sqrt[3]{y}$, and one ciphertext is enough, **padding** prevents this by making $m^3$ about as large as $n$.

#### Partial information leakage
Suppose an attacker has an oracle that leaks a little about the plaintext $x$ of $y = E_{PK}(x)$:
$$  
\text{parity}(y)=\begin{cases}0 & x \text{ even}\\ 1 & \text{otherwise}\end{cases}  
\qquad  
\text{half}(y)=\begin{cases}0 & 0\le x<n/2\\ 1 & \text{otherwise}\end{cases}  
$$

**Key tool: RSA is multiplicative**
$$E_{PK}(x_1)\,E_{PK}(x_2) \bmod n = x_1^b x_2^b \bmod n = (x_1x_2)^b \bmod n = E_{PK}(x_1x_2 \bmod n).$$
So an attacker can manipulate ciphertexts to get ciphertexts of related plaintexts, without knowing the key.

**Claim 1**: $\text{half}(y) = \text{parity}\big(E_{PK}(2)\cdot y \bmod n\big)$. 

By the multiplicative property, $E_{PK}(2)\,y \bmod n = E_{PK}(2x \bmod n)$.
- If $x<n/2$, then $2x<n$, so $2x \bmod n = 2x$, which is _even_, parity is 0, matching half = 0
- If $x\ge n/2$, then $n\le 2x<2n$, so $2x \bmod n = 2x-n$, this is _odd_, because $2x$ is even and $n$ is odd. Parity is 1, matching half = 1

**Theorem**
An oracle for half (or parity) lets the attacker _recover the entire plaintext_ $x$.

**Proof idea (binary search)**
1. $\text{half}(y)$ tells whether $x$ is in $[0,n/2)$ or $[n/2,n)$
2. Query $\text{half}(y\cdot E_{PK}(2)) = \text{half}(E_{PK}(2x))$, it is 0 exactly when $2x \bmod n<n/2$ (i.e. when $x\in[0,n/4)\cup[n/2,3n/4)$), combined with step 1, this narrows $x$ to a quarter of the range
3. Keep multiplying by $E_{PK}(2)$ again (queries on $E_{PK}(4x), E_{PK}(8x),\dots$), halving the interval each time
4. After $\lceil\log_2 n\rceil$ queries only one value remains, which is $x$.

Even **one bit** of leaked information per decryption is catastrophic for unpadded RSA. 
>This is another reason for secure, randomized padding (OAEP).

---
### Chosen-Ciphertext Attack on RSA
Let's recall the various types of attacks on ciphers that we've seen before, in order of attack power.

|Attack|Attacker capability|Example|
|---|---|---|
|**Ciphertext-only**|Sees only ciphertexts|Monoalphabetic and polyalphabetic ciphers|
|**Known-plaintext**|Knows some pairs $(x',y')$|Hill cipher|
|**Chosen-plaintext (CPA)**|Can obtain ciphertexts of plaintexts of their choice|Public-key systems (anyone can encrypt)|
|**Chosen-ciphertext (CCA)**|Can obtain decryptions of ciphertexts of their choice|Attack on textbook RSA below|

Now we're going to analyze the CCA on RSA.

The **goal** is to decrypt a target ciphertext $y'$, with the restriction that the attacker may ask for decryptions of any ciphertext other than $y'$ itself.

**Attack (uses the RSA multiplicative property)**
1. Pick a random $r$ with $1<r<n$ that is _invertible mod $n$_, compute $r^{-1} \bmod n$ with the extended Euclidean algorithm. If it fails, pick another $r$.
2. Ask for the decryption of
$$y_1 = y'\cdot E_{PK}(r) \bmod n.$$
3. By the multiplicative property, the answer is
$$x_1 = x'\cdot r \bmod n,$$
    where $x'$ is the unknown plaintext of $y'$.

4. Recover
$$x' = x_1\cdot r^{-1} \bmod n.$$

In words: the attacker "blinds" the target ciphertext with a random factor so that it looks like a different, innocent ciphertext, then the decryptor unblinds nothing, and the attacker removes the factor $r$ afterwards.

>[!Example]
>$n = 3\cdot7 = 21$, $\varphi(n)=2\cdot6=12$, public key $(17,21)$.
>
>- Private exponent: $a\cdot17\equiv1 \pmod{12}$ gives $a=5$.
>- Choose $r=11$. $E_{PK}(11) = 11^{17} \bmod 21 = 2$. Also $11\cdot2=22\equiv1$, so $r^{-1}=2$
>- Target plaintext $x'=2$, so $y' = 2^{17} \bmod 21 = 11$
>- $y_1 = y'\cdot E_{PK}(r) = 11\cdot2 \bmod 21 = 1$. Decrypting gives $x_1 = 1^5 = 1$
>- $x' = x_1\cdot r^{-1} = 1\cdot2 = 2$

