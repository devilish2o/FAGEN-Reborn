# FAGEN Reborn — Structured Literature Review and Research-Gap Analysis

**Document:** Literature review and research-gap analysis  
**Version:** 0.1 (exploratory)  
**Date:** 29 November 2026  
**Status:** Preliminary scoping review; not a systematic literature review (SLR)

## 1. Purpose and scope

This document sharpens the research direction for FAGEN Reborn by examining work relevant to autonomous digital humans, nonverbal facial behaviour, speech-driven 3D facial animation, temporal modelling, evaluation, and cross-embodiment retargeting.

The review is deliberately scoped around the proposed doctoral question:

> How can an autonomous digital human select, schedule and adapt temporally coherent nonverbal facial behaviour from multimodal interaction context, while preserving behavioural intent across photorealistic and stylised 3D embodiments?

This is a preliminary research map, not a claim of exhaustive coverage. The references below are starting points for a systematic search, screening protocol and evidence matrix. Claims of novelty must remain provisional until that work is completed.

## 2. Important distinction: animation synthesis versus autonomous behaviour

FAGEN Reborn must distinguish two related but different problems:

1. **Motion synthesis / facial animation:** producing facial motion, geometry or rig controls from a signal such as speech, audio, captured performance or a target expression.
2. **Autonomous behavioural planning:** deciding which communicative behaviour is appropriate, when it should occur, how it should evolve, and how it should reflect the interaction history and the agent's stable behavioural characteristics.

Speech-driven facial animation is an important subsystem, but it does not by itself solve the second problem. A model can synchronise mouth motion to speech while remaining unaware of whether it should look at the interlocutor, avert its gaze, blink, nod, raise its eyebrows, show a listener response, pause, or refrain from reacting.

The proposed thesis should therefore position speech-to-motion as one input/output capability within a broader behaviour-planning architecture.

## 3. Literature themes

### 3.1 Generative nonverbal facial behaviour for embodied agents

Nguyen et al. (2026) survey generative nonverbal facial behaviour for highly realistic embodied agents. Their scope includes facial expression, eye gaze and optionally head positioning, and they examine the relationship between behaviour-generation methods and the capabilities of the embodiment.

A particularly useful distinction in this survey is the classification of models by adaptiveness:
- **Static:** fixed rules and predefined behaviours.
- **Reactive:** behaviour responds to current input, but the underlying response logic does not meaningfully evolve through accumulated interaction.
- **Dynamic:** behaviour logic adapts using accumulated interaction data.

The survey describes the field as fragmented and identifies autonomous, context-adaptive nonverbal behaviour as an important longer-term direction. It also discusses trade-offs among explicit models, VAEs and Transformer-based approaches, including interpretability, smoothness, temporal dependencies and real-time constraints.

**Implication for FAGEN Reborn:** this survey is directly relevant to the thesis framing. It also means that the proposal must not present “autonomous nonverbal facial behaviour” as an entirely untouched research topic. The contribution needs a narrower, testable formulation: an inspectable behavioural state and planning framework, explicit temporal constraints, and cross-embodiment preservation of behavioural intent, evaluated together.

Reference: Nguyen, T. T. et al. (2026). “A survey on generative nonverbal facial behavior for highly realistic embodied agents.” *Intelligent Service Robotics*, 19, Article 27. https://doi.org/10.1007/s11370-025-00674-2

### 3.2 Speech-driven 3D facial animation and synthesis

Speech-driven facial animation maps speech or audio features to facial motion. This is a mature and fast-moving component of digital-human technology. It is essential for speech synchronisation and expressive speaking behaviour, but it is not equivalent to full conversational behaviour.

A relevant recent benchmark study by Haque, Pavlou and Yumak (2025) highlights the lack of consensus in evaluation protocols across speech-driven 3D facial animation research. It compares methods across datasets and uses multiple geometric and perceptual measures, including lip-related error, upper-face dynamics, vertex error, diversity and human ratings.

**Implication for FAGEN Reborn:** the project should reuse strong speech-driven baselines where possible rather than attempt to reinvent speech-to-face synthesis as its central contribution. It should also report multiple dimensions of quality. Lip synchronisation or vertex error alone cannot establish conversational appropriateness, social timing, identity consistency or behavioural autonomy.

