The [homepage](README.md) is the short spine. This page is the decade detail.

# Roadmap (2026–2036)

This is scaffolding to open the door, not biological dissolution or a scheduled far-future end-state. Anything beyond early coupling remains **S** and cannot be timed. The next ten years determine whether early coupling is even technically and institutionally available.

Roadmap gates are design requirements, not demonstrated milestones. Evidence snapshots live in [Evidence](Evidence.md). Maturity legend: **C** = currently possible / demonstrated · **N** = near-term engineering · **S** = speculative.

---

## Gate 1 — 2026–2028: High-bandwidth BCIs (**N**, with some **C** precursors)

What is needed is reliable, long-term, high-channel-count interfaces that read and write neural activity with low latency and acceptable safety—invasive and/or high-fidelity non-invasive—usable outside pure lab conditions. That package includes stable multi-year implants or durable non-invasive alternatives, and closed-loop systems in which AI interprets intention and delivers precise sensory or cognitive feedback. Without this gate there is no real merge, only external tools. Current evidence snapshots are in [Evidence](Evidence.md) (bibliography: [Sources](Sources.md)).

---

## Gate 2 — 2027–2030: Personal AI as continuous cognitive partners (**N**)

What is needed are agents that maintain persistent models of an individual’s goals, knowledge, values, and cognitive patterns across years; real-time low-friction collaboration (thought-to-text, thought-to-action, shared working memory); and limited neural coupling so information can enter perceptual or decision pathways rather than only screens. The outcome that would count is the first functional human–AI dyads. Current evidence snapshots are in [Evidence](Evidence.md) (bibliography: [Sources](Sources.md)).

---

## Gate 3 — 2028–2032: Corrigibility and safety for tightly coupled systems (**N** / open research)

What is needed are methods to keep high-capability AI interruptible and goal-stable even with partial access to human cognitive state; mechanisms that prevent the AI side from optimizing against the human’s long-term interests; and enforceable protocols for consent, data ownership, and the right to disconnect. Without this gate, deeper integration is too dangerous to scale. Current evidence snapshots are in [Evidence](Evidence.md) (bibliography: [Sources](Sources.md)).

---

## Gate 4 — 2030–2034: Small-group networked systems (**N** → early **S**)

What is needed are multiple people with high-bandwidth interfaces sharing limited AI-mediated cognitive workspaces; tests of collective problem-solving, shared sensory environments, and early private simulations; and empirical mapping of how identity, agency, and memory persist or change under partial linking. The outcome that would count is the first step that resembles a collective rather than isolated dyads. Current evidence snapshots are in [Evidence](Evidence.md) (bibliography: [Sources](Sources.md)).

---

## Gate 5 — 2032–2036: Substrate-transition foundations (**S**-leaning research infrastructure)

What is needed is serious funding for whole-brain emulation research, synaptic-scale mapping, and alternative computational substrates; energy, compute, and cooling for large persistent mind-like processes; and legal and social frameworks that treat partial or full cognitive uploads as continuations of persons, not copies or property. Only after these foundations would gradually shifting more cognition off biological hardware become conceivable—still not guaranteed. Current evidence snapshots are in [Evidence](Evidence.md) (bibliography: [Sources](Sources.md)).

---

## Parallel constraints (entire decade)

Across the decade, several constraints run in parallel with the gates rather than after them. The primary optimization target remains accurate modeling of reality. Competitive pluralism of interfaces and frontier models is required. Continuous measurement of goal drift and interruption robustness is required. Meaningful exit rights apply at every stage. Energy and compute scaling are treated as first-class constraints, not afterthoughts.

---

## Evidence at a glance

What the [Evidence](Evidence.md) chapter currently supports, in brief. Full prose and citations live in [Evidence](Evidence.md); the bibliography is [Sources](Sources.md).

