Post-training has **three stages**:
- _Pretraining_: predicts the next token over large text collections, so the model acquires linguistic patterns and knowledge
- _Instruction tuning_: trains on instruction-response pairs, so the model learns to answer explicit requests
- _Preference optimization_: uses comparisons between candidate responses to align behavior with human expectations

The result is an **aligned assistant**, note that the last two stages are distinct and sequential.

The motivation is that **language modeling is not the same as assisting users**.

>[!Example]
>Given "Explain the moon landing to a 6 year old in a few sentences", base GPT-3 continued with more instructions ("Explain the theory of gravity to a 6 year old...") instead of answering.
>
>It predicted what text plausibly follows, not what the user wanted.
>In other words: <u>pretrained models are not aligned with user intent</u>.

### In-context learning vs instruction tuning
**In-context learning** places an instruction, _demonstrations, and the current input in the prompt_, and the model computes:
$$P_\Theta(y \mid \text{instruction}, \text{demos}, \text{input})$$
Only the input context and internal activations change, while the parameters $\Theta$ stay fixed and no gradient is computed.
>The examples convey the task, the label meanings, and the response format.

**Instruction tuning** instead uses _demonstrations as a training set_ and updates the parameters.

| |In-context learning|Instruction tuning|
|---|---|---|
|Where used|Inference prompt|Training dataset|
|Computation|Forward pass and generation|Forward pass, loss, backprop|
|Parameters change?|No|Yes|
|Persistence|Only the supplied context|Updated weights|

**Instruction tuning teaches general task-following behavior** across many diverse instructions, which gives _strong zero-shot generalization to unseen tasks_ without in-prompt examples.
>An instruction-tuned model can still receive few-shot examples to boost performance.

### Instruction Tuning: Learning from Demonstrations
The **dataset** consists of `(instruction, output)` pairs across many tasks, such as sentiment classification, translation ("Translate into Italian: 'The cat sleeps.'" → "Il gatto dorme."), and information extraction.

Training maximizes the likelihood of the demonstrated response $y$ given the prompt $x$, $P_\theta(y \mid x)$, by gradient descent.
![[FLAN style setup.png|628]]


The image above shows the **FLAN-style setup**: finetune on tasks including step-by-step reasoning, then evaluate on unseen tasks.
>See: [Introducing FLAN: More generalizable Language Models with Instruction Fine-Tuning](https://research.google/blog/introducing-flan-more-generalizable-language-models-with-instruction-fine-tuning/).

##### Formatting
Each example is serialized into one token sequence with marked roles, for example:

```
USER: Classify the sentiment of: "I loved this film."
ASSISTANT: Positive <EOS>
```

The **prompt** $x$ contains the instruction, the input, and the marker showing where the assistant answers.

The **response** $y = (y_1, \dots, y_T)$ is the _ground-truth answer_ plus an end-of-sequence token.

The exact _delimiters_ depend on the model's template (e.g. the [Alpaca format](https://huggingface.co/datasets/tatsu-lab/alpaca)).
- In **multi-turn conversations**, earlier turns simply _become part of the prompt_ for the next response
- **During training** _both parts are available for the loss_
- **At generation time** the model _receives only the prompt_

##### Attention masking
A **decoder-only** model puts prompt and response in one stream under **causal self-attention**, position $i$ may attend only to positions $j \le i$, which is implemented by an _additive mask_:
$$  
M_{ij} = \begin{cases} 0 & j \le i \\ -\infty & j > i \end{cases}, \qquad  
A = \text{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}} + M\right)  
$$

This prevents **answer leakage**, the last prompt position must predict $Y_1$ without seeing it, which makes it possible to train all positions in one parallel forward pass.

**Encoder-decoder** models work differently: the encoder uses unmasked _bidirectional attention_ over the prompt, the decoder uses causal self-attention over the response, and cross-attention lets the decoder see all encoder states.

##### Loss masking: prompt as context, response as target
In SFT the prompt is context only, and the loss is computed only on response tokens. For the prompt `Review: "Great!" Sentiment:` with response `Positive <EOS>`:
$$  
L_1 = -\ln P_\theta(\text{Positive} \mid x), \qquad  
L_2 = -\ln P_\theta(\text{EOS} \mid x, \text{Positive})  
$$
$$L_{total} = L_1 + L_2 \quad (\text{or averaged: } L \approx L_{total}/T)$$

