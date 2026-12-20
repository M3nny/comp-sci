A naive CPU runs $fetch\to decode\to execute$ one stage at a time, which is _inefficient_, since each operation needs $\geq 1$ clock cycles.

The first idea to address this problem was to make cycles shorter, that is: **increase the CPU clock**, however raising the clock _peaked around 2004 at about 4GHz_ because of power and heat.

Designers therefore started **optimizing the average case** with:
- Caches
- Speculation
- Multi-core
- Multi-threading

**Caches**
We recall that the memory is a hierarchy running from _small and fast_ (e.g. L1 cache) to _big and slow_ (e.g. DRAM).
The first load of an address (e.g. `0xCAFE`) misses at every level and goes to DRAM, the value is then copied into each cache level, so later loads are faster.

**Speculation and the branch predictor**
DRAM is slow, so on a branch that depends on a value in memory, the CPU _guesses_ the outcome and keeps going.
If the guess was right, it _commits_ the results, if it was wrong, it _rolls back_.

The guess comes from a [[Previsione del branch, interruzioni e ottimizzazione|branch predictor]], trained on past behaviour and simplified here to _one bit_ saying whether to take the branch.

### Side channels
Optimizing the average case means execution time depends on what the program does.

An attacker who only **observes** execution may learn secrets through a **side channel**, which can be described as: <u>any observable side effect of computation that an attacker could measure and possibly influence</u>.

**Constant-time programs**
Informally, these are programs that _resist attackers who can measure time_.

---
#### Flush+Reload
This is the first concrete attack, it **exploits the shared cache**, it is hard to fix and relatively easy to carry out:
1. Take an attacker that can measure the execution time of a program, then chose a victim
2. Find a line from the cache shared between the attacker and the victim and _flush_ it
3. Run the victim
4. Measure the time it takes to perform a memory read at the address corresponding to the evicted cache line (_reload_)

If the victim accessed the shared line, the access will be fast (data was cached), otherwise, the read will be slow.

The detailed implementation can be though of:
1. **Flush phase**:
	1. The attacker finds a code gadget (i.e. a vulnerable piece of code) in the victim
	2. Make sure attacker and victim share memory pages
	3. Flush the (hypothetical) shared array $A$ from the cache
2. **Run the victim**:
	1. The victim's gadget executes `y = A[N * 512]`, where $N$ is the secret, so that one line is now cached
3. **Reload phase**: 
	1. After gadget's execution, `A[N * 512]` is loaded in the cache
	2. The attacker scans $A$, measuring access time for each `A[i * 512]`, then for `i = N` the access will be fast, so the _secret is leaked_

The referred gadget in this case is:
```c
N = // SECRET
y = A[N * 512]; 
```

**Mitigations**
- _Detection_: look for anomalous cache hit/miss patterns using hardware performance counters
- _Software_: avoid secret-dependent memory accesses, disable page sharing/deduplication, and limit high-resolution timers
- _Hardware_: restrict `clflush` and make caches non-inclusive

---
### Spectre
Spectre exploits **speculative execution** to leak secrets, and it is part of a recent wave of **micro-architectural attacks** (i.e. attacks using side-channels induced by micro-architecture of a processor, for example: cache, timers, virtual memory).

Spectre **transiently bypasses** software-defined security policies (e.g. bound-checking, function call abstractions, memory stores) to leak secrets out of the program's intended code/data paths.

In **Spectre v1** (also called _Spectre-PHT_), the attacker _mistrains_ the branch predictor by poisoning the Pattern History Table (PHT):
1. Look for a code gadget including a condition
2. Run that code multiple times with an input s.t. the condition always holds (so training the branch predictor to take the "true" branch)
3. Run the code with a specially-crafted input making the condition false, now the CPU _mis-speculates_ and executes the "true" branch with wrong data
4. Finally, it looks for information left behind after the CPU discovered, it mis-speculated and rolled-back the computation (e.g. content of cache)

The detailed implementation can be thought of:
1. Find a code gadget (i.e.,a vulnerable piece of code) in victim
2. Mis-train the branch predictor
3. Choose a "malicious" index (out-of-bound) `x = N` for $A$
4. Suppose `B` and `A_sz` not in cache, `A[N]` (the secret) in cache
5. Call the gadget with `x = N > A_sz`
6. CPU mis-speculates and accesses `A[N]` (fast)
7. At that point, `B[A[N] * 512]` is loaded in the cache
8. CPU discovers that the condition was false, so it rollbacks
9. When control returns to caller (attacker) it just goes over `B[i * 512]` and measures access time: for `i = A[N]` the access will be fast, so the secret is leaked