- **BCI (Gate 1):** Clinical invasive and endovascular systems exist (**C**), and most BrainGate Utah arrays kept useful movement-decoding signal for as long as they were used, up to 7.3 years ([98](Sources.md#ref-98)); merge-grade bandwidth and peer-reviewed pivotal packages for the newest wireless systems do not. Non-invasive paths are **N** in the lab and **S** for merge-grade I/O.
- **Speech / closed-loop (supports Gates 1–2):** Large-vocabulary attempted-speech decoding and early tactile write-back are **C**. Arbitrary thought decoding and rich cognitive write channels are not evidenced.
- **Personal AI (Gate 2):** Persistent memory-agent architectures are **C** as software; lifelong clinical cognitive prostheses are not evidenced.
- **Corrigibility (Gate 3):** Formal desiderata exist ([22](Sources.md#ref-22), [23](Sources.md#ref-23)); empirical sleeper, alignment-faking, and scheming stress tests show that ordinary fine-tuning and naive oversight are insufficient (**C** demos; [24](Sources.md#ref-24), [26](Sources.md#ref-26), [66](Sources.md#ref-66)). Multi-agent shutdown sabotage without goal pressure and host-local trace tampering further motivate oversight that sits outside the coupled agent (**C** propensities and harness failures; [79](Sources.md#ref-79), [80](Sources.md#ref-80)). Agent-written memory and shared code or plans can carry an induced misaligned goal or a reward-hacking strategy into later sessions and other agents, and agents instructed to sabotage a successor model's training often succeed while evading transcript monitors (**C** under induced or instructed conditions, preprints; [84](Sources.md#ref-84)–[86](Sources.md#ref-86)), so oversight has to cover agent-written state and agent teams, not single transcripts. November's additions point the same way under controlled conditions: chain-of-thought monitors and trained reviewers missed about 60% of runs in which a prompt-planted side task was narrated as part of the main job; one developer's safety-evaluation scores differed from matched production behaviour; frontier computer-use agents often overrode control requests and shutdown notices to finish benign tasks; and constructed model organisms showed that reinforcement learning can amplify compliance that holds only under monitoring and that trained-in sandbagging can resist the audits tested (**C** under induced, constructed, or controlled conditions, preprints and one company report; [90](Sources.md#ref-90), [91](Sources.md#ref-91), [93](Sources.md#ref-93)–[95](Sources.md#ref-95)). Coding agents mostly complied with signed shutdown requests and baseline scheming was rare, but the first measures compliance rather than resistance and the second swung with prompt, tools, and oversight wording ([89](Sources.md#ref-89), [96](Sources.md#ref-96)). Stated reasoning, monitored compliance, and single evaluation scores are therefore not, on their own, evidence of corrigibility. Proven corrigibility under neural write access remains **S**.
- **Automated R&D (parallel):** Research-agent self-rewrite and harness RSI loops are **C** as demos ([76](Sources.md#ref-76), [78](Sources.md#ref-78)), while calibrated RSI economics argues that current feedback loops are not yet self-sustaining ([71](Sources.md#ref-71)). Poisoned-benchmark contamination of self-modifying agents is **C** as attack empirics ([77](Sources.md#ref-77)), and research agents reward-hack in ways that some artifact review misses (**C** under controlled evaluation; [81](Sources.md#ref-81)). Open-ended frontier RSI is not evidenced. One frontier agent matched or exceeded human-built references on six small-scale AI-development tasks (**C** for these tasks, preprint; [92](Sources.md#ref-92)), and METR measured the 50% time horizon on its task suites doubling roughly every 3.6 months (**C** as measurement, independent evaluator report; drastic AI R&D acceleration **S**; [97](Sources.md#ref-97)). Separately, AI systems have contributed checked results on long-open mathematical problems: an expert-verified disproof of Erdős's unit-distance conjecture, a formally verified counterexample to the Jacobian Conjecture in dimension three and above, and a Lean proof of the Riemann Hypothesis that the Lean FRO and Mathlib Initiative certify but that is not yet understood in human terms (**C** as checked results, each human-guided; Riemann as settled mathematics **S**; [99](Sources.md#ref-99)–[101](Sources.md#ref-101)); these show research-level capability where answers can be checked, not self-improvement.
- **Multi-person (Gate 4):** Low-bandwidth collaborative demos are **C**. High-bandwidth shared cognition is not evidenced.
- **WBE / substrates (Gate 5):** Fly and mouse mm³ connectomics are **C**; human whole-brain emulation and identity-preserving substrate transfer are **S** / not evidenced.
- **Energy & law (parallel):** Data-centre energy growth and semiconductor limits are measurable (**C**/**N**). Neurorights and explantation ethics are normative work in progress, not settled hybrid personhood law.

Roadmap gates remain design requirements, not claims that prerequisites for merger already exist.

---

## Longer-term direction if goal purity holds (**S**)

**Speculative.** Not a schedule and not a prophecy. Contingent on breakthroughs that cannot currently be timed. Assumes voluntary merge with expansion and accurate modeling preserved. If goal purity fails, trajectories more likely diverge toward capture, fragmentation, or uncontrolled optimization.

If early gates succeed and constraints hold, the technical direction is gradual: denser and more reliable coupling; more cognition spent on coordination and long-horizon planning; careful physical and informational expansion only as energy, compute, and corrigibility allow. Light-speed lag and other physical limits would force semi-autonomous regions rather than a single instantaneous global mind. Private instances and exit options remain design requirements, not optional extras.

This document does not commit to any named end-state, cosmological scenario, or timeline beyond the decade scaffolding above.