Reference: Haque, K. I., Pavlou, A. & Yumak, Z. (2025). “‘Wild West’ of Evaluating Speech-Driven 3D Facial Animation Synthesis: A Benchmark Study.” *Computer Graphics Forum*, 44(2), e70073. https://doi.org/10.1111/cgf.70073

### 3.3 Cross-character and stylised-character retargeting

Retargeting asks how motion expressed on one face can be transferred to another face. This becomes difficult when source and target characters have different proportions, topology, rig structures or degrees of exaggeration.

Zhu and Joslin (2024) review motion-retargeting techniques for 3D character facial animation. Their review identifies face parameterisation, motion analysis and retargeting as connected parts of the problem.

A 2024 appearance-agnostic retargeting pipeline proposes interpreting motion at an anatomical/semantic level, including Facial Action Coding System action-unit information, before driving target character parameterisations. The work explicitly addresses the challenge of transferring meaningful motion to human-like and nonhuman characters.

A separate 2024 local-patch retargeting paper focuses on transferring captured facial performance to stylised 3D characters, noting that exaggerated facial structures make direct transfer difficult.

**Implication for FAGEN Reborn:** cross-style transfer is not novel merely because one source motion is applied to multiple characters. The research question should instead test whether a shared *behavioural-intent representation* can preserve communicative function across different embodiments, even when their geometry, rigs and expressive ranges differ. This requires semantic and perceptual evaluation, not only mesh-space error.

References:
- Zhu, C.-A. & Joslin, C. (2024). “A review of motion retargeting techniques for 3D character facial animation.” *Computers & Graphics*, 123, 104037. https://doi.org/10.1016/j.cag.2024.104037
- “A Facial Motion Retargeting Pipeline for Appearance Agnostic 3D Characters” (2024). *Computer Animation and Virtual Worlds*. https://doi.org/10.1002/cav.70001
- “Deep-Learning-Based Facial Retargeting Using Local Patches” (2024). *Computer Graphics Forum*. https://doi.org/10.1111/cgf.15263

### 3.4 Behavioural identity and personality-related cues

Facial expression, gaze and head movement can influence how an observer perceives a character's personality. A 2025 study reports a personality-labelled semantic dataset involving facial expressions, gaze and head-movement cues, motivated in part by the scarcity of datasets combining these signals with personality labels.

This is relevant but must be interpreted carefully. A perceived personality label is not proof of an individual's true personality, and a model should not treat facial cues as a reliable diagnostic instrument. In FAGEN Reborn, “behavioural identity” should initially mean a controllable and persistent design specification for the agent's observable behaviour—not a claim that the system possesses a human personality.

**Implication for FAGEN Reborn:** define behavioural identity operationally through explicit parameters and policies (for example, preferred gaze patterns, response latency ranges, expressivity bounds and movement variability). Test whether these settings remain recognisable and consistent across different sessions and embodiments. Avoid inferring sensitive traits about users.

Reference: Kodavati, S., Hui Mei, W. A., Kanade, A. & Durupinar, F. (2025). “A personality-labeled semantic dataset from facial expressions, gaze, and head movement cues.” *Computers & Graphics*, 133, 104455. https://doi.org/10.1016/j.cag.2025.104455

### 3.5 Socially interactive agents and multimodal interaction

A 2026 survey of socially interactive agents reviews generative approaches that connect verbal and nonverbal behaviour, social interaction mechanisms, multimodal generation and evaluation. This broader perspective is important because facial behaviour is only one part of social interaction. Timing, turn-taking, speech, gaze, head motion and interaction context are coupled.

**Implication for FAGEN Reborn:** the system boundary should be a conversational agent's observable nonverbal behaviour, not a general-purpose autonomous human simulation. The thesis should specify the interaction events and context variables it actually models, and should not claim general social intelligence.

Reference: “Agents Through the Ages” (2026), *KI - Künstliche Intelligenz*. https://doi.org/10.1007/s13218-026-00918-y

## 4. Preliminary synthesis