The referred gadget in this case is:
```c
if (x < A_sz)
	y = B[A[x] * 512];
```


The **Spectre v1.1** variant uses a _speculative write_ instead of a read, and can be thought of:
1. Find a code gadget in the victim
2. Mis-train the branch predictor
3. Assume:
	- `A, A_sz, B, x = N` as before
	- `A[N]` contains a secret
	- `y` s.t. `A[y]` points on the return address on the stack
	- `z` points to an instruction accessing `B[A[N] * 512]`
4. If function bar returns during mis-speculation, the CPU loads `B[A[N] * 512]` in cache
5. Despite rollback, when control returns to caller (attacker) it just goes over `B[i * 512]` and measures access time: for `i = A[N]` the access will be fast, the secret is leaked again

The referred gadget in this case is:
```c
void foo () {
	if (x < A_sz)
		y = B[A[x] * 512];
}

void bar () {
	if (y < A_sz)
		A[y] = z;
}
```

#### Mitigating Spectre
Mitigations are **hard**, and the many variants make it worse, but the basic idea is to stop speculation from reaching data it should not.

**Fences**
A fence is a processor instruction that inhibits speculation.
On x86_64, we use `lfence` on all branches to inhibit speculation, and despite the name, `lfence` serializes execution completely, and no just loads.
```c
if (x < A_sz) {
	__asm__(“lfence”);
	y = B[A[x] * 512];
}
else {
	__asm__(“lfence”);
	/* … */
}
```

- _Good_: it mostly works
- _Bad_: it is very inefficient because it stops speculation entirely, and it requires recompilation
- _Improvement_: use static analysis to place fences only where needed, as MSVC does with known patterns

**Speculative Load Hardening (SLH)**
This adds an artificial _data dependency_ between the branch condition and the loaded pointer, using a mask that becomes all zeroes on a mis-speculated path (e.g. `y = B[(A[x] * 512) & mask]`).
```c
uint mask = ALL_ONES;

if (cond) {
	mask = !cond ? ALL_ZEROES : mask;
	// ...
	y = B[(A[x] * 512) & mask];
} else {
	mask = cond ? ALL_ZEROES : mask;
	// ...
}
```

The conditional move must be implemented without branching (e.g. with `cmov`).
- _Good:_ it is more efficient than fences, needs no static analysis, and extends to other variants with some changes
- _Bad_: it is still slow, because the mask must be known before the access even during speculation, it must be implemented carefully and still requires recompilation

**Other ideas**
- _Make secrets unreachable_: isolate them in separate processes, as Chrome and Firefox do
- _Reduce side-channel bandwidth_: use shadow micro-architectural state that can be discarded, less accurate timers, or added noise

Is Spectre fixed?
Only if we're willing to re-compile/re-design our system and make it slow.
>[Relevant xkcd](https://xkcd.com/1938/).

---
#### Lab: applied cache timing, flush+reload, and flush+flush
**Cycle counters, serialization, and noise**
Timers like `__rdtscp` (or `mfence` around `rdtsc`) measure elapsed CPU cycles, deterministic simulators (such as `gem5`) isolate measurements from OS/background noise, while code caching on the first iteration or shared cache blocks with adjacent globals (`OFFSET`) can distort timings if not accounted for.

**Cache flushing & thresholding (`_mm_clflush`)**
Explicit flush instructions evict target cache lines so subsequent accesses miss to lower memory levels, In flush+reload**, the attacker flushes lines, runs the victim, reloads addresses, and uses a calibrated `THRESHOLD` to spot fast accesses (cache hits) that reveal the secret index.

**Flush+flush (Timing `clflush` instead of reloading)**
In **flush+flush**, the attacker measures how long `clflush` itself takes after running the victim: flushing a cached line takes longer than flushing an uncached line (which can abort/finish faster).

Because it avoids reload memory reads in the measurement step, it evades detection schemes based on reload access patterns, though it still depends on calibration (`get_threshold`) and hardware/timer behavior.
