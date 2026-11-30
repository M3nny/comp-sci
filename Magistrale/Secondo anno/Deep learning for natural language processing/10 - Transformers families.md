Transformer models differ mainly in **how information flows** across the sequence, which internal components they use, and how they are trained to predict.

|Family|Information flow|Examples|
|---|---|---|
|**Encoder-only**|Bidirectional: every token sees the whole input|BERT, RoBERTa|
|**Decoder-only**|Causal: each token sees only the prefix (itself and earlier tokens)|GPT, Llama|
|**Encoder–decoder**|Bidirectional encoding of the source, causal generation of the target, linked by cross-attention|BART, T5|

>[!Tip]
>We compare models by their information flow, internal components, and prediction process.
>
>The underlying building blocks are largely shared. What changes is the **attention mask** and the **training objective**.

---
### BERT
**BERT(Bidirectional Encoder Representations from Transformers)** is a pretrained transformer encoder that builds **context-dependent** representations of text.

It has the following **characteristics**:
- _Bidirectional_: uses both preceding and following tokens
- _Encoder representations_: outputs a contextual vector for every input token (unlike static embeddings such as word2vec, where a word has one fixed vector regardless of context)
- _Pretrain and fine-tune_: trained first on large unlabeled text, then adapted to tasks (text classification, named entity recognition, question answering) by adding a small number of task-specific parameters
- _No decoder and no cross-attention_: it only extracts bidirectional context

**Base configuration**
- Layers $L = 12$
- Model dimension $H = 768$
- Attention heads $A = 12$
- FFN intermediate dimension $= 3072$
- Training context length $= 512$

**Changes relative to the original Transformer encoder**

| Component          | Original Transformer                    | BERT                                     |
| ------------------ | --------------------------------------- | ---------------------------------------- |
| Position info      | Sinusoidal (fixed) encodings            | **Learned absolute** position embeddings |
| Input construction | Token + position                        | **Token + position + segment**           |
| FFN activation     | ReLU                                    | **GELU**                                 |
| Training signal    | Predict translation targets via decoder | **MLM + NSP**                            |
![[BERT.png|201]]

#### Input
The input vector at position $t$ is the sum of three trainable lookups, all of dimension $d_{model}$:
$$h_t^{(0)} = e_t + p_t + e_{\text{segment}(t)}$$

>LayerNorm and dropout are then applied to this sum.

- **Position embeddings**: the position _indices_ (0, 1, 2, …) are fixed, but the _vectors_ are learned by backpropagation, with no explicit position labels
- **Segment embeddings**: segment $A$ gets vector $s_A$ and segment $B$ gets $s_B$, every token in a segment receives the same segment vector
- **Special tokens**: `[CLS]` is placed at the start and `[SEP]` separates segments and marks the end.

>[!Example]
>`[CLS] my dog is cute [SEP] he likes play ##ing [SEP]`.
>Note that "playing" is split into subword tokens.

#### Output
- **Token representations** $h_t^{(L)}$: used for token-level tasks (e.g. NER)
- **`[CLS]` representation** $h_{\text{CLS}}^{(L)}$: starts as a learned token embedding, but its final vector depends entirely on the specific input sequence, it aggregates information over the whole input and is used for sequence-level prediction

#### Pretraining
**Masked Language Modeling (MLM)**
Select positions, corrupt them, and predict the original tokens, for example: `[CLS] Students [MASK] their books . [SEP]` -> target "opened".

_15%_ of tokens are selected, and of those:
- _80%_ are replaced with `[MASK]`
- _10%_ are replaced with a random token (e.g. "cherry")
- _10%_ are left unchanged

The stored target is always the original token ("opened") in all three cases.
Selection decides _where the loss is computed_; replacement decides _what the model sees_, and only selected positions contribute to the MLM loss.

>[!Tip] Random/unchanged cases
>The random/unchanged cases exist because `[MASK]` never appears at fine-tuning time.
>
>Without them, the model could learn to care only about `[MASK]` positions. Keeping some inputs real forces it to build good representations for every token.

**Next Sentence Prediction (NSP)**
Input is `[CLS] Segment A [SEP] Segment B [SEP]`.