| Research dimension | What existing work already addresses | Remaining question for FAGEN Reborn |
|---|---|---|
| Speech-to-face motion | Mapping speech/audio to facial motion and synchronised articulation | How should speech-driven motion be coordinated with nonverbal interaction behaviour? |
| Nonverbal behaviour | Generating facial expression, gaze and head behaviour; static/reactive/dynamic approaches | How can a transparent planner maintain context and behavioural identity over extended interactions? |
| Temporal modelling | Sequence models and temporal motion generation | Which explicit temporal constraints and transition mechanisms improve conversational coherence? |
| Retargeting | Transferring motion across faces and character rigs | Can communicative intent—not merely motion—be preserved across photorealistic and stylised embodiments? |
| Evaluation | Geometric, synchronisation, diversity and perceptual measures | How can autonomy, appropriateness, continuity, identity consistency and cross-style intent preservation be evaluated together? |
| Personality/identity cues | Datasets and studies linking observable cues with perceived traits | Can a designed behavioural identity be controlled and measured without making unsupported claims about real personality? |

This synthesis suggests a potentially useful research intersection, but it is not yet evidence that no prior system has addressed it. A systematic review must search for integrated systems and compare their capabilities directly.

## 5. Proposed research gap — deliberately provisional

The strongest candidate gap is not “there is no autonomous facial animation.” Recent research directly addresses adaptive and generative nonverbal facial behaviour.

A more precise candidate gap is:

> There is a need for a reproducible and explicitly evaluated framework that connects multimodal conversational context, persistent and inspectable behavioural state, temporally constrained nonverbal behaviour planning, and embodiment-independent behavioural intent, with evaluation that separates decision quality from animation fidelity.

This statement is a **research hypothesis about the literature**, not a proven absence. The systematic review must test it against:
- systems that combine speech, gaze, head motion and facial expression;
- models that maintain interaction history or persistent agent state;
- behaviour planners that explicitly represent conversational roles and turn-taking;
- cross-style or cross-character systems that preserve semantic intent;
- real-time systems with interpretable controls and reproducible evaluation.

If prior work already covers the complete combination, the thesis must narrow or change its contribution rather than overstate novelty.

## 6. Refined research questions

**RQ1 — Behavioural state:** How can conversational context, interaction history and a persistent agent behavioural profile be represented in a compact, inspectable state suitable for real-time nonverbal behaviour planning?

**RQ2 — Behaviour selection:** How can an autonomous planner select and schedule facial, gaze and head behaviours from multimodal conversational events, while representing uncertainty and avoiding inappropriate or excessive reactions?

**RQ3 — Temporal coherence:** Which explicit temporal constraints, transition models and multi-timescale planning mechanisms improve continuity and appropriateness compared with reactive or unconstrained generation?

**RQ4 — Embodiment transfer:** To what extent can a shared semantic behaviour representation preserve communicative intent when mapped to photorealistic and stylised 3D avatars with different rigs and expressive ranges?

**RQ5 — Evaluation:** Which reproducible combination of objective measures and controlled human evaluation can distinguish behavioural decision quality, temporal coherence, speech synchronisation, visual fidelity and perceived consistency?

## 7. Refined hypotheses

These are hypotheses to test, not findings.

- **H1:** A planner using conversational context and interaction history will achieve higher behavioural-appropriateness ratings than a baseline reacting only to the current input signal.
- **H2:** A persistent, explicit behavioural profile will improve perceived consistency across repeated interactions without reducing context sensitivity.
- **H3:** Explicit temporal constraints and transition handling will reduce abrupt changes and improve temporal-coherence ratings relative to unconstrained sequence generation.
- **H4:** A shared semantic behaviour representation with embodiment-specific adapters will preserve communicative intent better across heterogeneous avatars than direct transfer of low-level facial controls.
- **H5:** Separating behaviour-planning evaluation from rendering and geometric evaluation will provide a more informative account of system performance than a single aggregate animation score.

## 8. Proposed system boundary and architecture

The proposed system is an autonomous nonverbal behaviour layer for an interactive digital human.

