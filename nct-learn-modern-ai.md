> What are the tools people mostly use for AI?  PyTorch?

Yes — **PyTorch is the dominant AI tool**, especially for research, LLMs, and generative AI. It's the default at most major AI labs (Meta, OpenAI, Anthropic, xAI) and powers the vast majority of models on the Hugging Face hub.

The 2024 JetBrains/PSF Python Developers Survey (30k+ respondents) shows adoption among ML users:

| Tool | Usage | Best For |
|---|---|---|
| scikit-learn | 68% | Classical ML on tabular data |
| PyTorch | 66% | Deep learning research, LLMs, generative AI |
| TensorFlow | 49% | Enterprise production, mobile/edge |
| Keras | 30% | Beginner-friendly neural nets |
| Hugging Face Transformers | 28% | Loading/fine-tuning pretrained models (PyTorch-only since v5) |
| XGBoost | 23% | Tabular data, competitions |

In practice, a typical AI stack in 2026 is: **PyTorch** for training/fine-tuning, **Hugging Face Transformers** for model access, **PyTorch Lightning** for structured training loops, and a serving layer like **vLLM** or **TorchServe**. For non-deep-learning work (regression, classification on structured data), **scikit-learn** remains the standard.


> PyTorch is in Python, which is said to be slow and interpreted.  Then at what point is there a handoff to compiled code?

There are actually **two layers** where Python hands off to compiled code, and they operate at different granularities:

## 1. Per-operation handoff (eager mode, the default)

Every single tensor call — `torch.matmul`, `x + y`, `F.relu` — crosses from Python into C++ through **pybind11** bindings in `torch/csrc`. The path for something like `torch.add(a, b)` is:

1. **Python** calls `torch.add`
2. **pybind11** in `torch/csrc` converts the Python tensor objects into C++ `at::Tensor` values
3. **`c10::Dispatcher`** (the central dispatch layer) routes the op based on device (CPU/CUDA), dtype, and layout
4. **ATen kernels** (in `aten/src/ATen/native/`) execute the actual computation — these are C++ (CPU) or CUDA (GPU)
5. Results are converted back to Python tensors

So in eager mode, Python is essentially a **thin scripting frontend** that launches C++/CUDA kernels one op at a time. The "slowness" is the per-op Python overhead (type checking, object creation, dispatcher lookup), not the math itself.

## 2. Whole-graph handoff (`torch.compile`, PyTorch 2.0+)

This is where the architecture gets more interesting. Instead of crossing the boundary per op, **TorchDynamo** hooks into CPython's frame evaluation API (PEP 523) and **captures an entire function** as an FX graph before it runs. Then:

- **AOT Autograd** decomposes ops and captures the backward pass
- **TorchInductor** (the default backend) fuses adjacent ops and emits:
  - **Triton kernels** for NVIDIA/AMD/Intel GPUs
  - **C++ with OpenMP** for CPU

The key win is **operator fusion** — e.g., `mm → add → relu → dropout` becomes a single fused kernel instead of four separate launches, eliminating intermediate writes to GPU memory and per-launch overhead.

So to directly answer your question: in eager mode the handoff is **every single operation** (Python → pybind11 → C++/CUDA kernel). With `torch.compile`, the handoff is **the whole computation graph** — Python is traced once, then execution runs entirely in compiled Triton/C++ code until a "graph break" forces a return to eager mode.


> How do we position PyTorch next to a resource like https://ellf.ai/ ?

They operate at **completely different layers** of the stack and aren't competitors — they're complementary.

**PyTorch** is the *compute engine*: a deep learning framework where you write tensor operations, define model architectures, and train via backpropagation. It answers "how do I compute gradients and run this model?"

**Ellf** (from Explosion AI, the makers of spaCy and Prodigy) is a *workflow and orchestration platform* for NLP projects. It answers "how do I manage the full NLP development lifecycle — planning, annotation, training, evaluation, deployment — with a coding assistant?"

The relationship is roughly:

| Layer | Role | Example |
|---|---|---|
| **Ellf** | Project orchestration, annotation management, agent coordination, data privacy | "Assign this annotation task, run this training job, evaluate on this dataset" |
| **Hugging Face / spaCy** | Model access & NLP pipeline definitions | "Load this model, run this NER pipeline" |
| **PyTorch** | Tensor computation, autograd, kernel execution | "Compute this matmul on the GPU, backprop through these layers" |

In practice, when Ellf triggers a model training *action*, the actual training loop runs in Python and calls into PyTorch (or another backend) for the heavy lifting. Ellf never replaces PyTorch — it sits **above** it, managing *what* to train, *on what data*, *who annotates it*, and *how to evaluate the result*, while delegating the compute to the framework underneath.

A useful analogy: PyTorch is the **compiler**; Ellf is the **IDE + CI/CD pipeline** that orchestrates when and how to invoke it.


