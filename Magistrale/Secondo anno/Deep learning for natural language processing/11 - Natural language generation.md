In this chapter we're going to focus on **decoding**.

### Training vs Generation in an Encoder–Decoder
**Training** involves _parallel predictions_, and _teacher forcing_: the decoder is fed the _gold_ target prefix (shifted right), and causal masking stops each position from seeing future tokens.
Because of this, all target positions can be predicted in a single forward pass.

For the translation example, the encoder reads "The cat sleeps" and the decoder works as follows:

|Pos|Decoder input|Gold target|
|---|---|---|
|1|`<BOS>`|Il|
|2|Il|gatto|
|3|gatto|dorme|
|4|dorme|`<EOS>`|

Each position has a loss $\mathcal{L}_t = -\ln p_t[y_t]$, the negative log-probability assigned to the gold token, then the total objective is:
$$\mathcal{L} = \sum_t \mathcal{L}_t = \mathcal{L}_1 + \mathcal{L}_2 + \mathcal{L}_3 + \mathcal{L}_4$$

Backpropagation combines the gradients from all token losses.

**Generation** is done _one token at a time_, at inference the target is unknown, so each selected token must be fed back as input for the next step.
The source is **encoded once** ($H_{enc}$) and the decoder consults it throughout.

The loop is:
1. Compute next-token probabilities from the latest decoder position
2. Select a token
3. Append it to the prefix
4. Repeat until `<EOS>` or a maximum length
>For example, `<BOS>` → "Il", then `<BOS> Il` → "gatto", and so on.

_Generation is therefore inherently sequential_, while training is parallel.
>Both use the same conditional prediction mechanism.

**Output layer**
The final decoder vector $s_t$ (shape $1 \times d_{model}$) is projected onto the target vocabulary and turned into probabilities:
$$z_t = s_t W_{vocab} + b_{vocab}, \qquad p_t = \text{softmax}(z_t)$$
where $W_{vocab}$ has shape $d_{model} \times |V_{target}|$ and $z_t$ (the logits) has shape $1 \times |V_{target}|$.

<u>Decoder layers build representations, whilst the output layer turns them into next-token predictions</u>.

### A Language Model Does Not Specify One Output
An autoregressive model defines a probability distribution over whole sequences:
$$P_\theta(y \mid x) = \prod_t P_\theta(y_t \mid x, y_{<t})$$

The _model supplies the "landscape"_ of probabilities, and the **decoding algorithm** decides _how to navigate it_.

The same model can therefore produce different text under different decoding strategies.

We can group **decoding goals** into four types:
1. _Searching for a high-scoring sequence_: greedy, beam search
2. _Sampling plausible continuations_: top-k, nucleus/top-p, temperature to add variety
3. _Satisfying output requirements_: such as formatting, length limits, or schema compliance
4. _Favoring external quality scores_: via reward models, RLHF, contrastive search, or domain-specific scoring

The **generation loop** has five steps:
1. Process the context through the decoder
2. Compute logits and probabilities
3. Apply the decoding strategy
4. Aelect and append the token, then repeat

Typical stopping conditions are an `<EOS>` token, a maximum token limit, or completing a required structural pattern.

---
### Deterministic Decoding

#### Greedy search
At each step, pick the most probable token:
$$\hat{y}_t = \arg\max_{v \in V} p_t[v]$$

It is simple and keeps only one hypothesis, but it never reconsiders.

>[!Example]
>If the distribution is "books" $0.50$, "notes" $0.30$, "doors" $0.20$, it immediately takes "books" and discards the rest.

**Why greedy can fail**
The best immediate token does _not necessarily lead to the best sequence_.

>[!Example]
>- Path A: $0.60 \times 0.50 = 0.30$ (greedy picks A first because $0.60 > 0.40$)
>- Path B: $0.40 \times 0.95 = 0.38$ (better overall)
>
>Greedy misses Path B because it ignores what happens later.

#### Beam search
Instead of committing immediately, **keep the best $B$ prefixes** (the beam width) at every step.

Prefixes are scored by cumulative log-probability:
$$\text{score}(\hat{y}_{1:t}) = \sum_{j=1}^{t} \ln p_j[\hat{y}_j]$$

The **procedure** is:
1. Extend every active prefix with candidate tokens
2. Score each extension by adding its next-token log-probability
3. Keep the best $B$ across all extensions (surviving paths can share the same parent)
4. Track completed sequences separately

Each distribution $p_j$ is computed using that candidate's own prefix.
>Example: $\text{score}(A1) = \ln 0.50 + \ln 0.50 = \ln 0.25 \approx -1.39$. Higher (closer to 0) is better.

Beam search widens the search while bounding cost, but it _prunes most possibilities_, so it does not guarantee the globally best sequence.

When decising **what does "best" mean**, three caveats appear:
1. _Raw scores favor short outputs_: every token adds a non-positive log-probability, so longer sequences accumulate more negative terms
2. _Higher probability is not necessarily better text_: models can assign high probability to generic or repetitive text
3. _Length normalization changes the ranking_: dividing by $T^\gamma$ gives
$$\text{norm\_score}(\hat{y}_{1:T}) = \frac{\sum_{j=1}^{T} \ln p_j[\hat{y}_j]}{T^{\gamma}}$$