- _50% IsNext_: $B$ truly follows $A$
- _50% NotNext_: $B$ is a randomly sampled segment

The label is stored separately as the training target and is not an input token, then prediction is made from the `[CLS]` output.

**Shared encoder, two heads**
- _MLM head_: takes the selected positions $h_t^{(L)}$ -> Linear + GELU -> LayerNorm -> vocabulary projection -> softmax
- _NSP head_: takes $h_{\text{CLS}}^{(L)}$ -> Linear + tanh (the "pooler") -> two-class classifier -> softmax, trained with cross-entropy
$$\mathcal{L}_{MLM} = -\sum_{t \in I} \ln p_t[w_t], \qquad \mathcal{L}_{total} = \mathcal{L}_{MLM} + \mathcal{L}_{NSP}$$
where $I$ is the set of selected positions.

Both losses send gradients through the same encoder, but in practice, implementations average each loss over its prediction targets.

#### ReLU vs.GELU

|          | ReLU                                           | GELU                                                  |
| -------- | ---------------------------------------------- | ----------------------------------------------------- |
| Formula  | $\max(0, z)$                                   | $z \cdot \Phi(z)$                                     |
| Behavior | Hard cutoff: blocks negatives, keeps positives | Smoothly scales inputs, allows small negative outputs |

$\Phi(z)$ is the cumulative distribution function of the standard normal: the area under the bell curve to the left of $z$.
- $z = -1$: $\Phi(z) \approx 0.159$
- $z = 1$: $\Phi(z) \approx 0.841$, so $\text{GELU}(1) \approx 0.841$

![[ReLU vs GELU.png|352]]

GELU gradually suppresses negative inputs and preserves large positive ones, and it is _smooth around zero_.

---
### GPT
**GPT(Generative Pre-trained Transformer)** learns language representations through _next-token prediction_, then adapts them to supervised tasks.

**Base configuration**
- 12 layers
- $d_{model} = 768$
- 12 heads
- FFN dimension 3072
- context length 512 tokens (same sizes as BERT-base)

#### GPT vs BERT
They have similar blocks, but different context.

|Component|GPT|BERT|
|---|---|---|
|Self-attention|**Causal**|**Bidirectional**|
|Position embeddings|Learned absolute|Learned absolute|
|FFN activation|GELU|GELU|
|Normalization|Post-norm|Post-norm|
|Pretraining|Next-token prediction|MLM + NSP|

The key difference is **directionality of information flow and the training objective**, _not the block design_

![[BERT vs GPT.png|479]]

In GPT a position cannot access future tokens, in BERT a position sees both sides, but token identities are corrupted during pretraining.

#### Input
$$h_t^{(0)} = e_t + p_t$$

Token embedding plus learned positional embedding, both of size $d_{model}$.
GPT needs no segment embeddings and no MLM corruption, because ordinary token sequences are enough for language-model pretraining.

#### Causal attention
Each token can attend only to itself and earlier tokens:

|Input token|Accessible context|
|---|---|
|Students|Students|
|opened|Students opened|
|their|Students opened their|
|books|Students opened their books|

This corresponds to a **lower-triangular attention mask**: future positions are blocked. 

The _restriction applies in every layer_ ($H^{(0)} \to H^{(1)} \to \dots \to H^{(L)}$), and each layer has its own parameters.
Every position still gets a contextual representation, but only from the current and preceding positions.

#### Output
$$z_t = h_t^{(L)} W_{vocab}, \qquad p_t = \text{softmax}(z_t)$$
The output projection shares weights with the token-embedding table, $W_{vocab} = E_{token}^{\top}$, this is called **weight tying**.

With $y_t$ the correct next token aligned to position $t$:
$$\mathcal{L}_t = -\ln p_t[y_t], \qquad \mathcal{L}_{LM} = \sum_t \mathcal{L}_t$$
The same projection predicts the next token at every position in parallel, and the loss over all positions is backpropagated through the whole model.
>The model learns $P(w_t \mid w_1, \dots, w_{t-1})$.

---
### BART
**BART (Bidirectional and Auto-Regressive Transformers)** is a pretrained **encoder–decoder** that learns to **reconstruct corrupted text** (a denoising sequence-to-sequence model).

