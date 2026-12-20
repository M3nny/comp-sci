In this chapter we're going to explore how **tools** give the model:
- Exact computation
- External knowledge
- The ability to act

**Agents** wrap a model in a loop so that it can choose what to do next based on what it observes.

### Why tools?
Reasoning alone cannot supply everything a task needs, so the model delegates.

|Need|Tool|Contribution|
|---|---|---|
|Exact calculation|Calculator or Python|Computes numerical results|
|External knowledge|Search or document retrieval|Supplies information beyond the context|
|Task execution|Code interpreter or API|Runs programs or actions|

>[!Example]
>Continuing the running example from the previous chapters, for "A jacket costs $80 and is discounted by 15%. What is the sale price?":
>1. The model identifies the computation $80 \times 0.85$.
>2. A calculator executes it and returns 68.
>3. The model communicates: "The sale price is $68."

To do this, the model needs to:
- Know which tools exist
- Their names and argument formats
- When a tool is useful
- How to interpret the result

The key principle is that **the model decides what to request**, while an _external program performs the operation_.

### A tool call is model output that software executes
A language model never executes anything itself, for this reason the surrounding program, called the **harness**, _connects generated requests to real tools_.

One **complete interaction** looks like this:
1. _The model generates a structured request_, for example `{"tool": "calculator", "arguments": {"expression": "80 * 0.85"}}`
2. _The harness validates and executes_ the request, the calculator returns 68
3. _The harness adds the result to the context_ as a tool observation
4. _The model resumes generation_: "The sale price is $68."

The responsibilities are kept distinct.
- The **language model** generates the tool name, the arguments and the subsequent response
- The **harness** validates requests, enforces permissions, executes tools and returns results
- The **tool** performs the operation and supplies an observation

In short, _generating_ a function call and _executing_ a function are separate operations, which is also where **safety controls** (validation, permissions) live.

### How does a model learn to use tools?
The training methods are the familiar ones, the training examples simply now include tool requests and observations.

|Approach|Guidance|Updates parameters?|
|---|---|---|
|Prompting|Tool descriptions and demonstrations in the context|No|
|Supervised fine-tuning|Recorded examples of successful tool interactions|Yes|
|Reinforcement learning|Rewards for successful tasks or valid, useful actions|Yes|

**SFT on tool interactions**
A recorded interaction has three parts:
- The assistant's tool call
- The tool observation
- The assistant's final response

The model is trained to predict the assistant's tokens (tool call and final answer) but _only reads the observation_, since the tool, not the model, produces it.

The loss is:
$$\mathcal{L}_{\text{SFT}} = -\sum_{t\in I}\ln \pi_\theta(y_t\mid c_t)$$

where $I$ is the set of assistant output positions (including tool-call tokens) and $c_t$ is the context before position $t$, which includes earlier tool observations.
>Observations supply context but are excluded from the prediction targets.

**RL on interactions**
The model samples tool-use trajectories and successful outcomes are rewarded, for instance code that passes an independent test.
The policy thereby learns which tool to call, with which arguments, and when to stop.

**Training vs execution**
An inference-time retry uses new feedback to change the _next action_, but normally does not update parameters.

Overall, tool use extends the interaction format, it does not require a fundamentally different architecture (see: [Toolformer: Language Models Can Teach Themselves to Use Tools](https://arxiv.org/pdf/2302.04761)).

---
### Agents: choosing what to do next
An **agent** combines a language model, tools, and a loop that adapts to observations. 

The loop is:
- The user gives a goal
- The model chooses the next action: either a tool call or a final answer
- If it is a tool call, the harness executes it and the observation enters the context
- Control returns to the model, and the cycle repeats

The loop ends on a **stopping condition**: the task succeeded, or a budget or step limit was reached.

>[!Example] Repairing a program
>The agent reads the code, edits a function and runs the tests. If a test fails, it inspects the error, revises, and runs the tests again.
>
>The next action depends on observations rather than on a sequence fixed in advance.

**From a fixed workflow to adaptive retrieval**
A single-pass retrieval workflow retrieves documents and then generates an answer. 

In **agentic retrieval**, the model decides whether to search at all, revises the query, inspects sources or uses another tool.
_Retrieval-augmented generation_ can therefore operate inside an agent loop.

### Scaling agent compute: coordination and checks
**Longer loops** and parallel agents _expand what a system can attempt_, but also _increase cost and the opportunities for failure_.

|Strategy|Potential benefit|Main difficulty|
|---|---|---|
|Longer single-agent loop|Explore, test and revise more solutions|Context growth, repeated work, accumulating errors|
|Multiple agents|Work on separable subtasks in parallel|Communication, conflicting changes, duplicated effort|

**Managing the interaction history**
Save results and artifacts outside the context window, maintain concise summaries and an experiment log, and retrieve relevant details when needed.
>Because summaries can omit information, the underlying evidence should be preserved.

**Verifying progress inside the loop**
Use independent checks such as held-out tests, reproducible execution logs or formal proof checking.

Evaluation files should be protected from modification, and tools restricted to the permissions the task requires (least privilege).
>Passing a finite test suite still does not guarantee complete correctness.

**Architecture**
A _coordinator agent delegates to worker agents_, they share artifacts and an experiment log stored outside the context window, and every agent action passes through an independent verification gate.

### How do multiple agents coordinate?
Separate model instances exchange task descriptions and results through a software-managed workflow.

- **A delegation contains** a specific subtask and relevant input, the expected deliverable, and constraints and completion criteria
- **A worker returns** a concise result, supporting evidence and artifact locations, for example a patch file and test output
- **Communication** is handled by the harness, which routes messages and artifacts into the receiving agent's context, agents do not automatically share hidden states or full conversation histories, and they may use the same model weights with different prompts and contexts
- **Coordination behavior** comes from the harness (communication rules) and from prompts that guide roles and delegation (SFT or RL can further train these behaviors)

>[!Example] Repair a bug and verify the fix
>- The coordinator reads the goal and code
>- Sends tasks to Worker A (diagnose and propose a patch) and Worker B (design regression tests)
>- Both return results and evidence, stored as shared artifacts (patch file, test output)
>- The coordinator integrates the patch and tests, runs verification, and then either revises or reports completion
>  
>See [Anthropic's multi-agent research system](https://www.anthropic.com/research/multi-agent-research-system).

