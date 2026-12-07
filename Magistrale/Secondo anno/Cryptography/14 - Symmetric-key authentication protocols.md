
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

