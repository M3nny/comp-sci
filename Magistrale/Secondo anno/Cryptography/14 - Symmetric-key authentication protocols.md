
The **motivation** behind symmetric-key authentication protocols is that:
- _Passwords/PINs_ can be intercepted and _replayed_
- OTPs (never reused) help, but a man-in-the-middle can _sniff the OTP in transit_ and use it once
- The core problem is that these _prove knowledge of a secret by revealing it_

**Strong authentication** proves knowledge of a secret _without showing it_: send a value that depends on the secret but does not allow computing it.

### Challenge–response
Claimant Alice and verifier Bob share a symmetric key $K$.
- **Challenge**: Bob asks Alice to send some message encrypted under $K$ (e.g. her name)
- **Response**: Alice sends $E_K(A)$. Bob decrypts and checks

Producing a valid ciphertext without $K$ is assumed infeasible, so this proves knowledge of $K$.

The **problem** is that if the challenge is always the same, an attacker intercepts $E_K(A)$ and **replays** it, so the challenge must contain a **time-variant parameter** that never repeats.

### Time-variant parameter
|                         | Sequence number                                                                                                                                           | Timestamp                                                                                                                                                                                                                          | Nonce                                                                                                                                          |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------- |
| **Protocol**            | $A\to B: E_K(A,seq_A)$                                                                                                                                    | $A\to B: E_K(A,t_A)$                                                                                                                                                                                                               | $B\to A: N_B$, then $A\to B: E_K(A,N_B)$                                                                                                       |
| **How it stops replay** | $seq_A$ is incremented after each use.<br><br>Bob stores the last value, checks it, then increments.                                                      | Bob checks $t_B-t_A<W$ (acceptance window). <br><br>Received timestamps still inside $W$ are _buffered_, so a repeat is rejected.<br><br>Expired ones are deleted.                                                                 | Bob sends a fresh random value.<br><br>A replayed old response contains an old nonce, so it mismatches.<br><br>Nonces are discarded after use. |
| **Needs**               | Verifier stores a counter _per claimant_                                                                                                                  | Roughly _synchronized clocks_                                                                                                                                                                                                      | Nothing shared except $K$, but one _extra message_                                                                                             |
| **Limits**              | Hard to _resync_ after a failure.<br><br>Restarting from 0 would make old authentications reusable.<br><br>A resync protocol cannot use sequence numbers. | $W$ is hard to choose, since network delay varies, so it is usually larger than the average delivery time.<br><br>Clock sync must itself be authenticated, otherwise an attacker could change clocks to make old timestamps valid. | None of the synchronization issues.                                                                                                            |

**Why nonces matter**
A sequence numbers and timestamps both assume some authenticated synchronization.
A nonce needs none, so it can be used to resynchronize counters and clocks.

**Nonce size**
With large random nonces (e.g. 128 bits) the chance of reuse is negligible.

**Replay example with nonces**
The attacker replays an old $E_K(A,N_B)$ in answer to a new challenge $N'_B$, Bob refuses since $N_B\ne N'_B$.

**Timestamp replay example**
Bob accepts $E_K(A,t_A)$ and buffers it, the attacker replays it inside $W$ and Bob finds it in the buffer and refuses, then after $t_A$ leaves the window, Bob refuses it as too old.

### Cryptanalysis risks in these protocols
<u>Challenge–response gives the attacker ciphertexts</u>, which can help cryptanalysis.

- **$A\to B:E_K(A,t_A)$** gives a **known-plaintext** scenario, because the timestamp can be guessed approximately
- **$B\to A:N_B$, $A\to B:E_K(A,N_B)$** gives a (partial) **chosen-plaintext** scenario, so an attacker impersonating Bob, $E(B)$, sends any $z$ as the "nonce" and receives $E_K(A,z)$, then Alice becomes an _encryption oracle_

#### Randomization (confounders)
Add a random value $R_A$ (a **confounder**) to the plaintext:
$$A\to B:E_K(A,t_A,R_A)\qquad\text{and}\qquad B\to A:N_B,\quad A\to B:E_K(A,N_B,R_A)$$
Bob ignores $R_A$ when checking.

The randomness prevents both the known-plaintext and the chosen-plaintext scenarios, then from now on the course **assumes this randomization at the cryptographic level**, without writing it in the protocols.

