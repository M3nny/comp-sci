Modern instruction-following language models are commonly built in three stages:

| Stage                               | Training signal                     | Main purpose                                    |
| ----------------------------------- | ----------------------------------- | ----------------------------------------------- |
| **1. Pretraining**                  | Large text corpora, self-supervised | Learn reusable language representations         |
| **2. Supervised fine-tuning (SFT)** | Task labels or response examples    | Adapt the model and teach instruction-following |
| **3. Preference optimization**      | Preferred vs. rejected responses    | Align behavior with desired qualities           |

**Post-training** is the umbrella term for everything after pretraining (SFT plus preference optimization).

**Alignment** means shaping model behavior to match human intent and values, with methods such as [RLHF](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback) and [DPO](https://en.wikipedia.org/wiki/Reinforcement_learning_from_human_feedback#Direct_preference_optimization).
>Fine-tuning and alignment are _both activities within post-training_.

**Pretraining** builds _raw capability_, while **post-training** _refines usability_.
>Not every model uses every stage, and the modern recipe goes beyond the original GPT, BERT, and BART setups (see: [GRPO](https://huggingface.co/learn/llm-course/chapter12/3b))

### Transfer Learning
**Transfer learning** means reusing knowledge learned on one task or domain to support another.

A model starts from _previously learned representations_ and parameters and _adapts them to a new problem_.

**The benefit is a strong starting point** that often reduces the labeled data and training time needed.

A **common NLP workflow** is:J
1. _Pretraining on a large text corpus_ (giving general language representations, including syntax, semantics, and some world knowledge)
2. _Fine-tuning on labeled task examples_ (giving a task-adapted model)

Transfer learning is the broader idea, pretraining followed by fine-tuning is one common way to implement it.
It covers both using **frozen representations** and **updating all weights**.

#### Full fine-tuning vs frozen backbone

|Feature|Classification-head only|Full fine-tuning|
|---|---|---|
|Pretrained backbone|Frozen|Updated|
|Task classifier|Updated|Updated|
|Representations|Fixed for a given input (in evaluation mode)|Adapt to the task|
|Training cost|Lower|Higher|

Both use a classification loss, the difference is **where gradients lead to parameter updates**: only the classifier head in the first case, all model parameters in the second.

>[!Tip]
>Transfer learning matters most in **low-data settings**.

---
### Fine-Tuning for Different Architectures

#### BERT: classification
Use the pooled `[CLS]` representation $r = h_{[CLS]}^{(L)}$ for a sentence-level prediction:
$$p = \text{softmax}(r\,W_{task} + b_{task}), \qquad \mathcal{L}_{task} = -\ln p[y]$$

where $y$ is the gold label.

Ordinary classification fine-tuning uses task labels only, with **no MLM corruption and no NSP**.

Two training strategies fit the same architecture: **full fine-tuning** (update BERT, its pooler, and the classifier) or, as previously discussed, **keep BERT and the pooler frozen and train only the classifier**.

![[BERT task types.png|417]]
The BERT figure shows how the same model handles different **task types**:
- _Sentence-pair classification_: both sentences are packed as `[CLS] Sent 1 [SEP] Sent 2`, and the class label is read from `[CLS]`
- _Single-sentence classification_: label read from `[CLS]`
- _Question answering_: question and paragraph are packed together, and the model predicts a start/end span over the paragraph tokens
- _Single-sentence tagging_: a label (e.g. `O`, `B-PER`) is predicted for each token

#### GPT: conditional generation
GPT has no separate encoder, so the source and target are serialized into **one sequence** processed by a causal language model.

>[!Example]
>`Translate... The cat sleeps.` (prompt) followed by `Il gatto dorme. <EOS>` (answer).

$$p_t = P_\theta(\text{next token} \mid \text{prompt}, \text{preceding answer}), \qquad \mathcal{L} = -\sum_t \ln p_t[y_t]$$

Prompt tokens are **excluded from the loss** (only the answer positions are predicted and penalized), but they remain visible as context through causal attention.

Gradients update the Transformer and vocabulary parameters, GPT thus learns an input-to-output transformation simply by continuing a serialized prompt.

#### BART: sequence-to-sequence
BART keeps the encoder and decoder separate:
- **Encoder input**: the source text ("The cat sleeps.")
- **Decoder input**: the gold target _shifted right_ (`<START> Il gatto dorme.`)
- **Decoder target**: the gold output (`Il gatto dorme. <EOS>`)
$$p_t = P_\theta(\text{next token} \mid \text{encoded source}, \text{preceding target}), \qquad \mathcal{L} = -\sum_t \ln p_t[y_t]$$
>The loss accumulates over valid target positions.

In full fine-tuning, gradients update the encoder, decoder, cross-attention, and embeddings.

_Cross-attention_ lets the decoder attend to the whole source.
>The same setup supports summarization and generative question answering.

### Catastrophic Forgetting
Learning new data can substantially **reduce performance** on previously learned tasks or domains.

Parameters often support several capabilities, so _updates_ for a new objective can _disrupt representations_ that earlier capabilities relied on.

>[!Example] Domain adaptation
>Continue training a general-domain language model on medical text.
>Medical performance improves, while general-text performance may deteriorate.

In order to **detect the issue** we can evaluate the same earlier task or held-out set before and after adaptation, using the same evaluation procedure.

#### Why it happens
Updates simply follow the new loss:
$$\theta \leftarrow \theta - \eta\, \nabla_\theta \mathcal{L}_{new}$$
This improves the new objective but may raise the loss on earlier tasks, because nothing in the objective protects old capabilities.

**Risk increases** with:
- _Narrow or shifted training data_: where earlier domains are poorly represented
- _Aggressive updates_: such as a high learning rate or prolonged adaptation, causing large parameter drift
- _No retention mechanism_: meaning no earlier data or preservation constraints

>Note that making every layer trainable does not inevitably cause forgetting, in fact: the data and the update procedure matter.

#### Forgetting vs overfitting
These are different problems:
- **Forgetting** is a drop in performance on _previously learned_ tasks or domains
- **Overfitting** is a drop in _generalization beyond the new training examples_
>They can occur together, but one does not prove the other.

#### How to reduce forgetting

| Strategy                                 | Mechanism                                                                                                                                |
| ---------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| **Smaller learning rates**               | Less aggressive updates; optionally different rates per layer                                                                            |
| **Freezing layers / gradual unfreezing** | Keep part of the representation fixed, start near the output and progressively unfreeze deeper layers                                    |
| **Regularization (EWC, L2-SP)**          | EWC (Elastic Weight Consolidation) protects parameters important to earlier tasks, L2-SP penalizes deviation from the pretrained weights |
| **Replay / rehearsal**                   | Mix earlier examples into the new-task training                                                                                          |
| **Adapters / LoRA**                      | Train small adaptation components while keeping base weights fixed                                                                       |

>[!Attention]
>Frozen **base weights are preserved exactly**, but active adapter or [LoRA](https://en.wikipedia.org/wiki/LoRA_(machine_learning)) updates _can still change, and potentially degrade_, earlier behavior.

