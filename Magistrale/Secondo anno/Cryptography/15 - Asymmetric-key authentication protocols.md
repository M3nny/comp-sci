### Server-based protocols
Point-to-point protocols assume a pre-shared key between every pair of users.
>With $N$ users that needs about $N^2$ keys.

**Trusted intermediaries**
- Symmetric case: a _Key Distribution Center (KDC)_
- Public-key case: a _Certification Authority (CA)_

**KDC idea**
The KDC shares _one key $K_U$ with each user $U$_, and users share nothing with each other, a new user only registers with the KDC and receives $K_A$.

The **protocol using KDC** where Alice wants a session key with Bob ($R_1$ is a random one-time session key) is:
1. $A\to KDC:\ K_{A\text{-}KDC}(A,B)$
2. $KDC\to A:\ K_{A\text{-}KDC}\big(R_1,\ K_{B\text{-}KDC}(A,R_1)\big)$
3. $A\to B:\ K_{B\text{-}KDC}(A,R_1)$

Now Alice and Bob both know $R_1$ and talk using it.

This works in a local, controlled environment (a department, a company), it _does not scale to the Internet_, where not everyone can register with one server.

---
### Asymmetric-Key authentication
Public-key protocols need **no on-line server**, so they suit wide-area networks.

#### Encryption-based
**Flawed timestamp protocol**: $A\to B: E_{PK_B}(A,t_A)$.  

It fails because $PK_B$ is public, so anyone can send exactly this: $E(A)\to B: E_{PK_B}(A,t_{E(A)})$.

**Public-key encryption never proves knowledge of a secret**, since encrypting needs only the public key.

Only **decryption** _proves knowledge of the private key_.

**Correct protocol**: challenge Alice to decrypt something (nonce-based)
$$B\to A: E_{PK_A}(N_B,B)\qquad A\to B: N_B$$
- Only the holder of $SK_A$ can recover $N_B$ and send it back in the clear
- The nonce prevents replay
- The identifier $B$ inside the ciphertext prevents man-in-the-middle attacks

#### Signature-based
Encryption protects the **confidentiality of the key**, whilst the signature gives **authentication**.

Development of the protocol, step by step:

| Attempt                                   | Protocol                                                                | Problem                                                                                                                                                                                         |
| ----------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Flawed                                    | $A\to B: E_{PK_B}(A,t_A,k_S)$                                           | Anyone can send it (no proof of identity).                                                                                                                                                      |
| Sign inside encryption                    | $A\to B: t_A,\ E_{PK_B}\big(k_S,\ sign_A(B,t_A,k_S)\big)$               | The signature already has the size of the RSA modulus, so the plaintext exceeds one block.<br><br>Would need a CBC-like mode with strong integrity.                                             |
| Separate them                             | $A\to B: t_A,\ E_{PK_B}(k_S),\ sign_A(B,t_A,k_S)$                       | A "raw" signature (RSA with the private key, no hash) can be _reversed with the public key_, revealing $k_S$ to everyone.<br><br>Safe only if the signature scheme does not reveal the message. |
| **Encrypt, then sign (general solution)** | $A\to B: t_A,\ E_{PK_B}(k_S,A),\ sign_A\big(B,t_A,E_{PK_B}(k_S,A)\big)$ | None, signing a hash avoids length issues.                                                                                                                                                      |
**$A$ is inside the encryption** otherwise an attacker could intercept the message and **sign the encrypted key with his own key**, replacing Alice's signature, he then gets credit for whatever Alice sends encrypted under $k_S$.

This matters in protocols that give credit, such as recharging a prepaid card or getting a reward for submitting a solution.
Bob checks that the identifier in the signature matches the one in the ciphertext.

**General remark (design rule)**
Always specify the identifier that is _not already implicit in the key_.
- If encrypting under Bob's public key, name $A$
- If Alice is signing, include $B$ in the signature

#### X.509 strong authentication
Run the unilateral protocol in both directions (two-way, timestamps):
$$A\to B:\ t_A,\ E_{PK_B}(k_{AS},A),\ sign_A\big(B,t_A,E_{PK_B}(k_{AS},A)\big)$$ $$B\to A:\ t_B,\ E_{PK_A}(k_{BS},B),\ sign_B\big(A,t_B,E_{PK_A}(k_{BS},B)\big)$$
Session key: $k_S=f(k_{AS},k_{BS})$.

**Nonce-based mutual version**:
$$  
\begin{aligned}  
B\to A&:\ N_B\\  
A\to B&:\ N_A,\ E_{PK_B}(k_{AS},A),\ sign_A\big(B,N_A,N_B,E_{PK_B}(k_{AS},A)\big)\\  
B\to A&:\ E_{PK_A}(k_{BS},B),\ sign_B\big(A,N_A,N_B,E_{PK_A}(k_{BS},B)\big)  
\end{aligned}  
$$

