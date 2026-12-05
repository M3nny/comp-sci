For a model with $L$ layers and $d$ model dimension, the non-embedding parameters are approximately $N \approx 12 L d^2$.

Let's take as an example, the first GPT models.
All three models are decoder-only Transformers with causal attention, trained to predict the next token by minimizing:
$$\mathcal{L}_{LM} = -\sum_t \ln p_\theta(w_t \mid w_{<t})$$

| |GPT (2018)|GPT-2 (2019)|GPT-3 (2020)|
|---|---|---|---|
|Parameters|≈117M|up to ≈1.5B|up to 175B|
|Layers / dim (largest)|12 / 768|48 / 1,600|96 / 12,288|
|Context window|512|1,024|2,048|
|Training data|BooksCorpus (≈1B tokens)|WebText (≈10B tokens)|Common Crawl, Books, etc. (≈499B tokens)|
|Architecture notes|Original decoder stack|Pre-LayerNorm, new initialization|Alternating sparse and dense attention|
|Transfer setting|Supervised fine-tuning|Zero-shot prompting|Few-shot prompting|

- **GPT** pretrains and then updates the weights for a specific task
- **GPT-2** investigates task performance through text prompts alone
- **GPT-3** studies in-context demonstrations, again with no weight updates

### In-context learning
Fine-tuning adapts a model by gradient descent on task data, with a backward pass and updated weights $\theta^*$:
$$\theta \leftarrow \theta - \eta \nabla_\theta \mathcal{L}_{task}$$

**In-context learning** instead conditions a frozen model on examples placed in the prompt:
- The model computes $p_\theta(\text{answer} \mid \text{demos}, \text{input})$ using only a forward pass
- The weights never change, and no gradients are computed at test time

The model completes the pattern by _ordinary next-token prediction_, inferring the task rules from the structure of the prompt (for example, "sea otter $\Rightarrow$  loutre de mer" followed by "cheese $\Rightarrow$ ..").

A **"shot"** is one example input paired with its desired output, the three regimes differ only in how many demonstrations are given:
- _Zero-shot_: a task description and the new input, no examples
- _One-shot_: one demonstration
- _Few-shot_: several demonstrations

The **demonstrations convey the task**, the label vocabulary, and the output format. 

The target for the new input is withheld, and every prompt token counts against the context window.
>The answer is generated token by token right after the final prefix (e.g. "Sentiment:").

![[TriviaQA GPT-3.png|483]]
The TriviaQA figure from the GPT-3 paper shows _accuracy rising smoothly with model size_ in all three regimes, from 0.1B to 175B parameters.


_The gap_ between zero-, one-, and few-shot _widens with scale_, and at 175B the few-shot model matches or exceeds the fine-tuned state-of-the-art open-domain model. 

<u>Larger models absorb more knowledge and make better use of in-context examples</u>.

### Emergent capabilities
A capability is called **emergent** when it seems absent in small models but becomes measurable at larger scales.

>[!Attention]
>Some apparent emergence comes from how we measure success rather than the model.

Take a target answer of 12345:

|Model|Prediction|Digits correct|Exact match|
|---|---|---|---|
|Small|19800|1/5|0|
|Medium|12300|3/5|0|
|Large|12340|4/5|0|
|Very large|12345|5/5|1|

Partial credit shows steady improvement from 20% to 100%, while exact match stays at zero until every digit is right and then jumps to one.

The underlying improvement is gradual in both cases, a <u>sudden jump in a score does not by itself prove a sudden change in the model's underlying abilities</u>.

---
### What do we scale?
Three quantities are linked:
- $N$: number of **model parameters** (capacity)
- $D$: number of **tokens processed in training** (training exposure)
- $C$: training compute in **FLOPs**

>[!Attention]
>Note that $D$ counts token presentations, not unique data.
>A 1B-token corpus run for 3 epochs gives $D = 3$B, even though only 1B unique tokens exist.

For dense Transformers the compute is approximately:
$$C \approx 6ND$$
so doubling $N$ or $D$ alone doubles compute, and doubling both quadruples it.

The central design question of scaling is **how to split a compute budget** between $N$ and $D$.

#### Why $2N$ forward and $4N$ backward FLOPs?
**Forward pass**
For token $b$, output feature $j$ is:
$$y_j^{(b)} = \sum_i x_i^{(b)} w_{ij}$$

Each weight takes part in one multiplication and one addition per token, so the cost is about $N + N = 2N$ FLOPs per token.

**Backward pass**
With $g_j^{(b)} = \partial \mathcal{L} / \partial y_j^{(b)}$ the gradient arriving at output $j$, two gradients are needed:
- _Weight gradients_: used to update the weights: $\dfrac{\partial \mathcal{L}}{\partial w_{ij}} = \sum_b x_i^{(b)} g_j^{(b)}$, costing about $2N$ per token
- _Input gradients_: passed to the previous layer: $\dfrac{\partial \mathcal{L}}{\partial x_i^{(b)}} = \sum_j w_{ij} g_j^{(b)}$, also about $2N$ per token

So the backward pass costs $2N + 2N = 4N$, and the total is $2N + 4N = 6N$ FLOPs per token, multiplying by $D$ tokens gives $C \approx 6ND$.

