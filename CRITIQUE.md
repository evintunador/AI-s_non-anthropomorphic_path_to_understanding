# Critique and Handoff Notes

**Subject:** *Challenging Anthropocentrism: AI's Non-Anthropomorphic Path to Understanding* (draft, ~late 2023, abandoned)
**Audience:** a philosopher picking this up cold
**Author of these notes:** an LLM review commissioned by Evin Tunador (ML researcher/engineer, not a philosopher), Aug 2026

---

## 0. What this document is

Evin drafted the paper in this repo around late 2023 and abandoned it, judging it outside his field. He asked whether it is worth reviving and whether it has holes that would make it embarrassing to post. This document is the resulting critique, written up so a qualified philosopher can evaluate the ideas without needing to reconstruct the ML background or wade through the draft.

Short version: **the thesis is defensible, the draft is not.** There is a good paper in the repo, but it is the one in the unfinished scratch note at the top of `main.tex`, not the one below it. The main jobs for a philosopher are (a) correctly identifying the opponent, (b) supplying a criterion for "understanding" that the paper currently lacks, and (c) deciding whether the resulting position is anything more than functionalism restated.

---

## 1. State of the draft

Read `main.tex` before `main.pdf` — the `.tex` contains material the PDF renders awkwardly and that you'll want to see.

Honest inventory:

- **~5 pages, of which the substantive content is maybe 1.5.** Section "Experiment 2" is a bare `\cite{}` with no body text at all.
- **The prose is verbatim GPT-3.5 output**, and reads like it: high fluency, near-zero information density, phrases like "the shackles of anthropocentrism" and "uncharted territories."
- **The appendix is the raw ChatGPT transcript** that generated the paper, including Evin's prompts in red.
- **A block of unfinished scratch notes sits above `\maketitle`** — bare URLs, a "counter to our argument" list, and one genuinely original idea (see §6).
- **The bibliography contains two entries.** There are no citations to any of the critics the paper attacks.
- A coauthor, Cal Reeves, is listed. Their current involvement is unconfirmed.

Treat the draft as a statement of intent, not a manuscript.

---

## 2. The thesis, stated charitably

Reconstructed in its strongest form, the argument is:

> **P1.** Critics deny that AI systems "understand" on the grounds that the mechanism by which the system achieves a task differs from the mechanism by which humans achieve it.
> **P2.** Making mechanism-similarity-to-humans a necessary condition on understanding is anthropocentric, and the history of science has repeatedly overturned such conditions (flight without flapping, computation without neurons).
> **P3.** There is empirical evidence that models trained on impoverished inputs (text only) develop internal representations of domains they were never explicitly trained on (2D layout, 3D depth, geographic space, time).
> **C.** Therefore these systems can *understand* via a non-human route, and the accusation of anthropomorphism levelled at those who say so is itself a symptom of anthropocentric bias.

The rhetorical hook — *"your accusation of anthropomorphism reveals your own anthropocentrism"* — is the paper's reason for existing.

Two of the three premises are in serious trouble.

---

## 3. Problem 1: P1 misidentifies the opponent

This is the central defect. The paper's argument is valid only against someone who holds that **understanding requires human-like mechanism**. Very few notable critics hold this, and none of the ones the paper gestures at do.

What the actual critics argue:

| Critic | Actual argument | Is it mechanism-chauvinism? |
|---|---|---|
| **Bender & Koller 2020**; **Bender et al. 2021** | *Form vs. meaning.* A system trained on linguistic form alone cannot acquire meaning, because meaning is a relation between form and communicative intent/referents. The octopus thought experiment. | **No.** A claim about the training signal's relation to the world. Brain similarity is irrelevant to it. |
| **Searle 1980** | *Syntax is insufficient for semantics.* | **No.** Searle explicitly allows that a machine could think; he denies only that symbol manipulation suffices. He is arguing about the *kind* of process, not its resemblance to neurons. |
| **Block 1981** ("Blockhead") | Behavioural equivalence is compatible with the absence of intelligence, as a giant lookup table shows. Intelligence is partly a matter of *how* the behaviour is produced. | **No** — though this is the nearest thing to a mechanism-based objection, and the most dangerous for the paper (see below). |
| **Marcus** | Compositionality, systematicity, robustness failures. | **No.** Functional/behavioural criteria. |
| **Shanahan 2024** | Ascribing "believes"/"knows" to a next-token predictor is a category error; the system lacks the right embedding in a linguistic community. | **No.** |