The final prompt position ("Sentiment:") predicts the first response token, and all earlier within-prompt predictions are ignored (typically by giving them the label $-100$, which standard libraries skip).

The **loss mask** chooses _which predictions are scored_, while **causal attention** still _gives the model full visibility of the prompt_.

Masking the prompt targets focuses the model's capacity on generating good answers instead of reproducing instructions.

##### The SFT pipeline
We recall that one update goes through these steps:
1. Take an instruction-response example
2. Format it, tokenize it, and build the loss mask
3. Run a teacher-forced forward pass
4. Compute cross-entropy over the response targets
5. Backpropagate
6. Let the optimizer update the trainable parameters

The model learns to assign higher probability to appropriate response tokens given the instruction and the preceding response tokens.

The update can be **full fine-tuning** (all parameters) or **parameter-efficient fine-tuning (PEFT)** (e.g. [LoRA](https://huggingface.co/learn/llm-course/chapter11/4), which trains only a small subset or added components).

Training and generation differ in their prefixes.
- **In training (teacher forcing)**: the previous response tokens come from the gold demonstration
- **In generation (**autoregressive)**: they come from the model's own outputs


### Building instruction datasets
Demonstrations decide which tasks, formats, and behaviors the model practices. 

There are three main **sources**:
- _Existing NLP datasets_: with inputs and labels rewritten as instructions and responses
- _Human demonstrations_: where annotators write appropriate answers
- _Synthetic examples_: generated by another language model
>All sources go through a filtering funnel into a curated dataset.

**Quality criteria** are:
- Task diversity
- Response quality (correctness, clarity, compliance)
- Filtering (remove duplicates, invalid examples, contradictions)
- Keeping evaluation examples out of training
>Coverage and quality matter alongside size, and often more than raw volume.

### Generalization to unseen instructions
The goal is to _transfer instruction-following beyond memorized examples_.

**Transfer** can happen at three levels:
- A rephrased instruction
- An entirely unseen task
- A new output-format requirement

**Testing on unseen examples** checks whether the model can handle new questions
, while **testing on unseen tasks** checks whether it can handle entirely new kinds of problems.

**"Zero-shot"** here means _no demonstrations_ of the evaluated task appear in the prompt at inference.
>The model has still gone through pretraining and multitask instruction tuning.

### Evaluating Instruction Following
A likely response is not necessarily a correct or compliant one.

Cross-entropy measures how well reference responses are predicted, but **instruction following** also requires _checking what the response actually does_.

|Dimension|Example|
|---|---|
|Task correctness|Classification accuracy, extraction F1|
|Instruction compliance|Required keywords, number of items, length|
|Structural validity|Parse the output and validate a schema|
|Response quality|Human ratings of relevance, clarity, usefulness|

Fair comparison requires held-out prompts, identical decoding settings, and a consistent evaluation procedure across models.

#### MMLU
**MMLU (Massive Multitask Language Understanding)** is a multiple-choice benchmark over 57 subjects spanning STEM, humanities, social sciences, medicine, and law.

It is usually run 5-shot, with five answered development examples in the prompt to fix the output format, and the weights are frozen.

The predicted option is the label with the highest probability, and the metric is:
$$\text{Accuracy} = \frac{\sum \text{correct}}{\sum \text{questions}}$$
It shows that _accuracy varies widely by subject_ and that many are still near chance.

_MMLU measures knowledge and problem solving_, not conversational helpfulness, style, or instruction compliance, so it is complementary to the instruction-following evaluations above.

### From demonstrations to preferences
**SFT** gives the model a _prompt_ $x$ and a _demonstrated response_ $y$, and the goal is to increase the probability of that demonstration.

**Preference learning** gives a _prompt_ $x$, a _preferred response_ $y^+$, and a_ less-preferred response_ $y^-$, and the goal is to learn from the comparison.

Demonstrations specify desired outputs, while _preferences provide comparative supervision about quality_, which is often easier for humans to supply than writing perfect answers.

Both routes start from the SFT model and **differ in mechanism**:
- _RLHF_ fits a _reward model_ to human comparisons, then optimizes the policy against that reward (e.g. with [PPO](https://huggingface.co/blog/karina-zadorozhny/guide-to-llm-post-training-algorithms#ppo)), it requires stable reward modeling and RL training
- _DPO_ optimizes the policy _directly_ from preference pairs, with no separate reward model, this simplifies the pipeline by solving the implicit reward objective directly