1. **Input and perception:** speech/audio features, text or dialogue events, turn-taking signals, optional visual cues and explicit application state.
2. **Interaction interpretation:** speaker/listener role, conversational phase, relevant events, confidence and uncertainty.
3. **Behavioural state:** short-term interaction state plus a persistent, user-configurable agent behavioural profile.
4. **Behaviour planner:** selects behaviour class, onset, duration, intensity, target, priority and transition.
5. **Shared semantic representation:** interpretable controls for gaze, blink, brows, eyes, mouth, head pose and temporal curves.
6. **Embodiment adapters:** map semantic controls to each avatar's available rig controls and expressive limits.
7. **Runtime controller and monitor:** enforces safety/technical limits, handles interruption and reports latency and intervention.

Use multiple timescales:
- **Persistent:** behavioural profile and stable configuration.
- **Interaction-level:** conversational state, attention and short-term history.
- **Behaviour-level:** gaze shifts, nods, blinks, expressions and reactions.
- **Frame-level:** deterministic interpolation and rendering.

A large language model may assist with high-level interpretation or planning, but should not be assumed to be suitable for every frame-level decision. Low-latency timing and animation execution should remain in deterministic or appropriately optimised components.

## 9. Experimental design

### 9.1 Baselines

At minimum, compare:
- **B0 — scripted:** manually authored sequences and event triggers;
- **B1 — reactive:** current-input-driven behaviour without persistent interaction history;
- **B2 — context-aware:** planner uses current conversational context;
- **B3 — proposed:** context-aware planner plus persistent behavioural profile, interaction state and temporal constraints.

Where feasible, include a strong published speech-driven animation baseline for the speech-to-face subsystem. The chosen baseline must match the available data, representation and licence.

### 9.2 Ablation studies

Remove one component at a time:
- persistent behavioural profile;
- interaction history;
- conversational-role/context features;
- temporal constraints;
- semantic intermediate representation;
- embodiment-specific adaptation.

This will help establish which components contribute to each measured outcome.

### 9.3 Evaluation dimensions

Do not collapse all performance into one score.

| Dimension | Candidate evaluation |
|---|---|
| Behavioural appropriateness | Blinded human ratings against a defined interaction context and annotation rubric |
| Temporal coherence | Discontinuities, velocity/acceleration/jerk profiles, transition smoothness and human ratings |
| Speech synchronisation | Established audio/visual synchronisation metrics and controlled perceptual ratings |
| Motion quality | Geometric errors where ground truth is valid, plus perceptual assessment |
| Behavioural identity consistency | Repeatability and human judgements across sessions and contexts |
| Cross-embodiment intent preservation | Semantic agreement and perceptual ratings across avatar styles |
| Autonomy | Number and type of manual interventions, proportion of behaviours selected without manual prescription |
| Runtime | End-to-end latency, planning latency, frame rate and resource use |

Objective motion smoothness is not equivalent to social appropriateness. Human evaluation should use a pre-registered rubric, suitable sample sizes and statistical analysis. Any study involving human participants requires institutional ethics approval before recruitment or data collection.

## 10. Datasets and reproducibility

Potential datasets for investigation include VOCA/VOCASET, MEAD and BIWI, among others. Their suitability must be assessed rather than assumed.

For each dataset, document:
- licence and permitted research/commercial uses;
- access and redistribution conditions;
- participant consent and permitted derivative uses;
- modalities, annotation types and sample coverage;
- identity, demographic and recording limitations;
- whether the data support nonverbal interaction planning or only speech-driven animation.

A dataset that contains speech and facial motion may support animation experiments without providing labels for conversational intent, gaze appropriateness or long-term behavioural identity. Do not treat missing annotations as ground truth. Do not commit restricted datasets, recordings or model weights to the public repository.

The codebase should publish dataset manifests, preprocessing scripts, configuration files, evaluation protocols and synthetic/test fixtures where legally permitted. Record exact software versions, random seeds, hardware, checkpoints and experiment metadata.

## 11. Feasibility and implementation strategy

A Python-first research platform is appropriate for prototyping and controlled experiments:
- Python, NumPy and SciPy for data processing and numerical analysis;
- PyTorch for learned components;
- audio libraries for speech features;
- OpenCV for video/data handling;
- Blender for avatar integration and reproducible rendering.

Start with a small, interpretable baseline and a limited set of behaviours. Add learned components only where experiments demonstrate a measurable benefit. Personal-compute constraints should guide model size, sequence length and asset complexity. GPU rental should be considered only for specific experiments that cannot reasonably run locally.