The paper attacks none of these, quotes none of them, and cites none of them. It contains **zero references to any opposing view** while accusing that view of a cognitive bias. A position paper that diagnoses an unnamed group with a bias, without a single quotation, reads as a rant regardless of whether the diagnosis is correct.

There is a real target in the vicinity — the popular-discourse move *"it's just matrix multiplication / just next-token prediction, therefore no understanding."* That **is** fallacious (it's a substrate/level-of-description confusion, close to what Dennett attacks with the intentional stance). But it is a folk argument, not the published critique, and a paper that conflates the two will be read as attacking the published critique via its weakest popular echo.

### 3.1 The Blockhead problem is the one that actually bites

Block's lookup-table argument is the strongest version of the sceptic case and the paper never confronts it. The "stochastic parrot" charge is best read not as *"models don't work like brains"* but as **"models are Blockheads"** — that their competence is stored rather than derived, an interpolation over a vast memorised corpus rather than a general capacity.

This reframing is bad news and good news:

- **Bad:** it means P1 is simply false, and with it the paper's entire rhetorical hook.
- **Good:** it makes the debate *empirical and gradable* rather than definitional. "How much of this competence is stored vs. derived?" is a question with measurable proxies. This is exactly where §6 picks up.

### 3.2 The reframe that saves the evidence

The paper's evidence is aimed at the wrong target but is genuinely relevant to the right one. Probing results showing that **form-only training induces referentially structured internal representations** are a direct empirical challenge to the Bender/Koller form-meaning firewall. That is a real argument with real evidence.

Two warnings before running with it:

1. **It has already been made.** Abdou et al. 2021 (colour terms aligning to CIELAB structure from text alone) makes precisely this argument, and it sits *in Evin's own notes* as an unread link. Patel & Pavlick 2022 extends it. Piantadosi & Hill 2022 gives the philosophical version (conceptual role semantics: if meaning is inferential role rather than reference, form-only training can suffice). Mollo & Millière 2023 ("The Vector Grounding Problem") is the careful treatment. Any revival must position itself against this literature, not rediscover it.
2. **It changes the paper's title and thesis.** "The grounding argument is empirically leaky" is a different (and better) paper than "understanding can be non-anthropomorphic."

---

## 4. Problem 2: P3 doesn't support C, and partly undermines it

### 4.1 The inference gap

The paper moves from *"a linear probe recovers latitude/longitude from the residual stream"* to *"the model understands space"* without argument. That inference **is the entire debate**. Everything contested lives in that step, and the draft simply steps over it.

Compounding this: **the paper never defines "understanding."** For a paper whose thesis is *"X should count as understanding,"* this is fatal rather than merely sloppy. As written the argument is unfalsifiable — no evidence could bear on it, because the predicate is unspecified.

This is the single largest place where philosophical work is needed. See §7.

### 4.2 The evidence points toward human-likeness, not away from it

Every result the paper cites is a model converging on structure **humans already have**: 2D spatial layout, 3D depth, latitude/longitude, temporal ordering. The title claims a *non-anthropomorphic path*; the evidence shows *the same destination*.

In places it's worse than merely orthogonal:

- **On Chen et al. (diffusion model depth):** 2D natural images are projections of 3D scenes and are saturated with monocular depth cues — occlusion, perspective, shading, texture gradient. These are the *same* cues the human visual system exploits. The claim that the model saw "no depth information" is imprecise, and the natural reading of the result is that it learned depth roughly as we do.
- **On LLM spatial/temporal representations:** the training corpus is human-written text describing human spatial and temporal experience. Recovering human-shaped structure from it is arguably *distilled anthropomorphism*, not an alien route.
- **The Platonic Representation Hypothesis** (Huh et al. 2024) argues representations converge across architectures and modalities toward shared structure. That literature actively cuts against the paper's framing.

### 4.3 The dilemma that has to be resolved

The paper needs to cleanly separate **mechanism**, **representation**, and **behaviour**, and say which of them it claims diverges from the human case. Then:

- **If the claim is "different mechanism, convergent representation":** this is multiple realizability. Putnam 1967. True, safe, and sixty years old. The paper would be re-arguing functionalism against opponents who are mostly already functionalists.
- **If the claim is "genuinely alien understanding":** there is currently no evidence for it in the draft. Every cited result shows convergence.

My read is that the honest, interesting, defensible position is a *third* one: **mechanism differs, representation converges, and the convergence is itself the evidence of understanding** — because arriving at the same low-dimensional structure from a radically different starting point is what distinguishes derived competence from stored competence. That thesis is coherent, is not simply Putnam, and connects directly to §6. But it is not the thesis in the draft, and note that it partly *abandons* the anti-anthropocentric framing in favour of a convergence argument.

---

## 5. Empirical caveats (ML-side, for your awareness)

Things a technical referee would raise. Flagged so you don't inherit them unknowingly.

**Probing methodology is contested.** That a probe can decode feature X from a model's activations does not establish that the model *uses* X. Hewitt & Liang 2019 (control tasks) is the standard cite; Belinkov 2022 surveys the problem. A sufficiently expressive probe can learn the task itself. Chen et al. mitigates this with causal interventions — lean hard on that, it's the strongest evidence in the set. Gurnee & Tegmark is careful but remains fundamentally correlational.

**There is a strong negative result on exactly this topic that must be addressed.** Vafa et al. 2024, *Evaluating the World Model Implicit in a Generative Model*: a model achieving near-perfect next-turn prediction on NYC taxi routes, whose *recovered implicit map* is full of physically impossible streets. High task performance, incoherent world model. This is the sharpest available counterexample to the paper's core inference and it is in the paper's own domain (spatial representation). Any revival that ignores it is not serious. Related: chain-of-thought unfaithfulness (Turpin et al. 2023; Lanham et al. 2023) and the reversal curse (Berglund et al. 2023), both systematicity failures that Marcus-style critics will cite.

**The grokking bridge in the scratch note is unsupported as stated.** Grokking is demonstrated mainly on small algorithmic tasks (modular arithmetic) with weight decay driving a memorisation→generalisation circuit transition. Gurnee & Tegmark never studied grokking. "Models grok, therefore we can say they understand space and time" joins two literatures that have not been joined. This is a home-turf error and technical readers will catch it immediately.

**The "ChatGPT draws a unicorn" example is the weakest evidence in the draft.** It comes from Bubeck et al. 2023 (*Sparks of AGI*), which is uncited in the bibliography, uses a closed model with unknown contamination, and reports non-reproducible cherry-picked outputs. Cite it properly with caveats or drop it.

---

## 6. What is actually worth saving

The scratch note above `\maketitle` contains the only original idea in the document, and it is a good one. Paraphrasing:

> During training a model first attempts to memorise the dataset, building an enormous number of shallow correlations. At some point it transitions ("groks") to a low-dimensional representation requiring far fewer parameters. It is this post-grokking regime that licenses claims like "the model represents space and time." We should accept *this* as understanding rather than requiring that it resemble the human route.

Why this is the paper:

1. **It converts a definitional dispute into a gradable empirical property.** Instead of arguing about whether "understanding" applies, it proposes a measurable criterion: compression into low-dimensional structure that (a) generalises out of distribution and (b) survives causal intervention.
2. **It answers Blockhead directly.** A lookup table is maximally *uncompressed*. If understanding tracks compression, the criterion cleanly separates stored from derived competence — which is exactly what the Blockhead/parrot objection demands.
3. **It has a respectable lineage** the draft doesn't know about: Solomonoff induction, Kolmogorov/Chaitin, the Hutter Prize, Schmidhuber on compression as comprehension, and recently Delétang et al. 2023 (*Language Modeling Is Compression*).
4. **It's in Evin's actual field.** It suggests experiments rather than assertions.

**The philosophical work this needs.** Stipulating "compression = understanding" to win a definitional argument is question-begging. The criterion has to be *motivated*: an argument that compression is the right criterion because it predicts and explains the things we care about when we care about understanding — counterfactual support, transfer, systematic recombination, explanation-giving. Without that argument it is a definition chosen to make the answer come out right. With it, it's a contribution.

Obvious objections to pressure-test:
- Compression is necessary but plainly not sufficient — PCA compresses and understands nothing. What does the criterion need alongside low-dimensionality?
- Is this just a reinvention of *systematicity* in information-theoretic clothing?
- What is being compressed — the data, or the world the data is about? The distinction may be where the grounding debate re-enters through the back door.
- Compression relative to *which* description language? Kolmogorov complexity is only defined up to choice of universal machine, and that constant may not be negligible at these scales.

---

## 7. Questions I'd most want a philosopher to answer

Ordered by how much they block progress.

1. **What criterion of understanding should the paper adopt, and how is that choice defended non-circularly?** Candidate families: inferential-role/conceptual-role semantics (Piantadosi & Hill's route); teleosemantic/causal-historical accounts (which likely rule *against* the paper); Dennett-style intentional-stance instrumentalism (which makes the question dissolve); a compression/derived-competence criterion (§6). Each yields a different paper.
2. **Once P1 is abandoned, is there any surviving anti-anthropocentric thesis, or does the paper simply become an anti-grounding paper?** I suspect the latter, and that the title should go. Worth a second opinion — I may be underrating the target described in §3.
3. **Is the "convergent representation from divergent mechanism" thesis (§4.3) meaningfully distinct from multiple realizability, or is it Putnam with better graphs?** If it is distinct, the distinction is the contribution.
4. **How much does the Blockhead framing actually help?** It makes the debate empirical, which is good, but it may concede more to the sceptic than the paper wants — it accepts that mechanism matters, which is exactly what the paper set out to deny.
5. **Does the compression criterion have a defensible philosophical motivation, or is it a stipulation?** (§6.)

---

## 8. Reading list

Cites are by author/year/title; verify venues before use — a couple of the venue attributions below are from memory and may be off by a year or a proceedings.

### The opponent, in its strongest form (all currently uncited — start here)
- Bender & Koller 2020, *Climbing towards NLU: On Meaning, Form, and Understanding in the Age of Data* (ACL). The octopus. **The paper cannot be written without engaging this.**
- Bender, Gebru, McMillan-Major & Shmitchell 2021, *On the Dangers of Stochastic Parrots* (FAccT). The actual source of the phrase the draft attacks.
- Searle 1980, *Minds, Brains, and Programs*.
- Block 1981, *Psychologism and Behaviorism* (Blockhead). See §3.1 — probably the most important item on this list.
- Block 1978, *Troubles with Functionalism* (China Brain).
- Harnad 1990, *The Symbol Grounding Problem*.
- Shanahan 2024, *Talking About Large Language Models* (CACM).

### The contemporary debate (this is a crowded field — novelty check)
- Mitchell & Krakauer 2023, *The debate over understanding in AI's large language models* (PNAS). A survey of this exact argument.
- Millière & Buckner 2024, *A Philosophical Introduction to Large Language Models* (two parts). Covers much of this ground rigorously.
- Piantadosi & Hill 2022, *Meaning without reference in large language models*. The closest published ally.
- Mollo & Millière 2023, *The Vector Grounding Problem*.
- Pavlick 2023, *Symbols and grounding in large language models* (Phil. Trans. R. Soc.).
- Andreas 2022, *Language Models as Agent Models*.
- Chalmers 2023, *Could a Large Language Model Be Conscious?* (adjacent, but sets the tone for how this genre is received).
- Putnam 1967, *Psychological Predicates* — for the multiple-realizability baseline the paper must clear.
- Dennett 1971/1987 (intentional stance), 1991 (*Real Patterns*).

### Evidence the paper uses or should use
- Chen, Viégas & Wattenberg 2023, *Beyond Surface Statistics: Scene Representations in a Latent Diffusion Model*. **Cited in draft.** Strongest of the set — has causal interventions.
- Gurnee & Tegmark 2023, *Language Models Represent Space and Time*. **Cited in draft.**
- Li et al. 2023, *Emergent World Representations* (Othello-GPT, ICLR) — the canonical emergent-world-model result, **missing from the draft**.
- Nanda et al. 2023, *Emergent Linear Representations in World Models of Self-Supervised Sequence Models* — the linear-probe follow-up to Othello-GPT.
- Hazineh et al. 2023, *Linear Latent World Models in Simple Transformers* (in Evin's notes, unread).
- Abdou et al. 2021, *Can Language Models Encode Perceptual Structure Without Grounding?* (in Evin's notes, unread; see §3.2 — this is a priority claim on the paper's best argument).
- Patel & Pavlick 2022, *Mapping Language Models to Grounded Conceptual Spaces* (ICLR).
- Huh et al. 2024, *The Platonic Representation Hypothesis* — cuts against the "alien path" framing.

### Counter-evidence that must be addressed
- **Vafa et al. 2024, *Evaluating the World Model Implicit in a Generative Model*.** The strongest counterexample. Non-negotiable.
- Turpin et al. 2023, *Language Models Don't Always Say What They Think*.
- Lanham et al. 2023, *Measuring Faithfulness in Chain-of-Thought Reasoning*.
- Berglund et al. 2023, *The Reversal Curse*.
- Hewitt & Liang 2019, *Designing and Interpreting Probes with Control Tasks*.
- Belinkov 2022, *Probing Classifiers: Promises, Shortcomings, and Advances*.
- Shardlow & Przybyła 2022, *Deanthropomorphising NLP* (in Evin's notes as "counter to our argument").
- Cohn 2023, *An Evaluation of ChatGPT-4's Qualitative Spatial Reasoning in RCC-8* (in Evin's notes; a spatial-reasoning *failure* result).

### For the compression thesis (§6)
- Power et al. 2022, *Grokking: Generalization Beyond Overfitting on Small Algorithmic Datasets*.
- Nanda et al. 2023, *Progress Measures for Grokking via Mechanistic Interpretability*.
- Varma et al. 2023, *Explaining Grokking through Circuit Efficiency* — the paper Evin's note actually cites.
- Liu et al. 2022, *Omnigrok*.
- Delétang et al. 2023, *Language Modeling Is Compression*.
- Solomonoff; Chaitin; Hutter; Schmidhuber on compression and comprehension.

---

## 9. Practical notes

- **The draft cannot be posted in its current form**, independent of the philosophy. GPT-3.5 prose is instantly recognisable in 2026, the appendix is a raw chat log, there are unfinished scratch notes above `\maketitle`, an unused `frog.jpg`, and a two-entry bibliography. Most venues and arXiv now expect disclosure of LLM use.
- **Novelty is a real concern.** In 2023 "models build world models and demanding brain-similarity is chauvinism" was contrarian. In 2026 it is close to the mainstream ML position. Mitchell & Krakauer and Millière & Buckner have covered the terrain. A revival needs a sharper contribution than the thesis as stated — which is the argument for the §6 direction.
- **Confirm Cal Reeves' involvement** before circulating anything under both names.
- **On tone:** the draft is framed as an attack ("attacking people with this anthropocentric bias," in Evin's own prompt in the appendix). Given that Bender et al. is politically charged terrain, a paper that both attacks and mischaracterises that work would attract attention of the wrong kind. Recommend dropping the polemical frame entirely.
- **Recommended path** (my view, non-binding): abandon the position paper; keep the compression/grokking criterion; make the anti-anthropocentrism material a one-paragraph motivation rather than the thesis. If the philosophical motivation in §6 holds up, the resulting paper is empirical, in Evin's field, and says something not already said.