- **Bidirectional encoder** (BERT-like): reads the corrupted input with full context
- **Autoregressive decoder** (GPT-like): reconstructs the original text one token at a time

This is effective for generation, translation, summarization, and comprehension, note that encoder and decoder are **pretrained jointly**, not trained separately and then joined.

The **composed architecture** has:
- _Encoder layer_: bidirectional self-attention + feed-forward network
- _Decoder layer_: causal self-attention + cross-attention to encoder outputs + feed-forward network
- _Residual connections_ and layer normalization wrap each sublayer
- Encoder and decoder have _separate parameters_ and learn complementary roles

**Base configuration**

| Configuration            | BART-base | BART-large |
| ------------------------ | --------- | ---------- |
| Encoder / decoder layers | 6 / 6     | 12 / 12    |
| Model dimension          | 768       | 1024       |
| Attention heads          | 12        | 16         |
| FFN dimension            | 3072      | 4096       |

#### Comparison of the three models

| Feature            | BERT                     | GPT         | BART                              |
| ------------------ | ------------------------ | ----------- | --------------------------------- |
| Architecture       | Encoder                  | Decoder     | Encoder–decoder                   |
| Input attention    | Bidirectional            | Causal      | Bidirectional (enc), causal (dec) |
| Pretraining target | Selected original tokens | Next tokens | **Entire original document**      |
| Cross-attention    | Absent                   | Absent      | Decoder attends to encoder        |
![[BART.png|334]]

#### Pretraining
The encoder reads damaged text and the decoder must output the **complete original**.

**Corruption methods**:
1. _Text infilling_: replace a span with a single `<mask>`, this hides how many tokens are missing, so the model must also infer span length (e.g."Students `<mask>` books." replaces "opened their"
2. _Sentence permutation_: shuffle sentence order

Original large-scale recipe: spans cover about 30% of tokens, with span lengths drawn from a **Poisson distribution with $\lambda = 3$**, then sentences are randomly permuted across the document.

#### Input
$$h_i^{(0)} = \text{TokenEmbed}(\text{corrupted}_i) + \text{EncPosEmbed}_i$$
$$s_t^{(0)} = \text{TokenEmbed}(\text{prev\_target}_t) + \text{DecPosEmbed}_t$$

LayerNorm and dropout follow each sum.
The **token embedding table is shared** between encoder and decoder, but each side has its **own learned absolute position embeddings**, since source and target are separate sequences.

#### Output
Using the same form as GPT, with weight tying $W_{vocab} = E_{token}^{\top}$:
$$z_t = s_t^{(L)} W_{vocab}, \qquad p_t = \text{softmax}(z_t), \qquad \mathcal{L} = \sum_t -\ln p_t[y_t]$$
>Shapes: $[1 \times d_{model}] \times [d_{model} \times |V|] \to [1 \times |V|]$.

The decoder input is the target **shifted right** (START token first), and the target at each position is the next original token:

|Pos|Decoder input|Target|
|---|---|---|
|1|START|Students|
|2|Students|opened|
|3|opened|their|
|4|their|books|
|5|books|.|
|6|.|EOS|

The **goal** is to _predict the full original document_, including unchanged tokens, not only the masked slots.
>Words are shown for readability, the real units are subword tokens.

#### Training vs generation
**Training** feeds the corrupted source and the shifted original target, and computes all target-position losses in parallel, then gradients flow through the decoder, cross-attention, and into the encoder (end-to-end).

**Generation** works by encoding the source once, then extend the generated prefix one token at a time (START → Students, START Students → opened, ...).
>Both use the same conditional prediction mechanism.

#### Fine-tuning for downstream tasks

|Stage|Encoder input|Decoder target|
|---|---|---|
|Pretraining|Corrupted document|Original document|
|Summarization|Complete document|Reference summary|
|Generative QA|Question + supporting text|Reference answer|

For **generative tasks** we keep the full encoder–decoder and vocabulary prediction unchanged.


For **classification option** a task-specific classifier reads the final decoder representation at the sequence-ending position.
>Pretraining gives a starting point, then _supervised fine-tuning_ teaches the desired input to output transformation.

