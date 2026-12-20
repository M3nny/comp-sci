In this chapter we're going to see how to get an autoregressive model to solve problems that need **intermediate steps** (e.g. arithmetic), and moves through a progression: first _prompting reasoning_ (no parameter updates), then _training it_ (parameter updates via SFT or RL), and finally _spending more computation at inference time_ (test-time scaling).

>[!Attention]
>A recurring caveat is that written reasoning is not guaranteed to be valid or to faithfully reflect what the model internally computes.

### In-context learning (few-shot prompting)
[[13 - Transformers scaling laws#In-context learning|In-context learning]] guides the model with demonstrations placed in the prompt, while the parameters $\theta$ stay **frozen**. 

The _examples establish the task and the answer format_, and the model continues the text conditioned on the whole prompt.

The **key limitation** is that answer-only examples _show what to output_ but _not the intermediate calculations_ that lead to it.

### Chain-of-thought (CoT) prompting
CoT extends the in-context examples from question–answer pairs to **question–reasoning–answer triples**.

>[!Example]
>Instead of "A: \$90", the demonstration says: "the discount is $0.10 \times 100 = \$10$, subtracting gives $100 - 10 = \$90$;, the sale price is $\$90$".
>
>For the new jacket question, the model then generates something like $0.15 \times 80 = \$12$, then $80 - 12 = \$68$.

**Why it can help**
The _intermediate result becomes part of the generated prefix_, so later tokens can attend to it when computing the final answer, in effect, the model gets extra decoding steps to compute with, even though $\theta$ never changes.

There are **two prompting variants**:
- _Few-shot CoT_: include worked reasoning examples in the prompt
- _Zero-shot CoT_: give no demonstrations, just ask for steps, for example with "Let's think step by step"

The generated reasoning **can contain errors**, and it is _not guaranteed to faithfully explain_ the model's internal computation.

### From prompting reasoning to training it
- **Prompting** _elicits_ reasoning
- **Training** _changes which solution trajectories the model favors_

We compare three approaches:

|Approach|What supplies guidance|Updates parameters?|
|---|---|---|
|CoT prompting|Instructions or worked examples in the prompt|No|
|SFT on solutions|Demonstrated reasoning and answers|Yes|
|RL with verifiable rewards|Evaluation of sampled answers|Yes|

#### Outcome reward and RL with verifiable rewards
Let the rollout $y$ contain both the reasoning trace and the final answer.

A simple outcome reward checks only the final answer:
$$R(x,y)=\begin{cases}1 & \text{if the extracted final answer is correct}\\ 0 & \text{otherwise}\end{cases}$$

For the jacket example, a verifier checks whether the final price is $\$68$.
The objective is to maximize expected reward over the policy's own samples:
$$\max_\theta\; \mathbb{E}_{y\sim\pi_\theta(\cdot\mid x)}\,R(x,y)$$

>The loop is: sample a solution, extract the answer, verify it, update the policy.

**What does this supervise?**
The reward evaluates only the final answer, but the policy update can _reinforce the entire sampled trajectory_, reasoning tokens included.

It does not certify that every intermediate step is valid, so **credit assignment** (deciding which tokens deserve the credit or blame) remains a challenge.

The advantage is that **outcome-based RL** can _improve problem-solving without requiring a human-demonstrated reasoning trace_ for every problem
>See [DeepSeek-R1](https://huggingface.co/deepseek-ai/DeepSeek-R1).

#### How RL favors successful trajectories
Take two sampled attempts at the previous jacket problem:
- **Attempt 1**: compute the discount, then subtract, the final answer $68, reward 1, this gets a _positive advantage_, which reinforces all tokens in the trajectory
- **Attempt 2**: compute the discount, then report it as the price, final answer $12, reward 0, this gets a _negative advantage_, which discourages all tokens in the trajectory

This connects directly to the [[15 - Policy optimization#Step 2 optimize the policy against the frozen reward model| policy-gradient surrogate]], where the sequence log-probability is weighted by an advantage (the reward relative to a baseline):
$$A(x,y)\sum_t \ln \pi_\theta(y_t\mid x,y_{<t})$$

The sum covers both reasoning and answer tokens.
>Across many problems and attempts, training can favor solution patterns that more reliably produce correct answers, without prescribing any one wording or reasoning path.

### Test-time scaling
After training, we can keep the parameters fixed and vary how much computation is spent producing an answer.

There are two main strategies.
- **Longer reasoning**: more tokens within a single trajectory, allowing more calculations, checks or revisions, this is _sequential_, and a _reasoning budget_ controls how much computation an attempt may use, and _budget-forcing methods_ can shorten or extend reasoning generation
- **Multiple attempts**: sample several trajectories, which explore alternatives and can be aggregated or verified, these can run _in parallel_ if hardware allows

**Self-consistency** is the standard aggregation example: sample multiple reasoning paths and pick the most frequent final answer.

**More computation does not guarantee improvement**: repeated errors and incorrect consensus (several attempts agreeing on a wrong answer) remain possible. 
>_Accuracy_ should be evaluated against both computational cost and latency, not by assuming longer output is better.

### Beyond more tokens: repeating internal computation
Instead of writing a longer visible trace, a model can spend extra computation by updating its **hidden representations** repeatedly.
>This is the **recurrent-depth** or **looped Transformer** idea (see [Looped Transformers: Thinking twice with the same weights](https://huggingface.co/spaces/dlouapre/looped-transformers)).

In **token-based reasoning**, the model generates an intermediate token, extends the prefix, and repeats until the final answer.

In a **looped Transformer**, the input representations pass through initial layers, then a **shared Transformer block** is applied several times with the same weights, and finally final layers produce the token prediction:
$$H^{(j+1)} = F_\theta\big(H^{(j)}\big)$$

Here $H^{(j)}$ is the hidden representation after loop iteration $j$, and $F_\theta$ is the same learned block reused at every iteration.
>More iterations add computation without adding distinct parameters.

An important design requirement: the model _must be trained to work with recurrent computation_.
>Simply repeating arbitrary layers of an ordinary pretrained Transformer does not reliably produce useful reasoning.

The two styles contrast as follows.
- An **explicit scratchpad** adds intermediate tokens to the prefix and creates readable text
- **Latent computation** repeatedly transforms hidden states and needs no textual trace
>Test-time scaling can increase generated reasoning, the number of attempts, or internal depth, and these can be combined.

### Reasoning budgets and what to trust
A budget is an opportunity, not a guarantee.

|Approach|What changes|Potential benefit|
|---|---|---|
|More intermediate tokens|Length of one attempt|Extra calculations, checks, revisions|
|More sampled attempts|Number of trajectories|Explore different paths, compare answers|
|External verification|Add a calculator, tests or another checker|Evidence beyond the generated explanation|

The **risks** are that:
- _Too little computation_ may cut off useful work,
- _Extra tokens_ may repeat mistakes or introduce new ones
- _Multiple attempts_ can agree on the wrong answer

Conceptually, _accuracy rises with compute but with diminishing returns_, and **adding an independent check** beats relying on the generated answer alone.

**What should we trust?**
A readable chain of thought helps humans inspect a solution, but it does not necessarily reveal the actual causes of the model's answer.

For verifiable tasks, check the result independently, output length alone is not evidence of better reasoning.