With $\gamma = 0$ there is no adjustment, whilst with $\gamma = 1$ it is the average log-probability per token, larger $\gamma$ increasingly favors longer candidates.
>Search follows the scoring rule, so the rule should be chosen and evaluated according to the task.

---
### Sampling Methods

#### Plain sampling
Draw the next token randomly according to its probability:
$$\hat{y}_t \sim \text{Categorical}(p_t)$$

Over many runs, high-probability tokens ("books") appear more often, but every candidate can be selected.

Restarting five times from the prefix "Students opened their" might give books, notes, books, doors, books.
>A random seed makes this reproducible within a fixed setup.

**Why truncate the distribution?**
Sampling from the full distribution risks picking improbable, unnatural tokens.

Many individually unlikely tokens can collectively hold substantial probability mass (the _long tail_), so full sampling can land on unsuitable continuations.

But low probability does not mean wrong: rare names and technical terms often live in the tail, so aggressive truncation _removes noise but may also remove useful alternatives_.

#### Truncated sampling
All **truncation methods follow the same four steps**:
1. Build an _allowed candidate set_ $C_t$ using a rule (top-k, top-p)
2. _Set $\tilde{p}_t[v] = 0$ for tokens outside_ $C_t$.
3. _Renormalize_ the retained probabilities: $$\tilde{p}_t[v] = \frac{p_t[v]}{\sum_{u \in C_t} p_t[u]} \quad \text{for } v \in C_t$$
4. _Sample_ $\hat{y}_t \sim \text{Categorical}(\tilde{p}_t)$.

>[!Example]
>Keeping "the" (0.45) and "a" (0.22) gives a retained mass of 0.67, so the rescaled probabilities are 0.67 and 0.33.
>
>Filtering changes the distribution, while renormalization makes it valid again.

#### Temperature
Temperature $\tau > 0$ scales the logits before the softmax:
$$p_{t,\tau}[v] = \frac{\exp(z_t[v]/\tau)}{\sum_{u \in V} \exp(z_t[u]/\tau)}$$

- $\tau < 1$ (cool): sharper distribution, lower entropy, top tokens emphasized
- $\tau = 1$: the model's original distribution
- $\tau > 1$ (warm): flatter distribution, closer to uniform randomness

Temperature preserves the ranking of logits, so **greedy selection is unchanged** by any positive $\tau$.

It controls how concentrated sampling is, but _does not make output more factual or better calibrated_.

#### Min-p sampling
Min-p sets a threshold **relative to the most probable token** rather than a fixed absolute value:
$$p_{max} = \max_{v \in V} p_t[v], \qquad C_t = \{v \in V : p_t[v] \geq \mu \cdot p_{max}\}$$
with $\mu \in (0, 1]$, where a larger $\mu$ means stricter filtering.

After computing the cutoff, we keep the original probabilities in $C_t$, zero out the rest, renormalize, and sample.

The key property is that **it is adaptive**, with $\mu = 0.10$:
- _Concentrated distribution ($p_{max} = 0.60$)_: threshold $0.06$, so tokens like $0.04$ and $0.01$ are excluded
- _Diffuse distribution ($p_{max} = 0.15$)_: threshold $0.015$, so even a $0.03$ token stays eligible

When the model is confident the filter is strict, and when it is uncertain the filter relaxes.

##### Comparing the sampling controls

| Method          | What stays fixed                | What changes across steps                      |
| --------------- | ------------------------------- | ---------------------------------------------- |
| **Temperature** | Logit scaling factor            | Distribution sharpness (depends on the logits) |
| **Top-k**       | Candidate count                 | Probability mass retained                      |
| **Top-p**       | Cumulative-mass threshold       | Candidate count                                |
| **Min-p**       | Threshold relative to $p_{max}$ | Absolute threshold and candidate count         |

---
### Controlled Decoding
Controlled decoding **steers generation toward desired properties** or enforces explicit requirements, **without updating the model's parameters**.

There are **two forms**:
- _Soft guidance_: changes preferences by adjusting candidate scores, for example to reduce repetition, push a sentiment or style, or favor continuations likely to satisfy a future condition
- _Hard constraints_: restrict permitted outputs by blocking candidates that violate rules, such as a grammar, a JSON schema, or a prohibited token sequence
>Neither alone guarantees factual correctness.

**General framework**
Each candidate token's score combines three parts:
$$\text{score}_t[v] = \text{base}_t[v] + \text{guidance}_t[v] + \text{mask}_t[v]$$
- _Base_:  the model's preference (logits)
- _Guidance_: a bonus or penalty for a desired property
- _Mask_: it is $0$ for allowed tokens and $-\infty$ for blocked ones

The next token is then chosen either deterministically ($\arg\max$ of the score) or by sampling from $\text{softmax}(\text{score}_t)$.

Now that we've seen the general framework, we're going to discuss four concrete methods.

