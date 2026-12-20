Before roughly 2022, language models (GPT-2, GPT-3) stored facts in their weights (**parametric memory**) and relied on external retrieval (RAG) to compensate for limited reasoning.

They were mostly **pattern completers**, _weak at multi-step reasoning_, and the pipeline was fragmented (retriever plus generator).

As models scaled in compute, data and architecture, and gained instruction-following ability, **they began to generalize beyond their training text** and _showed internal reasoning behavior_ (planning, multi-step inference, decomposition). 

**Retrieval became an optional tool** rather than a core requirement.
Modern models behave more like **general problem-solvers** than search interfaces: they use chain-of-thought, planning, tool use and multi-step inference.

<u>Two lines of evolution made this possible</u>.

**Architectural changes**
- [RoPE](https://huggingface.co/blog/designing-positional-encoding) _positional encoding_
- _Efficient attention_ ([FlashAttention](https://huggingface.co/docs/text-generation-inference/conceptual/flash_attention), [MQA](https://pub.towardsai.net/multi-query-attention-explained-844dfc4935bf), [GQA](https://www.ibm.com/think/topics/grouped-query-attention), [sliding-window attention](https://www.geeksforgeeks.org/computer-vision/sliding-window-attention/)
- _Scalable architectures_ ([Mixture-of-Experts](https://huggingface.co/blog/moe), [expert parallelism](https://huggingface.co/docs/transformers/expert_parallelism))
- _Optimization and stability tricks_ such as mixed precision ([bfloat16](https://en.wikipedia.org/wiki/Bfloat16_floating-point_format), [FP8](https://en.wikipedia.org/wiki/Minifloat))


**Training strategy advances**
- _Compute-optimal scaling_ ([[13 - Transformers scaling laws|balance parameters against data, so smaller models are trained longer]])
- _Massive dataset curation_ and deduplication
- _Instruction tuning_ (SFT / post-training), and _alignment_ (RLHF with reward models, DPO / IPO / RLAIF)

---
### The modern Transformer block
Compared with the original GPT-style block, Llama-style models change four things:

|Component|GPT-style|Llama-style|
|---|---|---|
|Normalization|LayerNorm|**RMSNorm** (simplified layer normalization)|
|Positional information|Added to the embeddings|**RoPE**, applied inside attention to Q and K|
|Attention|Multi-head attention|**Grouped-Query Attention** (efficient attention)|
|Feed-forward activation|ReLU/GELU FFN|**SwiGLU** (learned gating)|

![[Modern transformer block.png|632]]

#### Feed-forward activation functions
- **ReLU**: $\max(0,z)$, blocks negatives and passes positives unchanged, simple and sparse, but has zero gradient for $z<0$
- **GELU**: $z\,\Phi(z)$, where $\Phi$ is the standard normal CDF, it smoothly scales values, suppressing large negatives and roughly preserving large positives
- **SwiGLU**: a gated construction with two learned projections, where one acts as a smooth gate on the other:
$$\text{FFN}(h)=\big[\text{SiLU}(hW_g)\odot(hW_u)\big]W_d,\qquad \text{SiLU}(z)=z\,\sigma(z)$$

The key distinction: ReLU and GELU act on individual values, whereas SwiGLU combines two vectors element-wise.

### Why decoder-only?
The field moved from encoder-decoder models to decoder-only ones for several reasons:
- **Unified objective**: a single next-token prediction loss $p(x_t\mid x_{<t})$, which scales cleanly and avoids complex masking schemes
- **Simpler architecture at scale**: one stack of Transformer blocks and one set of weights, which means easier distributed training, a smaller memory footprint and less communication overhead (this is crucial for models with 100B+ parameters)
- **Flexible prompting (in-context learning)**: zero-shot, few-shot and instruction prompting all work naturally because input and output live in the same sequence space, so prompting is just conditioning on text
- **Better for scaling laws**: scaling studies (Kaplan, Chinchilla) use autoregressive next-token prediction as the core objective, making decoder-only the most predictable architecture under scale

---
### Attention computation
In standard **multi-head attention (MHA)** there are $h$ query heads, $h$ key heads and $h$ value heads, each computing full attention independently:
$$Q\in\mathbb{R}^{h\times L\times d_k},\quad K\in\mathbb{R}^{h\times L\times d_k},\quad V\in\mathbb{R}^{h\times L\times d_v}$$

During autoregressive decoding, the **KV cache** (the stored keys and values of previous tokens) costs $O(h\cdot L\cdot d_k)$ memory, which is expensive for large models and long contexts.
![[MHA.png|285]]

**Multi-Query Attention (MQA)** keeps multiple query heads but only **one shared $K$ head and one shared $V$ head**, this shrinks the KV cache by a factor of $h$, at the price of a slight quality drop on some tasks.
![[MQA.png|313]]


**Grouped-Query Attention** is the middle ground, queries keep $h$ heads, while $K$ and $V$ have only $g$ sets ($g<h$), each shared among $h/g$ query heads:
$$K\in\mathbb{R}^{g\times L\times d_k},\quad V\in\mathbb{R}^{g\times L\times d_v},\qquad Q_i K_j^\top \text{ for } i\in G_j$$
![[GQA.png]]

where $G_j$ is the group of query heads that share $K/V$ set $j$.
>MHA and MQA are the two extremes ($g=h$ and $g=1$).

### Attention optimization
As models grew, **attention became the bottleneck**: cost and memory grow quadratically, $O(L^2)$, in sequence length, training becomes compute-limited, going from 2k to 8k, 32k and 100k context is hard, and **inference is slowed** because attention repeatedly reads the full $K/V$ tensors.

Earlier approaches **approximated attention with sparse patterns**.
![[Sparse attention.png]]
>Mistral uses sliding-window attention.

#### FlashAttention
**FlashAttention** is an _IO-aware reorganization_ of exact attention that fits the GPU memory hierarchy.

![[Memory hierarchy.png]]

- **CPU DRAM**: large but slow
- **GPU HBM (high-bandwidth memory)**: 40–80 GB, high bandwidth but high latency, every read/write costs time and energy, standard attention repeatedly moves large matrices to and from HBM, which is the main bottleneck
- **On-chip SRAM**: tiny (tens of KB per streaming multiprocessor) but orders of magnitude faster, so only small tiles fit

The idea is to compute attention in **tiles** instead of storing the full $n\times n$ matrices:
1. Load tiles of Q, K, V into fast SRAM
2. Compute scores for the current tile, $S_{ik}=Q_iK_k^\top/\sqrt d$ (a $B\times B$ block)
3. Update running softmax statistics (_online softmax_) and the weighted outputs
4. Combine contributions across key blocks without ever writing the full score or probability matrices to HBM, write only the final output.

Structurally there are two nested loops: the outer loop goes over K/V blocks (loaded into SRAM), and the inner loop goes over Q blocks (compute scores, update softmax, combine values, save output and statistics).

![[FlashAttention.png]]

|Property|FlashAttention|
|---|---|
|Result|Exact, up to numerical rounding|
|Attention memory footprint|Linear in sequence length (fixed head dimension)|
|HBM traffic|Reduced (not generally linear)|
|Arithmetic of dense attention|Still quadratic|

So FlashAttention speeds things up by **reducing expensive memory transfers**, not by eliminating pairwise token comparisons.

---
### Rotary Positional Encoding (RoPE)
The **original Transformer** _adds a positional vector to each token embedding_

**RoPE** instead _rotates the query and key vectors according to position_, before the attention scores are computed, so _attention becomes sensitive to relative position_.
![[RoPE.png]]


How it works:
1. Compute each token's query $q_i$ and key $k_i$
2. Split their coordinates into pairs
3. Rotate each pair by an angle determined by position, different pairs use different frequencies, values are ordinarily left unchanged
$$\tilde q_i=R_i q_i,\quad \tilde k_k=R_k k_k,\quad \text{score}_{ik}=\frac{\tilde q_i^\top\tilde k_k}{\sqrt{d_k}}$$

Because rotations compose, the positional part of the comparison depends only on the **relative offset** $j-i$: a pair at position $i$ is rotated by $i\omega$ and at position $j$ by $j\omega$, so their relative angle is $(j-i)\omega$.

For coordinate pair $m$ at position $t$, the rotation angle is $t\,\omega_m$, with the frequency schedule:
$$\omega_m=\frac{1}{10000^{2m/d_k}}$$

where $d_k$ is the query/key dimension and $m$ is the pair index starting at 0.
>Larger $\omega_m$ means faster rotation across positions, smaller means slower.

---
### Mixture of Experts (MoE)
A **dense layer** sends every token through the same FFN.
A **sparse MoE layer** replaces it with several parallel expert FFNs, and a learned **router** picks a small subset for each token.

The process is:
1. **Route**: compute expert scores (softmax over experts) and select the top-$k$ (typically top-1 or top-2)
2. **Transform**: process the token with the selected expert FFNs
3. **Combine**: take a weighted sum of their outputs
$$\text{MoE}(h_i)=\sum_{e\in S_i} g_{i,e}\,\text{FFN}_e(h_i)$$

Here $S_i$ is the set of selected experts for token $i$ and $g_{i,e}$ is the router weight for expert $e$.

![[MoE.png]]

The benefit is that total parameter capacity grows (even to trillions of parameters) without activating every parameter for every token, so compute per token stays modest: sparse but high-capacity.

>[!Example] Mixtral 8x7B
>Has eight experts per layer, two selected per token, about 47B total parameters and about 13B active per token.
>
>The costs are storing all experts, balancing their workload, and communication between devices.

---
### Case study: DeepSeek
DeepSeek illustrates both lines of evolution.
- **Architecture** (_DeepSeek-V3_) determines how computation is organized
- **Post-training** (_DeepSeek-R1_) determines how pretrained capabilities are encouraged and used

**How the models relate**
DeepSeek-V3-Base is the pretrained model, from it, _R1-Zero_ investigates reasoning through RL without an initial SFT stage, while _R1_ combines supervised stages with RL.

#### DeepSeek-V3
A decoder-only Transformer with sparse experts and efficient attention.

- **MoE layers**: a router selects _routed experts_ per token, plus a _shared expert_ that processes every token in the layer, it has 671B total parameters, about 37B activated per token (spread across the model, not a separate 37B model loaded per token)
- **Multi-Head Latent Attention (MLA)**: compresses what is cached for keys and values to cut KV-cache memory during generation, a learned projection $c_i=h_iW_{\text{down}}$ gives a compact latent vector, and the model caches $c_i$ plus a separate RoPE key component instead of full per-head K/V, the cache still grows with sequence length, just more slowly per token
- **Multi-Token Prediction (MTP)**: extra sequential modules predict further future tokens while preserving causal dependencies, each adding a cross-entropy loss, for example, with prefix "Students opened" the main model predicts "their", and an additional module, also given "their", predicts "books", this enriches supervision but does not automatically make generation parallel (the modules can optionally support [speculative decoding](https://huggingface.co/docs/text-generation-inference/conceptual/speculation)).
- **FP8 mixed-precision training**: 8-bit floating point for the expensive matrix multiplications (lower memory bandwidth, faster compute), with higher precision kept for stability-critical operations

#### DeepSeek-R1
- **R1-Zero**: starting from V3-Base, sample attempts, score them with _rule-based rewards_ (answer correctness and required format), and update the policy with RL (no initial SFT).
- **Final R1**: also uses supervised training stages in addition to RL
- **Distillation to smaller models**: a strong reasoning model generates curated solutions, and smaller models are fine-tuned on them with SFT, here distillation uses generated _text examples_, not full teacher probability distributions.

**GRPO (Group Relative Policy Optimization)** compares several attempts for the same prompt.

With $G$ sampled attempts and rewards $R_1,\dots,R_G$, the _advantage_ of attempt $i$ is
$$A_i=\frac{R_i-\text{mean}(R_1,\dots,R_G)}{\text{std}(R_1,\dots,R_G)}$$

Above-average attempts get positive advantages and below-average ones get negative advantages.

The group statistics replace a separate learned critic (value model).
>This is only one part of GRPO's full update, and GRPO predates R1.
>See [DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning](https://arxiv.org/pdf/2501.12948).