---
### Missing redundancy attack
Given the **protocol** $A\to B: A,\ E_K(seq_A)$.

The identifier $A$ is sent in the clear and only the sequence number is encrypted.
Bob only checks that $seq_A$ is **bigger than the stored one** (this is done to tolerate lost messages).

**Attack**
The attacker sends $A\to B: A,\ z$ with an arbitrary $z$.
- Decrypting $z$ gives _some_ number, since plaintexts are bare numbers with no format, any decryption looks valid
- The chance that it is larger than the stored counter is high, especially if the counters are small

Encrypting an unstructured value gives no way to check the integrity of the decryption.
>A random $z$ always decrypts to something that looks meaningful.

**Partial mitigation**
Put the identifier inside the ciphertext, $E_K(A,\dots)$, then a random $z$ decrypts to something that matches $A$ with probability only $1/2^n$ (for an $n$-bit identifier).

**Standard fix: add redundancy with a witness**
Send a one-way hash of the plaintext next to the ciphertext:
$$h(seq_A),\ E_K(seq_A)$$
Bob decrypts and checks that the hash of the result matches the received hash.

With a 128-bit hash, an attacker sending arbitrary $(w,z)$ passes with probability $1/2^{128}$.

Because $h$ is **one-way**, the witness does not reveal the message. so this also works when the content must stay secret (replace $seq_A$ with a secret $x$).

### Reflection attack
Given the **protocol** $A\to B: A,\ E_K(t_A)$.

Suppose Bob may run the same protocol toward Alice with the same key: $B\to A: B,\ E_K(t_B)$.

**Attack**
The attacker $E(B)$ bounces Alice's own message back to her in a second session:
$$A\to E(B):\ A,\ E_K(t_A)\qquad E(B)\to A:\ B,\ E_K(t_A)$$
If this happens within the window $W$, Alice accepts "Bob's" identity.

It is **not a replay**: Alice never _received_ that timestamp before, she only generated it.

The key is symmetric, so a ciphertext does not show who produced it.

The _ciphertext must say who the intended sender and receiver_ are.
Specifying either $A$ or $B$ is enough, as long as both sides agree on what to expect. 
>Even a single bit, such as "first in alphabetical order", would do.

### ISO/IEC 9798-2 Authentication Protocols
These are the protocols above, but they put the **verifier's** identifier $B$ inside the ciphertext, to prevent reflection.

|Protocol|Messages|
|---|---|
|**One-pass unilateral**|$A\to B: E_K(ts_A,B)$|
|**Two-pass unilateral**|$B\to A: N_B$; $A\to B: E_K(N_B,B)$|
|**Two-pass mutual**|$A\to B: E_K(ts_A,B)$; $B\to A: E_K(ts_B,A)$|
|**Three-pass mutual**|$B\to A: N_B$; $A\to B: E_K(N_A,N_B,B)$; $B\to A: E_K(N_B,N_A)$|

Here $ts_A,ts_B$ are timestamps or sequence numbers:
- **Two-pass mutual** is just two independent unilateral authentications run together
- **Three-pass mutual** derives from two nonce-based unilateral authentications:
    1. $B\to A: N_B$
    2. $A\to B: N_A,\ E_K(N_B,B)$
    3. $B\to A: E_K(N_A,A)$
    
    Putting $N_A$ inside the second ciphertext, and $N_B$ inside the third, ties the two runs into **one session**, and it is harmless.
    
    The identifier $A$ can then be dropped from the last message: the second message already contains $B$ together with the challenge $N_A$, which is enough to stop reflection.

---
### Key exchange
Authentication is only a first step, a strong authentication followed by an **unprotected session** ($A\to B: E_K(ts_A,B)$ then $A\to B: M_A$) _is useless_.

The attacker can intercept $M_A$ and substitute their own message, it behaves like an OTP: a man in the middle can impersonate the claimant once.

The **fix** is to exchange a **fresh session key** $k_s$ during the authentication, by placing it _inside the encrypted message_.

#### ISO/IEC 11770-2 key establishment