**Contrastive search**
Penalizes repetition by discouraging candidates whose hidden state is too similar to earlier tokens:
$$\text{score}_t[v] = (1-\alpha)\,p_t[v] - \alpha \max_{j<t} \cos(h_v, h_j), \qquad \hat{y}_t = \arg\max_{v \in C_t} \text{score}_t[v]$$
Here $C_t$ is the model's top-k candidates and $\alpha$ sets the strength of the similarity penalty, then selection is deterministic.
>It suits open-ended continuation.


**Reward-Augmented Decoding (RAD)**
Favors extensions with higher predicted reward, a reward model scores each candidate, $R_t[v] = \text{RewardModel}(\text{prefix} + v)$, and then:
$$\tilde{p}_t = \text{softmax}(z_t + \lambda R_t), \qquad \hat{y}_t \sim \text{Categorical}(\tilde{p}_t)$$
Computed over the top-k candidates, with $\lambda$ controlling reward strength.
>For example by using _sentiment steering_.

**Future Discriminators for Generation (FUDGE)**
Favors prefixes predicted to eventually satisfy a condition $c$, using a discriminator $D$: $$\text{score}_t[v] = \ln p_t[v] + \ln D(c \mid \text{prefix} + v)$$
followed by softmax and sampling.
>For example we could use this for making a poem line rhyme.

**Grammar constraints**
They represent a hard mask: $\text{mask}_t[v] = 0$ if allowed and $-\infty$ otherwise, then $\tilde{p}_t = \text{softmax}(z_t + \text{mask}_t)$.

One can sample or take the highest-probability allowed token.
>For example it is used for forcing valid JSON output.

In short, soft guidance changes preferences, while hard masking assigns zero probability to prohibited extensions.

---
### Diffusion (Masked-Diffusion) Generation
Diffusion decoding offers an **alternative to left-to-right autoregression**.

Instead of extending a prefix one token at a time, it **starts with all output positions masked** and _fills them in over several rounds_, keeping the prompt fixed.

| Autoregressive                       | Masked diffusion                             |
| ------------------------------------ | -------------------------------------------- |
| Extends a prefix one token at a time | Fills selected positions over several rounds |
| Uses only preceding tokens           | Uses visible context on both sides           |
| Usually left to right                | Positions can be revealed in any order       |

The initial state is: prompt $x$ = "The cat", continuation $Y^{(0)}$ = `[MASK] [MASK] [MASK] [MASK]`.

The scope here is an _absorbing-mask_ sampler, thus meaning that revealed tokens stay fixed.

**One sampling round** has three parts:
1. _Predict_: the model reads the prompt and current sequence $Y^{(r)}$ and produces a vocabulary distribution $p_{r,i} = \text{softmax}(z_{r,i})$ for every masked position $i$
2. _Choose which positions to reveal_: a schedule controls the masking ratio $\rho$. for example to go from 100% masked to 50% masked, each masked position is revealed with probability $$P(\text{reveal} \mid \text{masked}) = 1 - \frac{\rho_{r+1}}{\rho_r} = 0.5$$
3. _Sample and update_: for each selected position, sample $\hat{y}_i \sim \text{Categorical}(p_{r,i})$
>Prompt tokens, previously revealed tokens, and unselected masks stay unchanged.

The **schedule** decides _which positions_ become visible, whilst the **model's probabilities** decide _which tokens_ fill them.

>[!Example]
>From "The cat [M₁] [M₂] [M₃] [M₄]", positions 1 and 4 might be revealed together as "sat" and "mat" (one possible outcome, not exactly two reveals every round).
>
>| Round | Sequence                    |
>| ----- | --------------------------- |
>| R0    | The cat [M₁] [M₂] [M₃] [M₄] |
>| R1    | The cat [M₁] [M₂] the mat   |
>| R2    | The cat sat [M₂] the mat    |
>| R3    | The cat sat on the mat      |


Key points about **what changes between rounds**:
- _Context refinement_: the model recomputes predictions with the updated visible context, then revealed tokens like "the mat" help predict the earlier masked positions through bidirectional attention
- _Intra-round independence_: tokens sampled in the same round use the same pre-update context, so they influence each other only in later rounds
- _Speed vs coordination_: fewer rounds mean fewer sequential model evaluations, but fewer chances to condition on newly revealed tokens

**Generation** is _parallel within a round_ but _sequential across rounds_.
>Whether this yields faster wall-clock generation depends on the sampler, implementation, and hardware.

---
### Evaluating a Generation Strategy
We compare strategies under the **same model and prompts**: keep weights, prompt templates, and system context identical.

For sampling methods, **evaluate multiple runs** rather than one favorable example.

**Two trade-offs** to remember:
- _High sequence likelihood_ often correlates with _repetitive loops_
- _High temperature_ gives _diversity_ <u>at the cost of accuracy and constraint compliance</u>

|Dimension|Question|
|---|---|
|Task correctness|Does the output solve the task?|
|Grounding|Are claims supported by the supplied evidence?|
|Fluency & repetition|Is the text readable, without unwanted loops?|
|Diversity|Do repeated runs produce alternatives?|
|Constraints|Does the output meet required conditions?|
|Efficiency|What are the latency and memory costs?|

