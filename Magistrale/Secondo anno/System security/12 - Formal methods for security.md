**Formal models** let us "prove" that _a design meets its security requirements_.

A system is modeled as a **state machine**, and each execution is a _trace_.
Security properties are written as **trace properties**, and we let a tool search for **bad traces**, formally we want:
$$\forall\, tr \in traces(System).\ P(tr)$$
That is: the intersection between the system's traces and the "bad" traces ($\neg P(tr)$) must be empty.
![[Traces intersection.png|430]]
### The Tamarin prover
Tamarin is a tool for **automated analysis of security protocols**, useful for rapid prototyping, finding attacks, producing proofs, and quickly exploring alternative designs or threat models.

It either **proves** that all traces are good or **constructs a counterexample** (an attack).

**How it works**
- _System specification_: protocol and adversary are modeled with multiset rewriting
- _Property specification_: the "good" traces are described with a fragment of first-order logic

**Multiset rewriting**
The state is a multiset of _facts_ (starting empty), _terms_ are things like $m$, $k$, $enc(m,k)$. 

Special facts include `Fr(t)` (fresh values), `In(t)`, `Out(t)`, `K(t)` (attacker knowledge).

Rules have the form $l \rightarrow r$ or $l \; {-}[a]{\rightarrow}\; r$:
- Facts in $l$ are _consumed_, facts in $r$ are _produced_
- Facts in $a$ (action facts) form the _trace_
- _Persistent facts_ (prefixed with `!`) are never consumed, and terms can be nested (e.g. `h(h('1'))`)

**The attacker**
The adversary intercepts and modifies messages and uses cryptography in a _symbolic_ model: with $sdec(senc(m,k),k) = m$, someone who doesn't know $k$ can neither produce $senc(m,k)$ nor decrypt it, but computes both implicitly once $k$ leaks.


---
#### Example: a minimal symmetric-key protocol
**Protocol**
$A$ and $B$ share $k$, $A$ generates a secret $s$ and sends `senc(s,k)`, then $B$ decrypts with $k$.

**Specification**
- `GenKey`: creates a fresh key and records `!Key(A,B,k)`
- `Alice`: emits `Start` and sends the ciphertext
- `Bob`: receives, emits `Commit`
```spthy
theory SimpleExample
begin

builtins: symmetric-encryption

rule GenKey:
	[ Fr(~k) ]
	--[ GenKey($A,$B,~k) ]->
	[ !Key($A,$B,~k) ]
	
rule Alice:
	[ Fr(~s), !Key($A,$B,k) ]
	--[ Start($A,$B,~s,k) ]->
	[ Out(senc(~s,k)) ]

rule Bob:
	[ !Key($A,$B,k), In(m) ]
	--[ Commit($B,$A,sdec(m,k),k) ]->
	[ ]
```

- `Fr(~k)` generates a fresh `~k`
- `$A` and `$B` are any possible users
- `!Key(A,B,k)` records that `k` is shared between `A` and `B`
- `Start(A,B,s,k)` represents `A` starting the protocol with `B` with secret `s` and key `k`
- `Commit(B,A,s,k)` represents `B` completing the protocol with `A` with secret `s` and key `k`

**Lemmas checked**
_Sanity (`exists-trace`)_: at least one trace where `A` starts and `B` commits with the same `s,k`, confirming the model actually runs
```spthy
lemma Sanity:
	 exists-trace
	 " Ex A B s k #i #j.
		Start(A,B,s,k) @ #i &
		Commit(B,A,s,k) @ #j &
		i < j
	"
```


_Secrecy_: no `K(k)` or `K(s)` for generated keys and secrets
```spthy
lemma key_secrecy:
	"
		not( /* It cannot be that */
			Ex A B k #i #j.
			GenKey(A,B,k) @ #i &
			K(k) @ #j
		)
	"

lemma message_secrecy:
	"
		not( /* It cannot be that */
			Ex A B s k #i #j.
			Start(A,B,s,k) @ #i &
			K(s) @ #j
		)
	"
```


_Key leakage_: adding a `LeakKey` rule makes the plain secrecy lemmas fail, so they are rewritten as "secret unless the key was leaked" (note that secrecy of `s` depends on secrecy of `k`)
```spthy
rule LeakKey:
	[ !Key($A,$B,~k) ]
	--[ LeakKey(~k) ]->
	[ Out(~k) ]

lemma key_secrecy_notleaked:
	" not(
		Ex A B k #i #j.
		GenKey(A,B,k) @ #i &
		K(k) @ #j &
		not(Ex #r . LeakKey(k) @ r)
	)"

lemma message_secrecy_notleaked:
	" not(
		Ex A B s k #i #j.
		Start(A,B,s,k) @ #i &
		K(s) @ #j &
		not(Ex #r . LeakKey(k) @ r)
	)"
```

_Authentication_: every `Commit` must be preceded by a matching `Start` (or a key leak)
```spthy
lemma auth:
	"
		( All A B s k #i. Commit(B,A,s,k) @ #i
			==>
			( (Ex #a. Start(A,B,s,k) @ a)
			| (Ex #r. LeakKey(k) @ r )
			)
		)
	"
```