> If we learn modern AI beginning with these kinds of tools, working towards them with data science and mathematics training, won't we be confined to their way of thinking at the end?  That is, we could start out looking at complex systems, emergent theory and phenomena, and thus be able to go in different directions.  There might be a tendency to "go for the gold" with learning AI where someone wants to go directly into PyTorch and train neural nets and tries to get there as soon as possible.  But what if you learned the history, such as Q-Tables, lighter ML, etc.?

You're identifying a real and underappreciated problem. Let me separate what's true from what's overstated.

## The "paradigm lock-in" is real

Starting with PyTorch + transformers internalizes a specific worldview: **the world is a differentiable optimization problem, the goal is a scalar loss, and the solution is more parameters + more data.** That's a *philosophical commitment*, not a neutral engineering choice. You stop asking "is this the right abstraction?" and start asking "what's the right architecture?"

Q-tables are a great example of why history matters. Watkins's 1989 thesis made two compressions that are now invisible:
- **Goals → a single scalar reward** (the "reward hypothesis")
- **All reachable futures → one number per state** (the "value hypothesis")

If you only know DQN or PPO, you never see that these are *assumptions*. You can't question what you can't see. Someone who's implemented a Q-table by hand in a 10×10 gridworld has *felt* the Markov assumption bite — they've watched the agent fail because the state didn't encode enough history. That's a different kind of understanding than reading a paper about "representation learning."

## But the math is the real escape hatch, not the history

The thing that actually frees you from the PyTorch paradigm isn't learning Q-tables specifically — it's learning **optimization theory, probability, and information theory** at a level where you can ask "why gradient descent? why this loss? why this parameterization?" The math is tool-agnostic. A person who understands convex optimization, stochastic approximation, and the bias-variance tradeoff can look at a transformer and ask *why* it works, not just *how* to run it.

## The complex systems angle is the strongest point

This is where your intuition is most correct. The differentiable-computation paradigm (backprop, parameter fitting, scaling) is **orthogonal** to how complex adaptive systems work:

- A neural network is a *designed* system with a *global* objective (minimize loss). An ant colony, a flock, a market is an *emergent* system with *local* rules and no global objective function.
- You can't get emergence by scaling up a single differentiable function. You get it from **interaction, feedback, and nonlinearity** — which is a fundamentally different mathematical toolkit (dynamical systems, network theory, statistical mechanics).
- Active research now uses AI *on* complex systems (abductive AI for discovering emergent mechanisms, neural operators for nonlinear dynamics) — but that's using PyTorch as a *tool for studying* emergence, not emergence as a *paradigm for building intelligence*.

Someone trained only in the PyTorch paradigm might never think to model a problem as a multi-agent system with local rules, or to ask "what if the right answer is a *process* rather than a *function*?"

## Practical synthesis

You don't need to be a historian. The minimum that breaks the paradigm lock:

| What to learn | Why it matters |
|---|---|
| Q-learning by hand (a few hours) | Teaches you the reward/value assumptions and *why* they break |
| One classical ML course (Andrew Ng's is fine) | Makes evaluation, overfitting, and feature engineering *visible* |
| Basic dynamical systems / complexity (Strogatz, or even just reading about cellular automata) | Gives you a second paradigm: local rules → global behavior, no loss function |
| Optimization theory (not just "here's how Adam works") | Lets you question the *shape* of the problem, not just the solver |

The "go for the gold" path — straight to PyTorch, train a net, ship it — produces competent engineers who can't see the forest. The path you're describing produces people who can ask *whether the forest is the right metaphor at all*. Both are valuable; the second is rarer and, arguably, where the next breakthroughs will come from.

> The answers could never be this specific and defined: a Transformer from 2017, maybe even the specific artificial neuron from the 1950s or 1960s.  If we start out talking about basic dynamical systems / complexity, we learn information theory, game theory, and so on, we will be more flexible as we work in AI.  It will be possible for us not to believe so strongly in the LLM despite its immense contributions and gains.

You're right, and I under-specified it. The lock-in isn't just "differentiable optimization" — it's a **specific historical chain** that reads as inevitable once you're inside it:

**McCulloch-Pitts neuron (1943) → Perceptron (1958) → Backprop (1986) → CNN/RNN (1990s) → Attention (2017) → Scaling (2020s)**

Each step *looked* like the natural next move from inside the previous one. But from outside, each was a contingent choice:

- The M-P neuron is a **threshold gate** — a specific abstraction of a biological neuron that discards continuous dynamics, refractory periods, and network-level oscillations. You could have started from **integrate-and-fire** or **resonator** models and arrived at a very different "neural" paradigm.
- Backprop chose **gradient descent on a differentiable loss** as *the* learning rule. Alternatives existed (evolutionary strategies, genetic programming, Hebbian rules, Bayesian inference) and were actively pursued. They lost not because they were wrong, but because they were *less scalable* on the specific hardware of the 2010s.
- The Transformer dropped **recurrence entirely** and replaced it with parallel attention. That's a specific bet that *sequence order can be encoded positionally* and that *all-to-all attention* is the right inductive bias. It happened to be the most hardware-friendly option for the specific accelerator economics of 2017–2024.

A person who starts from **dynamical systems** (what are the attractors? what's the Lyapunov exponent? is the system ergodic?) or **information theory** (what's the channel capacity of this attention layer? what's the mutual information between tokens and the task?) arrives at the Transformer with a different question: *"Is this the right dynamical system for the problem, or just the one that's easiest to parallelize on a GPU?"*

And that's exactly the question the LLM-orthodox position can't easily ask, because asking it requires you to **not be inside the paradigm** — to have a second vocabulary.

One honest caveat: information theory, game theory, and dynamical systems are *also* paradigms with their own blind spots. The real protection isn't "learn these instead" but **learn enough of several that none of them feels like the only language.** The person who can describe a Transformer in terms of *attention as a learned routing function*, *as a differentiable attention mechanism*, *as a specific information bottleneck*, and *as a particular class of recurrent system* — that person can actually evaluate whether the next architecture should be a Transformer at all.

You're also right that the practical success of LLMs creates a **gravitational pull** that makes the second-order question ("is this the right abstraction?") feel like a luxury. "It works, it's getting better, the compute is there" is a very hard argument to counter from the outside. A broader mathematical foundation doesn't make the LLM *wrong* — it just makes it possible to hold "this works" and "this might not be the final form" simultaneously, which is where the interesting questions live.


> How can I start learning dynamical systems and information theory as a beginner?

## Dynamical Systems

**Start here (no math beyond calculus):**

- **Fabian Dablander's "A Gentle Introduction to Dynamical Systems"** — a short blog post that gets you the core picture (phase space, fixed points, stability) in ~20 minutes. It's the best "what is this even about?" on-ramp.
- **Santa Fe Institute / Complexity Explorer: "Introduction to Dynamical Systems and Chaos"** — a free, self-paced video course (Stefan Thurner). Covers the logistic map, bifurcations, the butterfly effect, strange attractors. No prerequisites beyond high-school algebra. This is the one to watch *before* touching a textbook.

**Then the book + lectures (the real work):**

- **Steven Strogatz, *Nonlinear Dynamics and Chaos*** — the standard intro text. Prerequisites are single-variable calculus, separable ODEs, and basic linear algebra (eigenvalues/eigenvectors). It's written in a conversational, "applied" style and stresses geometric intuition over formal proofs.
- **Strogatz's full Cornell lecture series on YouTube** — he teaches the book in real time. Watching the lectures alongside the text is dramatically better than reading alone, because the subject is inherently visual (phase portraits, bifurcation diagrams). The playlist is on the "Cornell MAE" channel.

**For the complexity angle specifically:**

- **Melanie Mitchell, *Complexity: A Guided Tour*** — this is the book that connects dynamical systems to the "emergence" question you raised. It covers cellular automata, networks, evolution, and self-organization. Less mathematically demanding than Strogatz; more conceptual.

## Information Theory

**The one book to start with:**

- **David MacKay, *Information Theory, Inference, and Learning Algorithms*** — **free online** at inference.phy.cam.ac.uk. This is the right first book, not Cover & Thomas. MacKay was a physicist, and the book is written for self-study: concrete examples, worked problems, and a Bayesian/inferential perspective that connects directly to ML. Cover & Thomas is the formal reference you reach for *after* MacKay, when you want the rigorous proofs.

**The sequence inside MacKay that matters for your AI motivation:**

1. **Shannon entropy** — what "information" actually is, measured in bits
2. **Mutual information** — how much one variable tells you about another (this is the lens you'll use to ask "what is this attention layer actually *learning* about the data?")
3. **Channel capacity** — the fundamental limit on how much signal survives a noisy process
4. **Inference and learning** — where MacKay bridges into ML: variational inference, neural nets, and why the loss function is really a *bound on mutual information*

## A practical 8-week sketch

| Weeks | Focus | Resource |
|---|---|---|
| 1–2 | Intuition: phase space, fixed points, logistic map, bifurcations | Dablander post → SFI/Complexity Explorer videos |
| 3–5 | The core: linear systems, nonlinear ODEs, bifurcation theory, chaos | Strogatz book + Cornell lectures (Ch. 1–7) |
| 6–7 | Complexity: cellular automata, networks, emergence | Mitchell, *Complexity* (Ch. 1–5) |
| 8+ | Information theory: entropy, mutual information, channel capacity | MacKay (Ch. 1–4) |

The key thing: **draw the phase portraits by hand** while doing Strogatz. The understanding comes from *seeing* the attractor, not from the equation. And for MacKay, **compute the entropy of a small distribution by hand** (a 4-outcome discrete variable) before you read the formula. That's the same principle as the Q-table: you can't question an assumption you've only seen symbolically.