The first demonstrator should not attempt unrestricted human-level conversation. A constrained interaction scenario with measurable turn-taking, gaze, listener responses, facial actions and interruptions is more scientifically defensible.

## 12. Risks and safeguards

- **Novelty risk:** the integrated idea may overlap with existing work. Mitigation: systematic search, capability matrix and explicit comparison.
- **Scope risk:** autonomous digital humans is too broad. Mitigation: limit the thesis to nonverbal facial/head behaviour planning in defined conversational settings.
- **Data risk:** public datasets may not contain the required context labels. Mitigation: use existing datasets for supported subproblems and seek ethics approval before collecting new data.
- **Evaluation risk:** objective motion metrics may not measure communicative appropriateness. Mitigation: separate objective and perceptual evaluation.
- **Compute risk:** large generative models may be impractical. Mitigation: compact models, frozen encoders, interpretable baselines and staged experiments.
- **Embodiment risk:** a shared representation may not fit all rigs. Mitigation: explicitly model each embodiment's control limits and report failure cases.
- **Anthropomorphism risk:** observers may attribute emotions or consciousness to the avatar. Mitigation: describe observable behaviour and perceived impressions, not internal human-like experience.

## 13. Recommended next research actions

1. Conduct a systematic search across ACM Digital Library, IEEE Xplore, Scopus/Web of Science, SpringerLink, ScienceDirect and relevant conference proceedings.
2. Define search strings covering autonomous facial behaviour, nonverbal behaviour planning, embodied conversational agents, conversational gaze, listener responses, speech-driven 3D facial animation, behavioural memory, personality consistency and cross-character retargeting.
3. Define inclusion/exclusion criteria, date range, screening procedure and duplicate removal.
4. Build a paper-level evidence matrix recording task, input modalities, output behaviours, context representation, memory, adaptiveness, temporal model, embodiment, datasets, metrics, real-time performance and limitations.
5. Identify the closest integrated systems and compare them directly against the proposed architecture.
6. Revise the research gap, research questions and hypotheses after the evidence matrix is complete.
7. Confirm dataset licences and the availability of suitable baselines before committing to an experimental plan.

## 14. Preliminary references

1. Nguyen, T. T. et al. (2026). “A survey on generative nonverbal facial behavior for highly realistic embodied agents.” *Intelligent Service Robotics*, 19, Article 27. https://doi.org/10.1007/s11370-025-00674-2
2. Haque, K. I., Pavlou, A. & Yumak, Z. (2025). “‘Wild West’ of Evaluating Speech-Driven 3D Facial Animation Synthesis: A Benchmark Study.” *Computer Graphics Forum*, 44(2), e70073. https://doi.org/10.1111/cgf.70073
3. Zhu, C.-A. & Joslin, C. (2024). “A review of motion retargeting techniques for 3D character facial animation.” *Computers & Graphics*, 123, 104037. https://doi.org/10.1016/j.cag.2024.104037
4. “A Facial Motion Retargeting Pipeline for Appearance Agnostic 3D Characters” (2024). *Computer Animation and Virtual Worlds*. https://doi.org/10.1002/cav.70001
5. “Deep-Learning-Based Facial Retargeting Using Local Patches” (2024). *Computer Graphics Forum*. https://doi.org/10.1111/cgf.15263
6. Kodavati, S., Hui Mei, W. A., Kanade, A. & Durupinar, F. (2025). “A personality-labeled semantic dataset from facial expressions, gaze, and head movement cues.” *Computers & Graphics*, 133, 104455. https://doi.org/10.1016/j.cag.2025.104455
7. “Agents Through the Ages” (2026). *KI - Künstliche Intelligenz*. https://doi.org/10.1007/s13218-026-00918-y

**Bibliographic note:** Before formal thesis submission, verify full author lists, page/article details, publication versions and citation metadata against publisher records. This preliminary list is not a substitute for a complete bibliography.

## 15. Current conclusion

FAGEN Reborn should focus on **autonomous, context-aware and temporally coherent nonverbal behaviour planning for digital humans**, with speech-driven facial animation treated as a supporting capability and cross-embodiment intent preservation as a major experimental axis.

