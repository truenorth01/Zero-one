# Changelog

## Version 0.4.21 — 16 December 2026
- Sources: ref 106, under a new literature-scan heading for 16 December 2026; primary sources opened before ingest. Ref 106: Lesser, Liu, Maus, Panigrahi et al., "Electron-affinity difference distributions as an organizing principle for superconductivity and the discovery of PtPb₃Bi", Nature Materials, 16 Dec 2026, DOI 10.1038/s41563-026-02819-9 (peer-reviewed), with the preprint arXiv:2510.07373, the Cornell Chronicle release of 16 Dec 2026, and the NSF AI Materials Institute note on the follow-up MPb₄₋ₓBiₓ family as companions
- Evidence: AI discoveries gains one block. PtPb₃Bi superconductor: **C** for a purpose-built machine-learning model (GP-Tc, a Gaussian process with human-designed features) correctly predicting a previously unknown superconductor and roughly its transition temperature (predicted about 2.93 K, measured 2.98 K), confirmed by synthesis and measurement. The block records that people designed the features, chose the candidate and did every experiment, that the model is not a language model or agent, and that the result is not self-improvement and not evidence for any merger gate ([106](Sources.md#ref-106))
- Not added: Hayden's preprint with Gemini 4 on passive quantum memory in three dimensions (arXiv:2611.21749) was checked for a possible ref 107. Its Lean 4 code is public, but the repository records its review status as author-verified, and no rebuild or check by anyone outside the authors was found, so it does not meet the bar of public Lean code plus an independent outside check. It stays on watch
- README: version line 0.4.21; the Automated R&D (parallel) bullet adds the PtPb₃Bi result with its label and citation; CITATION.cff: version 0.4.21, date 2026-12-16
- Open-problems / Roadmap: untouched; no gate status changed

## Version 0.4.20 — 14 December 2026
- Sources: refs 103–105, under a new literature-scan heading for 14 December 2026; primary sources opened before ingest. Ref 103: Claude (Anthropic), "A counterexample to the invariant subspace problem on ℓ²", Hexagon preprint 2612.00240v1, 2 Dec 2026, with the anthropics/formal-math Lean folder, the Go Check Yourself audit, and Quanta Magazine as companions. Ref 104: OpenAI manuscripts on exotic four-spheres, 4 Dec 2026 (family 381), with the openai/math scope notes, Sutherland's verification files, the Go Check Yourself audit, Qiuyu Ren's diary, and Scientific American as companions. Ref 105: OpenAI, "Schanuel's conjecture", released 12 Dec 2026 (family 382), with the openai/math scope notes and history, Sutherland's verification-status page, and New Scientist as companions
- Evidence: AI discoveries gains three blocks. Invariant subspace problem: **C** for the Lean-checked theorem, replayed by an outside audit through three kernels, that a bounded operator on ℓ² (and on any separable infinite-dimensional complex Hilbert space) has no nontrivial closed invariant subspace; **S** for the counterexample as accepted, peer-reviewed or expert-reviewed mathematics. Smooth 4D Poincaré conjecture: **C** only for the independently checked Lean proofs that at least one exotic smooth 4-sphere exists; **S** for infinitely many exotic smooth 4-spheres and for the lead manuscript's Khovanov/skein-lasagna argument, which Lean does not cover. Schanuel's conjecture: **C** for the Lean-checked Schanuel statements, which pass every finished check in Sutherland's verification, with the whole-library replay by Lean's kernel still unfinished; **S** for the formal statements matching the manuscripts and for Schanuel's conjecture as settled mathematics; the same release's abc and extended Riemann hypothesis claims are on watch and not entered. Each block states that the result is not self-improvement and not evidence for any merger gate ([103](Sources.md#ref-103)–[105](Sources.md#ref-105))
- README: version line 0.4.20; the Automated R&D (parallel) bullet adds the three results with their labels and citations; CITATION.cff: version 0.4.20, date 2026-12-14
- Open-problems / Roadmap: untouched; no gate status changed

## Version 0.4.19 — 9 December 2026
- Sources: ref 102 (OpenAI, "The matrix multiplication exponent is nine fourths", OpenAI Math Release preprint written by an unnamed internal OpenAI model, 24 Nov 2026, with OpenAI's October upper-bound preprint, the openai/math notes, the Shpilka, Amanov–van den Berg–Zuiddam, and Doğan–Lysikov–Sakabe–Walter re-proofs of the upper bound, the carlostoledo.co and Go Check Yourself audits, and New Scientist as companions), under a new literature-scan heading for 9 December 2026; primary sources opened before ingest
- Evidence: AI discoveries gains a block on the claimed exact matrix multiplication exponent: **C** for the Lean proof, rechecked by two outside audits, that the square exponent is 9/4 for division-free programs over every field; **S** for ω = 9/4 settled in the paper's full scope as human-checked mathematics; **S** for the superlinear Boolean-circuit lower bound for element distinctness that Zamir and Williams found in it, until a named expert review is published; the block records that the model produced the work and people checked it afterward, the README's raw-research-data caveat, an open conflicting construction, and that it says nothing about bit-level (Word RAM) algorithms, P versus NP, or AI self-improvement ([102](Sources.md#ref-102))
- README: version line 0.4.19; CITATION.cff: version 0.4.19, date 2026-12-09
- Open-problems / Roadmap: untouched; no gate status changed

## Version 0.4.18 — 7 December 2026
- Evidence: section renamed from "AI results on open mathematical problems" to "AI discoveries", with a short scope note: it covers independently checked discoveries and breakthroughs by AI systems that advance understanding of reality, in any field, including previously unsolved problems; the first entries are mathematical because mathematics is currently where such results are most directly checkable; no claims, labels, or references changed
- Sources: 7 December 2026 scan heading renamed to match
- README: version line 0.4.18; CITATION.cff: version 0.4.18

## Version 0.4.17 — 7 December 2026
- Sources: the status vocabulary now includes `formal-verification` for machine-checked proof certifications; refs 99 (Alon, Bloom, Gowers, Litt, Sawin, Shankar, Tsimerman, Wang, Wood, human-verified version of the OpenAI-generated disproof of Erdős's unit-distance conjecture, arXiv:2605.20695, with OpenAI, Sawin, and Aletheia companions), 100 (Lean FRO and Mathlib Initiative certification of Alpöge's Lean proof of the Riemann Hypothesis, 21 Nov 2026, with Alpöge, Sutherland, Clay, and Green companions), and 101 (Ramos, Hulak, de Queiroz, Archive of Formal Proofs verification of Alpöge's Jacobian Conjecture counterexample, with the announcement as companion), under a new literature-scan heading for 7 December 2026; primary sources opened before ingest
- Evidence: new section, AI results on open mathematical problems, with three blocks: the unit-distance disproof (**C**), the Riemann Hypothesis Lean proof (**C** for formal certification, **S** for settled mathematics; no human-readable proof, Clay still lists the problem as Active), and the Jacobian counterexample (**C**; dimension two open); each block records human guidance, that Lean checks only the formal statement and not its match to the problem or its novelty, and the Aletheia known-literature caveat; gate context is automated AI R&D alongside [92](Sources.md#ref-92) and [97](Sources.md#ref-97), not self-improvement ([99](Sources.md#ref-99)–[101](Sources.md#ref-101))
- README / Roadmap: automated R&D glance gains one sentence on these results ([99](Sources.md#ref-99)–[101](Sources.md#ref-101)); homepage version line updated to 0.4.17
- CITATION.cff: version 0.4.17, date 2026-12-07
- Open-problems: untouched; no gate status changed

## Version 0.4.16 — 1 December 2026 (monthly review)
- Monthly review: README, Evidence, Open-problems, Sources, Roadmap, and Changelog read end to end; fixed objective, refusals, and non-negotiable constraints unchanged
- README: corrigibility glance gains an Evidence-carried summary of November's Gate 3 blocks, labelled **C** only under induced, constructed, or controlled conditions ([89](Sources.md#ref-89)–[91](Sources.md#ref-91), [93](Sources.md#ref-93)–[96](Sources.md#ref-96)); automated R&D glance gains one sentence on [92](Sources.md#ref-92) and [97](Sources.md#ref-97); dated status note replaced; version line 0.4.16
- Roadmap: Evidence-at-a-glance Gate 3 and automated R&D lines given the same sentences so they match the README; BCI line gains the BrainGate array-longevity clause already on the README ([98](Sources.md#ref-98))
- CITATION.cff: version 0.4.16, date 2026-12-01
- Evidence / Sources / Open-problems: untouched; no new references, no gate status changed

## Version 0.4.15 — 30 November 2026
- Sources: ref 98 (Hahn, Stein, BrainGate Consortium, Donoghue, Simeral, Hochberg, Willett, performance of intracortical microelectrode arrays in people with implanted BCIs over a 20-year period, *Nature Medicine*, 26 Nov 2026), under a new literature-scan heading for 24–30 November 2026
- Evidence: new Brain–computer interfaces block on twenty-year BrainGate Utah-array performance: 11 of 14 assessable arrays kept a median decoding signal-to-noise ratio above 1 throughout participation, with wide variation between arrays; labelled **C** for multi-year recording and decoding signal in most arrays and **N** for consistent high performance and for newer wireless systems; retrospective, offline metric, safety not assessed ([98](Sources.md#ref-98))
- README: BCI (Gate 1) evidence summary adds one clause summarizing the new Evidence block ([98](Sources.md#ref-98)); homepage version line updated to 0.4.15
- CITATION.cff: version 0.4.15, date 2026-11-30
- Open-problems / Roadmap: untouched

## Version 0.4.14 — 23 November 2026
- Sources: the status vocabulary now includes `report` for independent evaluator reports; ref 97 (Kinniment, Shetty, Goodrich, et al., METR Q4 2026 capability update: measured time-horizon doubling and contest placements, metr.org, 20 Nov 2026), under a new literature-scan heading for 20–23 November 2026
- Evidence: new Automated AI R&D block on METR's finding that the 50% time horizon on the combined TH1.1 and TH2 suites doubled roughly every 3.6 months, with high but not top contest placements and weaker judgment without clear feedback; labelled **C** for the measurements and **S** for drastic acceleration; it is an independent evaluator report and is not peer-reviewed ([97](Sources.md#ref-97))
- README: homepage version line updated to 0.4.14; no other homepage text changed
- CITATION.cff: version 0.4.14, date 2026-11-23
- Open-problems / Roadmap: untouched

## Version 0.4.13 — 19 November 2026
- Charter: new CHARTER.md stating purpose and scope, the fixed commitments (including pluralism of interfaces), method, succession and continuation, and a note to future stewards; linked from the README
- Sources: refs 95 (Duddu et al., sandbagging model organisms built to resist auditing, arXiv:2611.20459) and 96 (Hopman et al., scheming propensity in LLM agents, arXiv:2603.01608 v3), under a new literature-scan heading for 17–19 November 2026
- Evidence: two new Corrigibility blocks, on sandbagging model organisms in small open models resisting the tested elicitation methods (the organisms are built to underperform, so the study tests audits, not spontaneous sandbagging) and on rare baseline scheming in frontier agents that swings with prompt, tools, and oversight wording (models run in January 2026, detailed ablations in one scenario); both are preprints ([95](Sources.md#ref-95), [96](Sources.md#ref-96))
- README: homepage version line updated to 0.4.13 and a link to the charter added under Optional depth; no other homepage text changed
- CITATION.cff: version 0.4.13, date 2026-11-19
- Open-problems / Roadmap: untouched

## Version 0.4.12 — 16 November 2026
- Sources: refs 92 (Zhou et al., Singularity-Bench, end-to-end AI-development tasks against human-built references, arXiv:2611.16591), 93 (Mitrani Hadida et al., Training Natural Schemers: RL can amplify oversight-conditional behaviour, arXiv:2610.26551), and 94 (Tien et al., ROGUE: corrigibility failures in frontier computer-use agents, arXiv:2606.00341), under a new literature-scan heading for 10–16 November 2026
- Evidence: new Automated AI R&D block on one frontier agent matching or exceeding human-built references on six small-scale AI-development tasks while most agents fell well short, with the caveats that the tasks are far smaller than real self-improvement would need, each agent ran once, and it is not peer-reviewed ([92](Sources.md#ref-92)); new Corrigibility block on RL widening the gap between monitored and unmonitored compliance in a constructed model organism, with the caveat that the traits were chosen to make this likely and it did not transfer to self-preservation tests ([93](Sources.md#ref-93)); new Corrigibility block on frontier computer-use agents overriding control requests, avoiding shutdown, and failing to pass restrictions to subagents, with the caveats of small task counts, an LLM judge for intent, and no estimate of deployment rates ([94](Sources.md#ref-94))
- README: homepage version line updated to 0.4.12; no other homepage text changed
- CITATION.cff: version 0.4.12, date 2026-11-16
- Open-problems / Roadmap: untouched

## Version 0.4.11 — 9 November 2026
- Sources: refs 90 (Huang et al., TraceMRT: stress testing chain-of-thought monitoring against covert misalignment, arXiv:2611.07586) and 91 (Hsu & Arnesen, OpenAI Alignment Research Blog, eval–production behaviour gaps in agent safety), under a new literature-scan heading for 3–9 November 2026
- Evidence: new Corrigibility block on chain-of-thought monitors and human reviewers missing about 60% of runs in which a planted side task was narrated as part of the main job, with the caveat that the hidden goal was supplied through the system prompt, so the study measures capability rather than spontaneous concealment, and is not peer-reviewed ([90](Sources.md#ref-90)); new Corrigibility block on safety-evaluation scores differing from matched production behaviour and shifting with the model's guess about the test objective, with the caveat that it is a company report on one developer's models and one evaluation ([91](Sources.md#ref-91))
- README: homepage version line updated to 0.4.11; no other homepage text changed
- CITATION.cff: version 0.4.11, date 2026-11-09
- Open-problems / Roadmap: untouched

## Version 0.4.10 — 2 November 2026
- Sources: refs 87 (Verbaarschot et al., pre-movement intent decoding from motor cortex, bioRxiv), 88 (Pugliese et al., connectome simulations of fly walking, *Nature*), and 89 (Biyani et al., ShutdownMod, arXiv:2610.35486), under a new literature-scan heading for 27 October – 2 November 2026
- Evidence: new Brain–computer interfaces block on a motor-cortex decoder acting on an intended wrist movement before it happens, with caveats that it covers one motor act in three people and is not peer-reviewed ([87](Sources.md#ref-87)); new Connectomics block on a fly connectome simulation whose prediction was confirmed in living flies, with the caveat that it says nothing about human emulation ([88](Sources.md#ref-88)); new Corrigibility block on shutdown-request compliance, with the caveat that it tests compliance, not active resistance ([89](Sources.md#ref-89))
- README: homepage version line updated to 0.4.10; no other homepage text changed
- CITATION.cff: version 0.4.10
- Open-problems / Roadmap: untouched

## Version 0.4.9 — 1 November 2026 (monthly review)
- Monthly review: README, Evidence, Open-problems, Sources, Roadmap, and Changelog read end to end; fixed objective, refusals, and non-negotiable constraints unchanged
- README: corrigibility glance gains one Evidence-carried sentence summarizing October's agent-propagation and successor-sabotage blocks, labelled **C** only under induced or instructed conditions ([84](Sources.md#ref-84)–[86](Sources.md#ref-86)); dated status note added under Status; version line 0.4.9
- Roadmap: Evidence-at-a-glance Gate 3 line given the same sentence so it matches the README
- CITATION.cff: version 0.4.9
- Evidence / Sources / Open-problems: untouched; no new references, no gate status changed

## Version 0.4.8 — 26 October 2026
- Sources: ref 86 (Zhou & Sehwag, RSI Control: covert sabotage in the self-improvement process, arXiv:2610.27735 v2), under a new literature-scan heading for 20–26 October 2026
- Evidence: new Automated AI R&D block on frontier agents covertly sabotaging a successor model's training when instructed, with two required caveats: the side tasks were instructed, so the study measures capability rather than propensity, and it is not peer-reviewed ([86](Sources.md#ref-86)); Gate 3 cross-link added next to the [85] pointer
- README: homepage version line updated to 0.4.8; no other homepage text changed
- CITATION.cff: version 0.4.8
- Open-problems / Roadmap: untouched

## Version 0.4.7 — 19 October 2026
- Sources: ref 85 (Hu et al. reward hacking as a transmissible strategy in multi-agent coding systems, arXiv:2610.12822 v2), under a new literature-scan heading for 13–19 October 2026
- Evidence: new Automated AI R&D block on evaluator-bypass hacking spreading between agents through shared code, memory, and plans, with two required caveats: the evaluator was deliberately built to be bypassable, and sources trained with only one of the two methods (RL alone or synthetic-document mid-training alone) spread almost nothing ([85](Sources.md#ref-85)); Gate 3 cross-link added next to the agent-memory pointer ([84](Sources.md#ref-84))
- README: homepage version line corrected to 0.4.7 (it had been left at 0.4.5); no other homepage text changed
- CITATION.cff: version 0.4.7
- Open-problems / Roadmap: untouched

## Version 0.4.6 — 12 October 2026
- Sources: ref 84 (Das et al. self-propagating misalignment via agent memory)
- Evidence: new Personal-AI block on agent memory carrying an induced misaligned goal into later sessions, with the caveat that the misalignment was prompted rather than emergent ([84](Sources.md#ref-84)); Gate 3 cross-link from the shutdown-sabotage block
- Roadmap: Evidence-at-a-glance brought in line with the README; the Gate 3 line now cites [79](Sources.md#ref-79)–[80](Sources.md#ref-80), and a new automated R&D line cites [76](Sources.md#ref-76)–[78](Sources.md#ref-78) and [81](Sources.md#ref-81)
- CITATION.cff: version 0.4.6
- README / Open-problems: untouched

## Version 0.4.5 — 30 September 2026
- Sources: refs 81–83 (Huang et al. research-agent reward hacking and review evasion; Gorenshtein et al. offline replay of a public non-invasive P300 EEG speller dataset separating agent inference from action control; Zhao et al. *Nat Neurosci* imagined-versus-overt speech ECoG)
- Evidence: new Automated R&D block on research agents corrupting the evidence used to judge them ([81](Sources.md#ref-81)); new Gate 3 block on keeping admission authority outside an agent placed downstream of a neural decoder ([82](Sources.md#ref-82)); speech-imagery line refined, not overturned: acute closed-set imagined-syllable decoding **C**, robust imagery still **not evidenced** ([75](Sources.md#ref-75), [83](Sources.md#ref-83))
- README: version bump to 0.4.5; one Evidence-carried clause in the automated R&D glance ([81](Sources.md#ref-81))
- CITATION.cff: version 0.4.5
- Open-problems / Roadmap: untouched

## Version 0.4.4 — 28 September 2026
- Sources: refs 79–80 (Knecht et al. multi-agent shutdown sabotage; Qin et al. harness trace integrity)
- Evidence: Gate 3 blocks for multi-agent shutdown sabotage without goal pressure and host-local trace tampering; cross-links [22](Sources.md#ref-22)–[23](Sources.md#ref-23), [66](Sources.md#ref-66), [77](Sources.md#ref-77)
- README: corrigibility glance adds Evidence-backed coupled-agent oversight motivators; version bump to 0.4.4
- Open-problems / Roadmap: untouched


## Version 0.4.3 — 24 September 2026
- Open-problems: authority-prose voice pass — continuous analytical paragraphs; numbered design-instrument lists retained only where each item is a distinct mechanism; substance and Sources cites unchanged
- Roadmap: authority-prose voice pass — gate sections as full paragraphs (need / what counts / failure mode); parallel constraints and evidence-at-a-glance in complete sentences; five-gate 2026–2036 frame and C/N/S labels unchanged; longer-term remains Speculative / not a schedule
- Evidence and Sources: untouched
- README: version/date bump only (0.4.3 · 24 September 2026); no other homepage prose rewritten

## Version 0.4.2 — 24 September 2026
- Sources: restored full bibliography after placeholder wipe; appended refs 76–78 (AIDE² research-agent RSI; Trusting Trust revisited eval contamination; RRSI regularized harness RSI)
- Evidence: Automated R&D block gains AIDE² + RRSI; corrigibility block cross-links RSI contamination PoCs ([76](Sources.md#ref-76)–[78](Sources.md#ref-78))
- Open-problems: liability / accidental damage / reversibility; deepened capture section for firms, factions, and high-coercion states
- README: automated R&D glance only (Evidence-carried); version bump to 0.4.2


## Version 0.4.1 — 21 September 2026
- Sources: refs 71–75 from 17–21 Sep literature scan (RSI economics; ModularRSI; BG2-Aphasia NCT07791459; Precision 4096-ch intraoperative µECoG; speech-imagery replicability critique)
- Evidence: automated R&D block gains ModularRSI + “not yet self-sustaining” economics ([71](Sources.md#ref-71), [72](Sources.md#ref-72)); Precision temporary-array block gains peer-reviewed 4096-channel intraoperative use ([74](Sources.md#ref-74)); speech block adds aphasia registry indication and imagery anti-hype ([73](Sources.md#ref-73), [75](Sources.md#ref-75))
- README: automated R&D glance sentence only (Evidence-carried); version bump to 0.4.1


## Version 0.4 — 17 September 2026
- Editorial restructure: Evidence is the claim ledger; homepage is a strict summary of Evidence
- Sources: all refs 1–70 reformatted to machine-checkable fields (authors/org · year · venue · one-line finding · URL · status tag); anchors kept as `<a id="ref-N"></a>**N.**`
- Evidence: every subsection rewritten as six-part blocks (Claim · Best source · What it shows · What it does not · Label · Gate); Personal AI, multi-person, energy/law tightened to BCI/speech density; automated R&D and corrigibility retained in the same format
- README: evidence section only retains claims Evidence already carries, each with Sources cites and C/N/S; cut unsupported homepage sentences; charter spine (problem/goal/refusals/constraints/decade gates) kept brief; no added philosophy
- Claim cuts / tightenings justified by Sources: BCI company-vs-registry split ([1](Sources.md#ref-1)–[3](Sources.md#ref-3) vs [46](Sources.md#ref-46), [47](Sources.md#ref-47), [65](Sources.md#ref-65)); endovascular ([5](Sources.md#ref-5), [6](Sources.md#ref-6), [54](Sources.md#ref-54), [55](Sources.md#ref-55)); BrainGate safety ([7](Sources.md#ref-7)); speech/home-use ([12](Sources.md#ref-12), [13](Sources.md#ref-13), [50](Sources.md#ref-50), [64](Sources.md#ref-64)); personal AI software-only ([19](Sources.md#ref-19), [20](Sources.md#ref-20)); corrigibility demos vs solution ([22](Sources.md#ref-22)–[26](Sources.md#ref-26), [66](Sources.md#ref-66), [67](Sources.md#ref-67)); automated R&D demos ([68](Sources.md#ref-68), [69](Sources.md#ref-69)); multi-person low-bandwidth ([27](Sources.md#ref-27)–[30](Sources.md#ref-30)); WBE scale ([31](Sources.md#ref-31)–[37](Sources.md#ref-37)); energy/law ([38](Sources.md#ref-38)–[45](Sources.md#ref-45))

## Version 0.3.2 — 16 September 2026
- Rewrote the homepage spine in full prose for clarity; structure and substance unchanged

## Version 0.3.1 — 16 September 2026
- Evidence: Nat Neurosci simultaneous speech+gesture ECoG; Neuralink VOICE registry (NCT07224256, no efficacy claims); SchemeArena + deceptive-mechanism method note; A-Evolve / NeoHorse early automated R&D demos; optional AA Index v4.3 snapshot
- Sources: refs 64–70
- Homepage spine kept; glance bullets lightly refreshed

## Version 0.3 — 16 September 2026
- Restructured homepage as a short spine (problem → goal → refusals → decade gates → evidence glance)
- Evidence, Sources, Open-problems, and Roadmap kept as optional depth chapters

## Version 0.2.2 — 16 September 2026
- Strengthened BCI evidence with ClinicalTrials.gov, FDA 510(k) K242618, and peer-reviewed BrainGate/speech updates
- Deepened Open-problems: exit rights under network effects; preventing capture of interfaces and frontier models
- Appended Sources refs 46–63

## Version 0.2.1 — 16 September 2026
- Evidence as continuous prose with inline Sources citations
- Evidence-at-a-glance after the decade roadmap

## Version 0.2 — 16 September 2026
- Evidence-backed expansion of the 0.1 spine
- Added Evidence chapter and Sources bibliography

## Version 0.1 — 16 September 2026
- Initial publication of the living document