|Protocol|Messages|
|---|---|
|**One-pass unilateral**|$A\to B: E_K(ts_A,B,k_s)$|
|**Two-pass unilateral**|$B\to A: N_B$; $A\to B: E_K(N_B,B,k_s)$|
|**Two-pass mutual**|$A\to B: E_K(ts_A,B,k_{As})$; $B\to A: E_K(ts_B,A,k_{Bs})$|
|**Three-pass mutual**|$B\to A: N_B$; $A\to B: E_K(N_A,N_B,B,k_{As})$; $B\to A: E_K(N_B,N_A,k_{Bs})$|

In the mutual versions each party contributes a **subkey**, and the session key is a function of both (e.g. a bitwise XOR: $k_s=f(k_{As},k_{Bs})$).
>So neither party alone controls the final key.

### Diffie-Hellman key agreement
Alice and Bob create a fresh shared secret over an **insecure channel** with **no pre-shared secret**, the result can then be used as a key for a symmetric cipher.

**Mathematical background**
- Choose a prime $p$ and a _generator_ $a$ of $\{1,\dots,p-1\}$, this means the powers $a^1,\dots,a^{p-1}\bmod p$ produce every value $1,\dots,p-1$
- For every prime a generator exists

- _Discrete logarithm_: for $1\le b\le p-1$, $\log_a b$ is the exponent $i$ with $a^i\bmod p=b$
- Computing it is believed _infeasible_ for a large prime $p$ where $p-1$ has at least one large prime factor

**The protocol**
$p$ and $a$ are _public_, Alice picks a secret $S_A$ and Bob a secret $S_B$:
$$A\to B:\ a^{S_A}\bmod p\qquad B\to A:\ a^{S_B}\bmod p$$
Both compute the same key:
$$(a^{S_B})^{S_A}\bmod p=a^{S_AS_B}\bmod p=(a^{S_A})^{S_B}\bmod p$$
An eavesdropper sees $a^{S_A}$ and $a^{S_B}$ but would need a discrete logarithm to get $S_A$ or $S_B$.

**Intuition**
Both start with a common color (public parameters), each adds a _secret color_, and they swap the mixtures.

Each then adds their own secret color again, and both reach the same final color. 
Separating a mixture into its colors is assumed to be hard.
![[Paint-mixing.png|273]]


> [!example] Diffie–Hellman Key Exchange
> Given $p=23$, $a=5$, $S_A=6$, $S_B=15$.
>
> - Alice sends $5^6 \bmod 23 = 8$.
> - Bob sends $5^{15} \bmod 23 = 19$.
> - Alice computes $19^6 \bmod 23 = 2$.
> - Bob computes $8^{15} \bmod 23 = 2$.
>
>The **shared secret** is  $2$.
>
> **Check**
> The key is $5^{6\cdot15}=5^{90}$.
> Since $5^{22}\equiv1$, reduce the exponent:
>$$90 \bmod 22 = 2$$
>
>Therefore:
>$$5^{90}\equiv5^2=25\equiv2\pmod{23}$$

### Man-in-the-middle attack
Diffie-Hellman has **no authentication**, so an active attacker $E$ can sit in the middle and run two separate exchanges:
$$  
\begin{aligned}  
A\to E(B)&: a^{S_A}\bmod p, & E(B)\to A&: a^{S_E}\bmod p\\  
E(A)\to B&: a^{S_E}\bmod p, & B\to E(A)&: a^{S_B}\bmod p  
\end{aligned}  
$$

Now Alice shares $k_{S1}=a^{S_AS_E}$ with the attacker, and Bob shares $k_{S2}=a^{S_BS_E}$ with the attacker.

All later traffic passes through $E$:
$$A\to E(B): E_{k_{S1}}(M_A),\quad E(A)\to B: E_{k_{S2}}(M_A),\quad B\to E(A): E_{k_{S2}}(M_B),\quad E(B)\to A: E_{k_{S1}}(M_B)$$

Alice and Bob think the channel is secure, but $E$ decrypts and re-encrypts every message.

**Summary**
- Diffie-Hellman is secure only against _passive_ (eavesdropping) attackers
- With no pre-shared secret, the parties cannot authenticate each other, so active attackers can impersonate either one.
- The _fix_ is to combine it with _digital signatures_ (each party signs its exchanged value) to authenticate the parties