The candidate contribution is an integrated, inspectable and reproducibly evaluated architecture—not the invention of facial animation, MPEG-4 FAPs, PCA, speech-driven animation or facial retargeting.

The research gap remains provisional until a systematic literature review and direct comparison with the closest integrated systems have been completed.


## 16. Major prior-art update — 30 November 2026

A second-stage search identified direct contemporary systems that overlap with most of the proposed integrated architecture:
- Greta 2.0/2.1 combines SAIBA and neural generation, ASR, LLM, turn management, backchannels and MODIFF facial behaviour.
- Social Agent combines LLM-directed social reasoning, dyadic motion synthesis and a feedback loop that infers interlocutor intentions.
- MindFlow combines chunk-level semantic state, historical audio context and streaming facial animation.
- SCORE combines symbolic cognitive drivers, VLM/LLM head planning, bounded memory and online validation.
- GenECA combines multimodal perception, dialogue history, LLM dialogue management and real-time facial/gesture behaviour.
- Personality consistency and nonverbal uncertainty communication have direct prior art.

**Updated conclusion:** the proposed combination of context-aware planning, persistent behavioural state, temporal coherence, multimodal inputs and cross-avatar output is not a defensible novelty claim by itself. The central doctoral proposal is intentionally left unchanged until a specific unsolved problem is established.

A possible narrow direction is longitudinal nonverbal behavioural identity continuity across avatar appearance/embodiment changes. This is not yet a demonstrated gap: earlier work on global coherence across episodes and recent identity-continuity studies are important counterexamples. The next phase must inspect these works and conduct systematic database searches before any proposal revision.

See [Modern Interactive-Agent Prior-Art Audit](MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md).


## 17. Full-duplex avatar prior-art update — 30 November 2026

Direct competitors now include FacePlex (full-duplex speech/facial generation with SemReact and semantic reaction routing), Moshi-Face (full-duplex speech and 3D face tokens), Avatar Forcing (real-time user audio/motion-conditioned head avatars), EvolvingAvatar (within-conversation test-time adaptation), AV-Flow (always-on dyadic 4D avatar) and BASE (backend-agnostic streaming body embodiment).

Evaluation resources include VideoFDB, Seamless Interaction and TurnBench, with GENEA Challenge 2022 and Wolfert et al. (2024) informing human evaluation design.

**Updated conclusion:** the broad integrated autonomous digital-human framework is not a defensible novelty claim. A possible remaining research hypothesis is cross-embodiment functional equivalence for full-duplex nonverbal behaviour across heterogeneous photorealistic and stylised facial rigs. This remains unproven; the next stage must search semantic retargeting, perceptual equivalence, and behavioural identity/style preservation systematically.

See [Full-Duplex Avatar Prior-Art Audit](FULL_DUPLEX_AVATAR_PRIOR_ART_v0.1.md).


## 18. Cross-embodiment facial prior-art update — 30 November 2026

The last candidate gap is further constrained by:
- ROSE (2026): shared facial-motion latent space across human, digital-human and robot observations, with text/audio-conditioned motion and constrained actuation.
- Pose-Based Facial Animation Retargeting (2026): source-only FACS weight estimation and target-rig FACS-pose transfer.
- Blanco i Ribera et al. (2017): semantic facial retargeting from real actors to stylized characters.
- Nyatsanga et al. (2025): human studies of functional and social communication after avatar retargeting.

The only remaining hypothesis is full-duplex conversational facial behaviour transferred across heterogeneous photorealistic/stylized rigs while preserving communicative function, timing and perceived agent identity. This remains an unproven intersection hypothesis. A combination of existing methods is not automatically a doctoral contribution.


## 19. INFP and live-interaction qualification — 30 November 2026

INFP (CVPR 2025) already generates speaking/listening head behaviour from dual-track dyadic audio and a portrait, dynamically alternating roles without manual switching. This further confirms that full-duplex head generation predates the 2026 systems.

EvolvingAvatar's conversation-local test-time adaptation is demonstrated on recorded audiovisual conversations. It does not yet establish a live feedback loop in which a human responds to the generated avatar's behaviour. This is a research limitation, not evidence that live full-duplex adaptation is novel.