---
### How to measure improvement?
Scaling studies measure how well a model predicts held-out text, using the average next-token cross-entropy:
$$L = -\frac{1}{T}\sum_{t=1}^{T} \ln p_\theta(w_t \mid w_{<t})$$
and the perplexity $PP = \exp(L)$.

Higher probability on the observed token gives lower loss and lower perplexity.
For example, if a small model gives $p(\text{"mat"}) = 0.12$ and a larger one gives $0.68$ for "The cat sat on the", the larger model has lower loss.
>Comparisons are only valid with the same evaluation text, tokenizer, and context protocol.

**Scaling laws predict language-modeling loss**, downstream task accuracy has to be evaluated separately.
![[OpenAI perplexity and intelligence.png|528]]
We can interpret "log-perplexity" as "cross-entropy", and the image above shows this quantity falling across successive model generations.

---
### More compute, or a different allocation?
Two experiments answer two different questions.

**Increasing compute**
Here we ask what the best achievable loss is with a larger budget, choosing $N$ and $D$ optimally.
![[Kaplan test loss.png]]
- Language modeling performance improves smoothly as we increase the model size, dataset size, and amount of compute used for training
- For optimal performance all three factors must be scaled up together
- Empirical performance has a power-law relationship with each individual factor when not bottlenecked by the other two

**Fixed compute (IsoFLOP)**
Here $C$ is held constant and the split between $N$ and $D$ varies.
Since $D \approx C / 6N$, a larger model forces fewer tokens, the loss curve is _valley-shaped_:
![[Hoffman IsoFLOP.png]]
- A small model trained on many tokens is capacity-limited (under-parameterized)
- A balanced allocation gives the lowest loss for that budget
- A large model on too few tokens is undertrained (data-limited)

So **making a model bigger within a fixed budget can hurt**, while a bigger budget allows a better balance.

>[!Info]
>Hoffmann et al. (2022) trained models at many sizes for each budget (from $6\cdot10^{18}$ to $3\cdot10^{21}$ FLOPs), located each valley, and extrapolated the optimal parameters and tokens to larger budgets.

### Scaling studies disagree
The two studies reach different conclusions about how to allocate additional training compute:

| Study                | Optimal $N^*$      | Optimal $D^*$      | Effect of 10x compute |
| -------------------- | ------------------ | ------------------ | --------------------- |
| Kaplan et al. 2020   | $\propto C^{0.73}$ | $\propto C^{0.27}$ | $N$ ×5.37, $D$ ×1.86  |
| Hoffmann et al. 2022 | $\propto C^{0.5}$  | $\propto C^{0.5}$  | $N$ ×3.16, $D$ ×3.16  |

**Kaplan** et al. argued that _model size should grow faster than the amount of training data_, in contrast, **Hoffmann** et al. challenged this assumption in their paper, introducing the _Chinchilla scaling approach_ (named after the model Chinchilla that he and others trained at DeepMind).

**Chinchilla** says to **scale both at the same rate**, each by $\sqrt{10} \approx 3.16$.
The Chinchilla study thus revised earlier advice by showing that larger models need proportionally more training data.
>Both are empirical fits that depend on experimental conditions and are not universal laws.

### Gopher vs Chinchilla
**Gopher** (DeepMind, 2021) and **Chinchilla** (DeepMind, 2022) were trained with comparable compute budgets but very different configurations:

| |Gopher|Chinchilla|
|---|---|---|
|Parameters|280B|70B|
|Training tokens|300B|1.4T|
|Tokens per parameter|≈1.07|20|

Chinchilla had _4x fewer parameters but 4.7x more training data_, yet outperformed Gopher.
![[MMLU Chinchilla.png|281]]

On MMLU (5-shot), Chinchilla scored 67.6%, compared with Gopher's 60.0%.

>[!Important]
>A smaller model trained on more data can outperform a larger, undertrained model.

**Two important distinctions**:
- _Scaling exponents_: describe how model size (N) and training data (D) should grow as compute (C) increases
- _Tokens per parameter (D/N)_: describes the training-data-to-model-size ratio in a particular model, Chinchilla's ratio of approximately 20 was an empirical finding, not a universal rule

**Training vs deployment**
Chinchilla's 20 tokens per parameter is optimal under its training-compute assumptions.

In practice, smaller models may be trained on even more data because they are cheaper to run at inference time, this is the distinction between _training-optimal_ and _deployment-optimal_ models.

---
### What scaling explains, and what remains
**Main findings and their implications**:
- Loss often follows predictable scaling trends, so small pilot runs can guide resource allocation
- Model size and training exposure interact, so papers should report $N$, $D$, and compute, not parameters alone
- Demonstrations can steer a frozen model, so prompt format and example selection need evaluation

**Limitations**:
- Lower language-modeling loss does not guarantee every desired behavior, task performance, reliability, and harms must be measured separately
- Data quality, duplication, and benchmark contamination all affect results
- Apparent capability jumps depend partly on the evaluation metric
- The training-optimal allocation may differ from the deployment-optimal one

A scaled pretrained LM can be prompted for tasks, but getting a base model to follow instructions reliably requires further training for the desired behavior.
