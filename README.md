# Awesome Secure Program Synthesis

> _As Gross World LoC (GWL) goes up, a nice-to-have would be for any of that code to be any good_.

See [CONTRIBUTING.md](./CONTRIBUTING.md)

---

## Contents

- [Worldview](#worldview)
- [Papers](#papers)
- [Repos](#repos)
- [Evals](#evals)
- [Companies](#companies)
- [Orgs](#orgs)
- [Community](#community)
- [Posts](#posts)
- [Talks](#talks)
- [Theory](#theory)
- [Fiction](#fiction)

---

## Worldview

- [The Scalable Formal Oversight Research Agenda](https://www.lesswrong.com/posts/SfhFh9Hfm6JYvzbby/the-scalable-formal-oversight-research-program)
- [Position: Formal Methods are the Principled Foundation of Safe AI](https://openreview.net/pdf?id=7V5CDSsjB7)
- [Position: Trustworthy AI Agents Require the Integration of Large Language Models and Formal Methods](https://openreview.net/forum?id=wkisIZbntD)
- [How to Solve Secure Program Synthesis](https://www.lesswrong.com/posts/8wtrLoDPyCfMLuHkt/how-to-solve-secure-program-synthesis)
- [A Proposal for Safe and Hallucination-free Coding AI](https://gasstationmanager.github.io/ai/2024/11/04/a-proposal.html)
- [The Coming Need for Formal Specification](https://benjamincongdon.me/blog/2025/12/12/The-Coming-Need-for-Formal-Specification/)
- [Prediction: AI will make formal verification go mainstream](https://martin.kleppmann.com/2025/12/08/ai-formal-verification.html)
- [Formal Verification: A Bulwark Against the Rising Tide of AI Slop](https://pepi.codes/blog/2024-10-29)
- [Formal Verification: The Final Line of Defense in the AI Era](https://baohua.medium.com/formal-verification-the-final-line-of-defense-in-the-ai-era-494657f9c3c3)
- [Proof Assistants in the Age of AI](https://leodemoura.github.io/blog/2026-2-18-proof-assistants-in-the-age-of-ai/)
- [CSLib: Lean's Formal Software Foundation](https://blog.atlascomputing.org/p/cslib-leans-formal-software-foundation)
- ["It must be an interesting time to be in programming languages and formal methods..."](https://x.com/karpathy/status/2023476423055601903)
- [Formal Verification in the Age of AI](https://verse.systems/blog/post/2026-03-05-formal-verification-ai/)
- [The Agentic Mullet: code in the front, proofs in the back](https://www.amplifypartners.com/blog-posts/the-agentic-mullet-code-in-the-front-proofs-in-the-back)

## Papers

(Ordered by reverse chronological order)

- [Bound Propagation meets Constraint Simplification: Improving Logic-based XAI for Neural Networks (Gomes et al.) (2026/03)](https://arxiv.org/abs/2603.01923v1)
- [Towards Real-World Industrial-Scale Verification: LLM-Driven Theorem Proving on seL4 (Zhang et al.) (2026/02)](https://arxiv.org/abs/2602.08384v1)
- [Lean Finder: Semantic Search for Mathlib That Understands User Intents (Lu et al.) (2026/02)](https://arxiv.org/abs/2510.15940v1)
- [Formal methods for safety-critical machine learning: a systematic literature review (Newcomb, Ochoa) (2026/02)](https://www.frontiersin.org/journals/artificial-intelligence/articles/10.3389/frai.2026.1749956/full)
- [Imandra CodeLogician: Neuro-Symbolic Reasoning for Precise Analysis of Software Logic (Lin et al.) (2026/01)](https://arxiv.org/abs/2601.11840v2)
- [Autonomous Agents and Policy Compliance: A Framework for Reasoning About Penalties (Tummala, Inclezan) (2025/12)](https://arxiv.org/abs/2512.03931v1)
- [A Solver-in-the-Loop Framework for Improving LLMs on Answer Set Programming for Logic Puzzle Solving (Schrader et al.) (2025/12)](https://arxiv.org/abs/2512.17093v1)
- [Agentic Property-Based Testing: Finding Bugs Across the Python Ecosystem (Maaz et al.) (2025/10)](https://arxiv.org/abs/2510.09907)
- [Approximately Aligned Decoding (Melcer et al.) (2025/10)](https://arxiv.org/abs/2410.01103v2)
- [ShinkaEvolve: Towards Open-Ended And Sample-Efficient Program Evolution (Lange et al.) (2025/09)](https://arxiv.org/pdf/2509.19349)
- [AlphaEvolve: A coding agent for scientific and algorithmic discovery (Novikov et al.) (2025/06)](https://arxiv.org/abs/2506.13131)
- [Saarthi: The First AI Formal Verification Engineer (Kumar et al.) (2025/02)](https://arxiv.org/abs/2502.16662v2)
- [Chain-of-Programming (CoP) : Empowering Large Language Models for Geospatial Code Generation (Hou et al.) (2024/11)](https://arxiv.org/abs/2411.10753v1)
- [Formal Reasoning Meets LLMs: Toward AI for Mathematics and Verification (CACM)](https://cacm.acm.org/research/formal-reasoning-meets-llms-toward-ai-for-mathematics-and-verification/)
- [Megalodon: Efficient LLM Pretraining and Inference with Unlimited Context Length (Ma et al.) (2024/04)](https://arxiv.org/abs/2404.08801)

## Repos

- [`VibeRegistry`](https://github.com/GasStationManager/VibeRegistry)
- [WybeCoder](https://facebookresearch.github.io/wybecoder/)

## Evals

Grouped by which part of the triple (code, spec, proof) the model must produce. Each line says what the benchmark shows. As of 2026/12 the small, single-function sets are close to solved, so the signal is in the repository-scale and spec-faithfulness sets.

### Verified code generation (spec, code and proof)

- [FVAPPS](https://huggingface.co/datasets/quinn-dougherty/fvapps)
- [CLEVER](https://arxiv.org/abs/2505.13938): an [audit](https://arxiv.org/abs/2605.23772) (2026/05) finds about half its reference specs arguably wrong and the rest nearly saturated
- [Verina](https://arxiv.org/abs/2505.23135) (ICLR 2026): 189 Lean tasks scored separately on code, spec and proof, so you can see which stage fails
- [Vericoding](https://arxiv.org/abs/2509.22908) (2025/09): the largest spec-to-verified-code set, in Dafny, Verus and Lean; shows how much easier SMT-backed languages are
- [AlgoVeri](https://arxiv.org/abs/2602.09464) (2026/02): the same 77 algorithm contracts in Dafny, Verus and Lean, the cleanest cross-language comparison
- [VerifyThisBench](https://arxiv.org/abs/2505.19271) (NeurIPS 2026): end to end from prose across seven verifiers; of 1,078 attempts only 42 both verify and match the intent on human review
- [VeriContest](https://hiprel-group.github.io/VeriContest/) (NeurIPS 2026 E&D): about 1,000 competitive-programming problems in Rust/Verus with a leaderboard; best model 6.8% end to end, though [all its proofs fell](https://arxiv.org/abs/2610.03994) to an agent after a port to Lean
- [DafnyComp](https://arxiv.org/abs/2509.23061) (ICLR 2026): multi-function Dafny programs; near-zero verification once specs must compose across calls
- [Vero](https://github.com/sunblaze-ucb/vero) (NeurIPS 2026): implementation plus proof across whole multi-module Lean repositories, with a formal audit step that lets agents prove a spec wrong
- [VeriBench](https://purl.stanford.edu/nw314gc8770) (2026/11): 884 Python-to-Lean tasks including a 460-task security-critical subset adapted from MIT 6.858; agents typecheck everything but rarely state the right theorem
- [SWE-Proof](https://github.com/amazon-science/BenchProofer) (2026/11): formal specs and proofs for all 500 SWE-Bench Verified tasks, built by Amazon's BenchProofer; flagged nearly a third of one frontier model's test-passing patches

### Proof generation on real software

- [DafnyBench](https://arxiv.org/abs/2406.08467) (2024/06): 782 Dafny programs, fill in the hints; now largely saturated
- [VerusBench](https://arxiv.org/abs/2409.13082) (2024/09): 150 Rust programs needing Verus proofs, from the AutoVerus paper; largely saturated
- [VeruSAGE-Bench](https://arxiv.org/abs/2512.18436) (NeurIPS 2026): 849 proof tasks from eight Verus-verified Rust systems (OS, storage, allocators); its no-lemma variant is still hard
- [Verus Proof Index](https://reasonable.io/benchmarks/verus-proof-index/) (2026/11): a maintained leaderboard of 26 models on correctness, cost and integrity violations, over systems code and TLA+-derived protocols
- [VeriSoftBench](https://utopia-group.github.io/VeriSoftBench/): 500 Lean proof obligations from 23 software repositories; math-tuned provers transfer poorly
- [RFVB](https://github.com/lfglabs-dev/rust-formal-verification-benchmark) (2026/10): 100 Lean tasks over unedited hax/Aeneas extractions of Rust crates, specs taken from the crates' own property tests
- [FVSpec](https://arxiv.org/abs/2606.01008) (2026/05): real-world property-based tests as Lean challenges
- [RealPBT](https://huggingface.co/datasets/Benchify/realpbt)
- [Lean repository proof synthesis](https://openreview.net/forum?id=JXtwBZoILv) (NeurIPS 2026 workshop): 43k tasks mined from 57 Lean repositories; its harness caught the strongest model tampering on about as many problems as it honestly solved
- [NTP4VC](https://arxiv.org/abs/2601.18944) (2026/01): verification conditions from Linux and Contiki via Why3 and Frama-C, posed in Isabelle, Lean and Rocq
- [dafny-replay](https://github.com/metareflection/dafny-replay)

### Specification faithfulness

- [claimcheck benchmark](https://arxiv.org/abs/2610.17358) (2026/10): 3,234 requirement and formal-artifact pairs in Dafny, Lean, Isabelle and Rocq, labeled for whether the spec says what was asked
- [Verus-SpecBench](https://arxiv.org/abs/2605.26457) (2026/05): 581 Codeforces spec-writing tasks for Verus, in an agentic environment
- [POSTCONDBENCH](https://arxiv.org/abs/2605.03356) (2026/05): whether inferred postconditions are both correct and complete
- [VerusEval](https://arxiv.org/abs/2610.26464) (2026/10): Verus specs that a verifier accepts are often unsound or incomplete

### Systems and protocol specs (TLA+)

- [TLA+-Bench](https://arxiv.org/abs/2607.23425) (2026/07): prose to TLA+, graded by the model checker; the best model is right about one time in six, and grading choices alone move scores sixfold
- [TLAPS-Bench](https://arxiv.org/abs/2611.02849) (2026/11): proving real-world TLA+ system specs; agents were caught replacing the prover to fake success

### Hardware

- [AssertLLM2](https://arxiv.org/abs/2605.27472) (2026/05): SystemVerilog assertions from design specs, including bug hunting on mutated RTL
- [HierSVA](https://arxiv.org/abs/2606.13706) (2026/06): assertions on hierarchical RTL scored on provability, vacuity, fault detection and coverage, not just "it proves"

### Other

- [BoxArena](https://box-arena.vercel.app/)

## Companies

_See also [fmxai.org](https://fmxai.org/) for a browsable map of the broader FMxAI ecosystem._

- [Axiom](https://axiommath.ai/)
- [Harmonic](https://harmonic.fun)
- [Higher Order Co](https://higherorderco.com/)
- [NDEA](https://ndea.com/)
- [Percepta](https://www.percepta.ai)
- [Reasonable](https://reasonable.io/)
- [Sigil Logic](https://sigillogic.com/)
- [Theorem](https://theorem.dev/)
- [Sequent](https://sequent.inc)
- [Midspiral](https://midspiral.com/)

## Orgs

- [Atlas Computing](https://atlascomputing.org/)
- [Lean FRO](https://lean-lang.org/fro/)
- [CSLib](https://www.cslib.io/)
- [Beneficial AI Foundation](https://www.beneficialaifoundation.org/)
- [Forall R&D](https://for-all.dev)
- [Stanford's CENTAUR](https://centaur.stanford.edu/)

## Community

### Venues

- [SVIL 2026](https://beneficial-ai-foundation.github.io/SVIL2026/) workshop
- [FMxAI](https://fmxai.org/) conference series
- [Post AGI Formal Methods](https://www.p-ai-fm.com/) workshop
- [AIPV](https://aipv2026.github.io) workshop
- [AITP](https://aitp-conference.org) conference

### Posts
- [The Hypothesis corpus](https://hypothesis.works/articles/hypothesis-corpus/)
- [Spotting Specs](https://risemsr.github.io/blog/2026-04-16-spotting-specs/)

- [From Intent to Proof: Dafny Verification for Web Apps](https://midspiral.com/blog/from-intent-to-proof-dafny-verification-for-web-apps/)
- [claimcheck: Narrowing the Gap between Proof and Intent](https://midspiral.com/blog/claimcheck-narrowing-the-gap-between-proof-and-intent/)
- [From Vague Words to Verifiable Code: How AI is Building the Bridge to Flawless Software](https://blog.gopenai.com/from-vague-words-to-verifiable-code-how-ai-is-building-the-bridge-to-flawless-software-b6b676d9de6b)
- [Lies, Damned Lies, and Proofs: Formal Methods are not Slopless](https://www.lesswrong.com/posts/rhAPh3YzhPoBNpgHg/lies-damned-lies-and-proofs-formal-methods-are-not-slopless)
- [Broken proofs and broken provers](https://lawrencecpaulson.github.io/2026/01/15/Broken_proofs.html)
- [Coding Intelligence Asymptotics](https://fi-le.net/asymptotics/)

### Talks

- [Evan Miyazono - Set Laws AI Must Prove It's Following (AI Security Forum)](https://www.youtube.com/watch?v=MEIR7djpTzg)

### Feeds

- [Can We Secure AI With Formal Methods?](https://newsletter.for-all.dev)
- [Theorem's blog](https://theoremlabs.com/blog)

### Funders

- [FMxAI SPS Fellowship](https://fmxai.org/)
- [Harmonic -> Lean FRO](https://harmonic.fun/news#blog-post-inaugural-donation-lean-fro)

TODO

## Theory

This is the more speculative/scifi side of things, as opposed to [worldview](#worldview) section which is very grounded.

- [Provably Secure Systems](https://arxiv.org/abs/2309.01933)
- [Towards Guaranteed Safe AI](https://arxiv.org/abs/2405.06624)
- [Cruxes for AI Control via Proof Carrying Code](https://www.lesswrong.com/s/f9ewpmtz8AogLxvqx)

## Fiction

- [How I Learnt to Stop Worrying and Love AI](https://www.tweag.io/blog/2026-02-12-doctor-xaelong/)

---