##### Attacks found and how they are fixed
**No authentication: pattern matching matters**
- `Bob_v1` decrypts whatever it receives (`sdec(m,k)`), so the message could be anything
- `Bob_v2` uses pattern matching `In(senc(s,k))`, committing only if the message really is encrypted under `k`
```spthy
rule Bob_v1:
	[ !Key($A,$B,k), In(m) ]
	--[ Commit($B,$A,sdec(m,k),k) ]->
	[ ]

rule Bob_v2:
	[ !Key($A,$B,k), In(senc(s,k)) ]
	--[ Commit($B,$A,s,k) ]->
	[ ]
```


**Replay attack (breaks injective authentication)**  
_Injective authentication_ requires each `Commit` to match a _distinct_ `Start`, `Carol` can intercept `senc(s,k)` and resend it, and `B` accepts again.
```spthy
lemma auth:
	" ( All A B s k #i. Commit(B,A,s,k) @ #i
		==>
		( (Ex #a. Start(A,B,s,k) @ a)
			| (Ex #r. LeakKey(k) @ r )
		)
	)"

lemma auth_inj:
	" ( All A B s k #i. Commit(B,A,s,k) @ #i
		==>
		( (Ex #a. Start(A,B,s,k) @ a &
		  (All #j . Commit(B,A,s,k)@#j ==>
										 #i=#j) )
		| (Ex #r. LeakKey(k) @ r )
		)
	) 
```

**Fix: challenge-response**
`B` sends a fresh nonce `n` `A` replies `senc(< s,n>,k)`, `B` checks `n`, a replayed message carries a stale nonce, so `B` rejects it, this version satisfies injective authentication.
```spthy
rule Alice:
	[ Fr(~s), !Key($A,$B,k), In(~n) ]
	--[ Start($A,$B,~s,k) ]->
	[ Out(senc(<~s,~n>,k)) ]

rule Bob0:
	[ Fr(~n) ] --> [ Out(~n), Bob1(~n) ]

rule Bob:
	[ Bob1(~n), !Key($A,$B,k),
		In(senc(<s,~n>,k)) ]
	--[ Commit($B,$A,s,k) ]->
	[ ]
```

**Reflection attack (when roles can be swapped)**  
In `GenKey_v2`, both `!Key(A,B,k)` and `!Key(B,A,k)` exist, so `A` and `B` may each play either role, `Carol` opens two sessions, impersonating `A`: she relays `B`'s challenge from session 1 into session 2, where `B` answers it, then reflects that answer back into session 1, `B` ends up accepting _his own message_, believing it came from `A`.
```spthy
rule GenKey_v1:
	[ Fr(~k) ]
	--[ GenKey($A,$B,~k) ]->
	[ !Key($A,$B,~k) ]

rule GenKey_v2:
	[ Fr(~k) ]
	--[ GenKey($A,$B,~k) ]->
	[ !Key($A,$B,~k), !Key($B,$A,~k) ]
```


**Fix: break the symmetry**
Include the sender's identity in the ciphertext: `senc(< s,n,A>,k)`, with `B` matching on `A`.
```spthy
rule Alice:
	[ Fr(~s), !Key($A,$B,k), In(~n) ]
	--[ Start($A,$B,~s,k) ]->
	[ Out(senc(<~s,~n,$A>,k)) ]

rule Bob0:
	[ Fr(~n) ] --> [ Out(~n), Bob1(~n) ]

rule Bob:
	[ Bob1(~n), !Key($A,$B,k),
		In(senc(<s,~n,$A>,k)) ]
	--[ Commit($B,$A,s,k) ]->
	[ ]
```

**Final result**
The corrected protocol guarantees _secrecy_ plus _injective agreement_.

---
## Lab: applied Tamarin & key-management APIs
**Existential vs universal lemmas & distinctness**
Existential lemmas (`exists-trace`) verify that at least one valid execution exists (such as `ExecuteOnce` or `ExecuteTwice`), using inequalities like `not(#i1 = #i2)` so distinct events are required rather than collapsing variables to the same step, universal lemmas (`All ... ==> ...`) check all traces and would fail on an empty trace if written without `exists-trace`.

**Proof divergence & `[sources]` lemmas**
Because full protocol verification is undecidable in general, Tamarin may fail to terminate automatically when searching backward for how inputs were produced, adding a `[sources]` lemma constrains the origin of decrypted or unwrapped terms so proof search terminates.

**Key-management APIs & key separation**
In PKCS#11-style models, keys reside in persistent state facts (such as `!Key(k)`) rather than being output directly.

Separating wrapping keys into a distinct persistent fact (`!TrustedKey(k2)`) prevents wrap-and-decrypt key-type confusion, while `Wrap` (`senc(k1, k2)`) and `Unwrap` model exporting and importing keys under a trusted key (and may require updating `[sources]` lemmas so Tamarin links unwrapped keys to `CreateKey`).

**Running Tamarin specifications**
Specifications are written in `.spthy` files and checked from the shell with `tamarin-prover --prove <file>.spthy`.