---
### Key Management and Certificates

#### Symmetric-key certificates
A KDC that stores every user's long-term key is a single point of failure. Instead, the trusted party holds a **master key $k_M$** that only it knows.

For each user $U$ with long-term key $k_U$ and lifetime $L$:
$$SCert_U=E_{k_M}(U,k_U,L)$$
- It certifies that user $U$ has key $k_U$ for lifetime $L$
- It is given to the user along with the key, users can pass the certificate to others, since it is encrypted under $k_M$ and so keeps $k_U$ secret
- The KDC _can then forget all user keys_ and recover any key from the certificate when needed

#### Asymmetric-key certificates
The key property needed is **authenticity of public keys**, and key management must be **decentralized** (no on-line server at each run).

**Attack without certificates**
If Bob simply sends $PK_B$ to Alice ($B\to A:PK_B$), the attacker replaces it: $E(B)\to A: PK_{E(B)}$, Alice then encrypts the secret $M$ under the attacker's key, and the attacker decrypts it.

The **solution** is a **public-key certificate** which is the same information as the symmetric one, but **signed by a CA** instead of encrypted under a master key:
$$Cert_B = B,\ PK_B,\ L,\ sign_{CA}(B,PK_B,L)$$
**Protocol**: $B\to A: Cert_B$, then $A\to B: E_{PK_B}(M)$.  
Alice only needs to know the **CA's public key**. The attacker cannot change the key because he cannot forge the CA's signature.

---
### Real certificates with OpenSSL
The idea is to create a root CA and issue certificates for Alice and Bob.

1. **Root CA** (self-signed certificate, protected private key):  
`openssl req -x509 -newkey rsa:2048 -keyout cakey.pem -out cacert.pem`  
This gives `cacert.pem` (self-signed, holds the CA public key, "-x509" means self-signed) and `cakey.pem` (private key, pass-phrase protected).

The prompt asks for a Distinguished Name (country, state, organization, and so on).


2. **CA directory structure** to track issued certificates:
`demoCA/`, `demoCA/private/` (holds `cakey.pem`), `demoCA/newcerts/`, an empty `index.txt`, and a `serial` file (initial value 10).

3. **Certificate Signing Request (CSR)**, for Alice:  
`openssl req -newkey rsa:1024 -keyout Alice_key.pem -out Alice_req.pem`  
The CSR contains Alice's _public key but NOT her private key_, so it can be sent in the clear.

4. **CA signs the CSR**:
`openssl ca -in Alice_req.pem -out Alice_crt.pem`  

The output shows the serial number, validity period (365 days), and subject (country, organization, common name, email).

4. **Bob verifies** with the root certificate:  
`openssl verify -CAfile demoCA/cacert.pem Alice_crt.pem` prints `Alice_crt.pem: OK`.

5. **Extract the key or details**:  

`openssl x509 -pubkey -in Alice_crt.pem` gives the public key.  
`openssl x509 -subject -email -in Alice_crt.pem` gives the subject and email.

Bob can now trust the key belongs to Alice _as far as he trusts the CA_ identified by `cacert.pem`.

---
### TLS/SSL (https)
The server's identity and public key are checked via a **certificate**.

The server's asymmetric key is used to establish a **session key**, after that, all traffic is encrypted under the session key.

**Browsers ship with built-in root CA certificates**, a website only needs a certificate from one of these CAs.

**Self-signed or unknown certificates trigger a browser warning**, it could be a man-in-the-middle attacker with a fake site, sniffing credentials or altering bank transfers.

Permanently trusting a certificate guarantees later connections reach the same server, but does not show we are not under attack right now.

---
### Certificate Chains
Having only root CAs sign every certificate does not scale.
Real PKIs are **hierarchical** (by country, state, city, and so on), and the root CA certifies the next level, down to the end user.

**Chain checking**
If we trust the _root public key_, we verify every certificate along the path.

> [!example] Certificate Authority Tree
>- $CA_{root}$ has children $CA_1$ and $CA_2$.
>-$CA_1$ has children $CA_3$ and $CA_4$, with Carol under $CA_3$.
>- Dave is under $CA_2$.
>
> For Carol to communicate with Dave, she sends the certificate chain:
> - The $CA_1$ certificate signed by $CA_{root}$
> - The $CA_3$ certificate signed by $CA_1$
> - Her own certificate signed by $CA_3$

---
### PGP (Pretty Good Privacy)
It has **no central authority**: so essentially it is a **web of trust**.

Any user can trust other users, for example, if Alice trusts Bob, she may also trust anyone Bob has certified. In effect, each user "elects" others as CAs.

This forms a **general graph with no root**.
A path is a chain of certificates from one user to another, if we trust the starting user, we can verify the identity and public key of the last user on the path.
