The language model is still an autoregressive next-token predictor, what changes is **how we describe generation and learning**:
- _Prompt_ $x$: the instruction and input context
- _Policy_ $\pi_\theta$: the language model being trained, which defines next-token probabilities
- _Rollout_ $y = (y_1, \dots, y_T)$: a complete response sampled from a policy
- _Teacher_ $\pi_T$: a model providing demonstrations or probability-based guidance
- _Reference policy_ $\pi_{\text{ref}}$: a fixed model used as an anchor or regularizer (usually a copy of the initial SFT model)
- _Reward_ $R(x,y)$: a numerical evaluation of a response

The **loop** is:
1. The prompt goes to the policy, which produces a rollout
2. An evaluator assigns a reward
3. The policy is updated

### From learning text to learning behavior
**Pretraining** asks "what continuation is likely?" on naturally occurring text. 

**Supervised fine-tuning (SFT)** asks "what does an appropriate answer look like?" using curated instruction–response demonstrations.

**Preference-based alignment** asks "which responses should the model favor?" using comparisons, evaluations or rewards.

[[14 - Post training#Instruction Tuning Learning from Demonstrations|Instruction tuning]] teaches a model _how to follow tasks_, but not which of several valid answers is _better_.

**Alignment** adds an explicit notion of preference, usefulness and safety, practically speaking: it reframes language modeling as **utility maximization under human-defined preferences**, rather than likelihood estimation over a fixed dataset:
$$\max_\theta \log P_\theta(y\mid x) \;\longrightarrow\; \max_\theta\; \mathbb{E}_{x,\,y\sim\pi_\theta}\big[u^*(x,y)\big]$$

#### On-policy vs off-policy
This distinction is about _who produced the training responses_, not about which loss is used.

- **Off-policy**: a human or another model supplies the response, and the model sees those provided prefixes at every position, this is like a student studying worked solutions (e.g. standard SFT, distillation on stored teacher responses)
- **On-policy**: the current model generates its own response, receives feedback from a teacher or evaluator, and is updated, then generates fresh attempts, this is like a student attempting a problem and getting feedback on the steps actually taken (e.g. on-policy distillation, most RL loops)

It matters because at generation time the model must continue from _its own_ previous tokens.
>Training only on demonstrated prefixes may leave it unprepared for situations created by its own mistakes.

### SFT and distillation (token-level learning)
When dealing with **SFT**, at each position the demonstrated token is a one-hot target. 

The loss at position $t$ is:
$$L_t = -\ln \pi_\theta(y_t \mid x, y_{<t}), \qquad L_{\text{SFT}} = -\sum_{t=1}^{T} \ln \pi_\theta(y_t \mid x, y_{<t})$$
summed over response tokens only (not prompt or padding).

>[!Example]
>After "Students opened their", the demonstrated token is "books" and the student gives it 0.50, so $L_t = -\ln 0.50 = 0.693$.

In **distillation**, instead of a single target token, the teacher provides a full probability distribution over the next token, and the loss is the cross-entropy against it:
$$L_t = -\sum_{v\in V} \pi_T(v\mid x,y_{<t})\,\ln \pi_\theta(v\mid x,y_{<t})$$

>[!Example]
>With teacher probabilities (0.70, 0.20, 0.10) for books/notes/doors and student probabilities (0.50, 0.30, 0.20), this gives $L_t \approx 0.887$.

The difference from SFT is that every token contributes in proportion to the teacher's probability, not just one token with weight 1.

The shared prefix can come from a stored response (off-policy) or from the student's own generation (on-policy).

### RLHF: from teacher predictions to human preferences
**Distillation** uses a teacher's next-token distribution at a prefix.

**RLHF** uses _human comparisons of complete prompt–response pairs_.

The pipeline has three stages:
- Collect human comparisons
- Train a reward model
- Improve the policy with RL

>[!Example]
>For "Explain how to calculate 15% of 80 to a beginner", the preferred answer is "15% means 15 out of 100. Multiply 80 by 0.15 to get 12." and the rejected one is "By scalar multiplication, the result is 12."
>
>Both are correct, but the first better satisfies the requested explanation, this is precisely the kind of distinction SFT cannot express.

#### Formal setup: the latent utility model
Humans can't easily say _how good_ an answer is, but they can say _which of two they prefer_.

The framework assumes an unobserved utility $u^*(x,y)\in\mathbb{R}$, and that preferences are noisy observations of it:
$$P(y_1 \succ y_2 \mid x) = \sigma\big(u^*(x,y_1) - u^*(x,y_2)\big)$$
where $\sigma(z) = \frac{1}{1+e^{-z}}$ is the logistic sigmoid.

Learning means turning these comparisons into a scalar signal the model can optimize.

There are two routes:
- **Explicitly** approximate $u^*$ with a reward model (RLHF)
- **Emplicitly** optimize the policy directly (DPO)

#### Step 1: train a reward model
A reward model $r_\phi$ scores each prompt–response pair with one scalar (not a next-token distribution).

The same network (shared parameters $\phi$, a "Siamese" setup) scores both the preferred $y^+$ and rejected $y^-$ responses:
$$P_\phi(y^+\succ y^-\mid x)=\sigma(r^+ - r^-),\qquad \mathcal{L}_{RM}(\phi) = -\mathbb{E}\big[\ln\sigma\big(r_\phi(x,y^+)-r_\phi(x,y^-)\big)\big]$$

Gradients push the preferred score up and the rejected score down, and both branches' gradients are combined to update $\phi$, numerically:
- If $r^+ - r^- = 1$: $P\approx 0.731$, loss $\approx 0.313$.
- If $r^+ - r^- = 5$: $P\approx 0.993$, loss $\approx 0.007$.
- If $r^+ - r^- = 2$ (for $r^+=2, r^-=0$): loss $\approx 0.127$.
>The larger the margin in the correct direction, the smaller the loss.

#### Step 2: optimize the policy against the frozen reward model
**Expected reward**
For a fixed prompt the policy can produce many responses with different rewards:
$$\mathbb{E}_{y\sim\pi_\theta(\cdot\mid x)}\,r_\phi(x,y)=\sum_y \pi_\theta(y\mid x)\,r_\phi(x,y)$$

We can't enumerate all responses, so we sample $M$ rollouts and average: $\hat J = \frac{1}{M}\sum_{i=1}^M r_\phi(x,y^{(i)})$.

Sampling already reflects the policy's probabilities, so we must not multiply by them again.

The rewards stay fixed; the policy improves by shifting probability toward high-reward responses.

**Policy gradient**
Rewards aren't differentiable with respect to $\theta$, so we use a surrogate loss that weights the log-probability of each sampled response by an **advantage** $A(x,y) = r_\phi(x,y) - b(x)$, where $b(x)$ is a baseline (the estimated expected reward for that prompt, from past rollouts or a learned value model):
$$L_{PG}(\theta) = \frac{1}{M}\sum_{i=1}^M A(x,y^{(i)})\,\ln\pi_\theta(y^{(i)}\mid x),\qquad \ln\pi_\theta(y\mid x)=\sum_{t=1}^T \ln\pi_\theta(y_t\mid x,y_{<t})$$

- _Positive advantage_: encourages the sampled response
- _Negative advantage_: discourages it

During this update the sampled tokens, advantages and reward model are held fixed, and gradients flow only through the policy's log-probabilities.

**Expected reward defines what to improve**, the surrogate loss gives a gradient _estimate_ for improving it.

**KL regularization**
A reward model is imperfect, and pushing its score too hard invites reward hacking (undesirable behavior that scores well).

So RLHF keeps the policy close to a frozen reference:
$$J_{\text{reg}}(\theta)=\mathbb{E}\big[r_\phi(x,y)\big]-\beta\,D_{KL}(\pi_\theta\,\|\,\pi_{\text{ref}})$$ $$D_{KL}(\pi_\theta\|\pi_{\text{ref}})=\sum_y \pi_\theta(y\mid x)\ln\frac{\pi_\theta(y\mid x)}{\pi_{\text{ref}}(y\mid x)}$$
KL is zero when the distributions match and grows as the policy departs from the reference, $\beta$ sets the penalty strength.

During policy training, only the policy is updated: the reward model and reference stay frozen, the resulting gradient is:
$$\nabla_\theta J(\theta)=\mathbb{E}\Big[\nabla_\theta\ln\pi_\theta(y\mid x)\cdot\Big(r_\phi(x,y)-\beta\ln\frac{\pi_\theta(y\mid x)}{\pi_{\text{ref}}(y\mid x)}\Big)\Big]$$
- $\nabla_\theta\ln\pi_\theta$ is the current policy's log-probability gradient
- $r_\phi$ is the reward for the current output
- $\beta$ is the KL strength
- The log-ratio measures how far the policy deviates from the reference _on this specific sample_.
>This regularization helps but does not guarantee response quality.

### DPO: Direct Preference Optimization
**DPO** skips the explicit reward model, instead, it builds an **implicit score** from the policy and reference log-probabilities of each stored response (summed over response tokens with teacher forcing):
$$s_\theta(x,y)=\beta\big[\ln\pi_\theta(y\mid x)-\ln\pi_{\text{ref}}(y\mid x)\big]$$

and applies the same sigmoid loss structure as the reward model:
$$\mathcal{L}_{\text{DPO}}(\theta)=-\mathbb{E}_{(x,y^+,y^-)}\Big[\ln\sigma\Big(\beta\big[(\ln\pi_\theta(y^+|x)-\ln\pi_\theta(y^-|x))-(\ln\pi_{\text{ref}}(y^+|x)-\ln\pi_{\text{ref}}(y^-|x))\big]\Big)\Big]$$

- The first bracket is the policy's preference for $y^+$ over $y^-$
- The second bracket is the reference's

The loss measures how much more the new policy prefers $y^+$ than the initial model did.

$\beta$ acts as a temperature controlling how strongly preferences are enforced, and $\sigma$ maps the log-odds difference to a probability.


**RLHF vs DPO in one line**
- _RLHF first learns an evaluator_ and then trains the policy with RL on new rollouts (on-policy)
- _DPO constructs preference scores from the policy itself_, learns from a stored preference pair set, and updates the generator directly, with no separate reward model
>DPO is widely adopted.

### InstructGPT and ChatGPT: RLHF at scale
**InstructGPT** scales RLHF from a single prompt to over 10k prompts, in three steps:
1. _SFT_: labelers write demonstrations for sampled prompts, used to fine-tune GPT-3
2. _Reward model_: several model outputs per prompt are sampled, labelers rank them best to worst, and this ranking data trains the reward model
3. _RL with PPO_: new prompts are sampled, the policy generates outputs, the reward model scores them, and PPO updates the policy
>Steps 2 and 3 are repeated back and forth several times.

>[!Info]
>Qualitatively, GPT-3 tends to continue a prompt with more similar prompts (e.g., listing other "explain X to a 6 year old" requests), whereas InstructGPT actually answers it (explaining the moon landing, writing the frog poem).

**ChatGPT follows the same recipe** adapted to dialogue:
- SFT on conversations where trainers played both user and assistant
- RLHF with trainers ranking alternative completions, using PPO over several iterations
>OpenAI and similar companies disclose fewer details (data, parameters, model size) about ChatGPT, possibly for competitive reasons.

>[!Info]
>Media reports describe low-paid workers (for example in Kenya, the Philippines and Colombia) doing much of the labeling and toxicity filtering, which is an ethical dimension of alignment.

