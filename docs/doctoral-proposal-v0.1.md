# FAGEN Reborn — Preliminary Doctoral Research Proposal

**Version:** 0.1  
**Date:** 29 November 2026  
**Status:** Research-planning document; not supervisor-approved or admission-ready.

## Working title

**Autonomous Digital Humans: A Multimodal AI Framework for Adaptive, Context-Aware and Temporally Coherent Facial Behaviour Across Photorealistic and Stylised Avatars**

## Abstract

FAGEN Reborn proposes the design and empirical evaluation of an autonomous facial-behaviour framework for digital humans. Unlike conventional speech-driven animation, which primarily maps explicit input signals to facial motion, the proposed system will select, schedule and adapt non-verbal facial and head behaviour using multimodal observations, conversational context, interaction history and a persistent computational behavioural identity. A central design objective is to separate behavioural intent from visual embodiment so that a common behavioural representation can drive both photorealistic and stylised avatars.

The research will investigate a hierarchical architecture comprising multimodal perception, interaction-state estimation, behavioural memory and identity, behaviour planning, a shared semantic/kinematic representation, and embodiment-specific rendering adapters. The system will be compared with scripted, reactive and context-aware baselines. Evaluation will address behavioural appropriateness, temporal coherence, identity consistency, speech synchronisation, cross-representation preservation, runtime performance and human perception. The work will begin with a Python-first reproducible platform and use personal computing resources, with carefully controlled use of cloud GPU resources only if required and affordable.

Autonomy is defined operationally as the system's ability to select and adapt observable behaviour without a human animator prescribing each movement. It does not imply consciousness, sentience or genuine emotion. The originality and significance of the proposed architecture remain hypotheses to be tested through a structured literature review and experiments.

## 1. Historical foundation

The project is grounded in the author's 2002 DEA mémoire, *MPEG-4 Facial Animation Generator — Programming Extension in VC++*, completed in the context of work at MIRALab, University of Geneva. The publicly available original is linked from the repository README.

The mémoire documents extensions to existing FAGen software, including PCA-related integration; FAP editing and manipulation (weighting, group weighting, blending, extraction, interpolation, information and playback); waveform viewing and audio playback improvements; eyebrow controls; synchronised playback and threading; and extended/repositionable keyframe curves.

This was an engineering contribution within an existing research software environment. The author does not claim to have invented MPEG-4 facial animation, FAPs, PCA, FAGen or the underlying animation engine. The historical work is a starting point and a source of design lessons: parameterised control, temporal interpolation, editing, synchronisation, real-time constraints and designer control. The proposed doctorate is new research; contemporary AI methods must not be retroactively attributed to the 2002 work.

## 2. Problem and motivation

Generating plausible facial motion from speech is not equivalent to deciding which non-verbal behaviour is appropriate in an interaction. Listening, turn-taking, gaze, attention, hesitation, acknowledgement, reaction timing and longer-term behavioural consistency depend on context and temporal relationships, not lip synchronisation alone.

A second challenge is embodiment. Photorealistic and stylised characters have different geometric and expressive affordances. A shared behavioural intention may require different movement amplitudes, timing and deformation in each style. The research will investigate whether behavioural intent can be represented independently of appearance and translated into multiple visual embodiments without losing its meaning.

**Research problem:** design and evaluate an autonomous, context-aware and temporally coherent facial-behaviour system that preserves a computational behavioural identity and expresses shared behavioural intent across photorealistic and stylised avatars.

## 3. Aim and objectives

**Aim:** Develop and empirically evaluate a multimodal AI framework that enables digital humans to autonomously select, generate and adapt facial and head behaviour during interaction, while preserving behavioural coherence and supporting photorealistic and stylised visual embodiments.

Objectives:
1. Define an operational model of autonomy for facial and head behaviour, distinguishing behavioural decision-making from rendering realism.
2. Develop a structured behavioural-state representation incorporating interaction context, short- and longer-term memory, behavioural identity and goals.
3. Investigate multimodal behaviour selection and sequence generation using audio, text and interaction events, with uncertainty-aware fallbacks.
4. Develop temporal and behavioural constraints to reduce abrupt, contradictory, repetitive or contextually inappropriate motion.
5. Design embodiment adapters translating shared behavioural intent into photorealistic and stylised avatar controls.
6. Build a reproducible Python-first platform and compare the proposed system with scripted, reactive and context-aware baselines.
7. Evaluate technical performance and human perceptions using objective metrics, controlled experiments and, subject to ethics approval, a user study.

## 4. Research questions

- **RQ1:** How can an autonomous digital human represent behavioural identity, interaction context, memory and behavioural objectives in a computationally tractable form?
- **RQ2:** How can multimodal observations and interaction history be used to select and generate context-appropriate facial and head behaviour?
- **RQ3:** Which temporal and behavioural constraints improve coherence and reduce undesirable transitions during extended interactions?
- **RQ4:** To what extent can a shared behavioural representation preserve behavioural intent when rendered through photorealistic and stylised embodiments?
- **RQ5:** How can autonomy, behavioural appropriateness, temporal coherence, identity consistency and cross-representation transfer be evaluated reproducibly?

## 5. Hypotheses to test

- **H1 — Context:** A context-aware model will achieve higher behavioural-appropriateness scores than a model conditioned only on current speech or immediate input.
- **H2 — Memory and identity:** Persistent interaction state and behavioural identity will improve consistency across longer sessions compared with a memoryless model.
- **H3 — Constraints:** Explicit temporal and behavioural constraints will reduce measured motion discontinuities and human-rated incoherent transitions.
- **H4 — Cross-embodiment:** A shared semantic/behavioural representation with embodiment-specific adapters will preserve behavioural intent across both avatar styles better than independently authored style-specific policies, under a predefined evaluation protocol.
- **H5 — Separability:** Behavioural decision quality can be measured separately from visual realism; the measures will not be treated as interchangeable.

These are hypotheses, not findings.

## 6. Conceptual architecture

1. **Multimodal perception:** audio, text, turn-taking events, optional visual cues and explicit user controls.
2. **Interaction understanding:** conversational phase, speaker/listener role, event detection, context and uncertainty.
3. **Autonomous behavioural state:** persistent behavioural identity configuration, current state, interaction memory and goals.
4. **Behaviour planner:** selects action class, timing, intensity, duration and transitions; may combine hierarchical policies, rules and learned models.
5. **Shared behavioural representation:** semantic intent and interpretable controls such as gaze, blink, brows, eyes, mouth, head pose and temporal curves.
6. **Embodiment adapters:** map the shared representation to photorealistic and stylised rigs, blendshapes or other supported representations.
7. **Runtime monitoring and adaptation:** constraint checks, confidence monitoring, user feedback and performance instrumentation.

The architecture should operate at multiple timescales: long-term behavioural identity; interaction-level goals and context; short-term gaze, expressions and reactions; and frame-level deterministic interpolation and rendering. An LLM should not be required to decide every animation frame. High-level planning can be separated from latency-sensitive animation control.

## 7. Methodology

### 7.1 Research design

A design-science and experimental approach is proposed:
- Reconstruct the historical design context and conduct a structured literature review.
- Define an operational behaviour vocabulary and formal state representation.
- Build a reproducible facial-animation platform and scripted baseline.
- Implement reactive and context-aware baselines.
- Develop the proposed autonomous planner and embodiment adapters.
- Run controlled experiments, ablations and, if approved, a human evaluation.
- Publish code, configurations, protocols and non-sensitive results.

### 7.2 Technical stack

Python 3, NumPy, SciPy, PyTorch, torchaudio and/or librosa, OpenCV and Blender. Candidate facial representations include blendshape/parametric rigs and FLAME, subject to suitability and licensing. C++ and GPU optimisation should follow profiling, not precede it.

### 7.3 Model comparisons

Candidate baselines and methods:
- Scripted/state-machine behaviour.
- Reactive behaviour driven by current signals.
- Context-aware sequence planning.
- Hierarchical learned policies.
- Transformer-based sequence models where data and compute justify them.
- Generative sequence models only where they offer a testable benefit.

Reinforcement learning is optional and should be pursued only if a suitable reward/evaluation environment can be defined. Avoid selecting fashionable model families without a clear research question.

### 7.4 Datasets

Candidate datasets include VOCA/VOCASET, MEAD and BIWI, plus other benchmarks identified by the literature review. Before use, verify access conditions, licensing, consent, annotation quality, demographic and phonetic coverage, and whether the data support the target behaviours. Do not redistribute restricted datasets or recordings. New participant data should be collected only where a specific gap warrants it and after institutional ethics approval.

### 7.5 Experimental conditions

Compare:
1. Scripted behaviour.
2. Reactive signal-driven behaviour.
3. Context-aware behaviour without persistent memory.
4. Proposed autonomous behaviour with context, identity and memory.
5. Ablations removing memory, identity, context, temporal constraints or shared representation.

Use matched input sequences, controlled avatar assets and pre-registered or otherwise documented evaluation protocols where practical.

## 8. Evaluation

Measure the following dimensions separately:

- **Behavioural appropriateness:** expert or participant ratings against context-sensitive criteria; agreement and uncertainty should be reported.
- **Temporal coherence:** motion velocity, acceleration and jerk; discontinuities; transition smoothness; repetition and timing.
- **Facial motion quality:** geometric or representation-specific errors where valid, plus perceptual assessment.
- **Speech synchronisation:** established audio/visual synchrony measures appropriate to the chosen representation.
- **Identity consistency:** stability of defined behavioural traits across sessions and contexts.
- **Cross-representation preservation:** whether the intended behavioural category and timing remain recognisable across both avatar styles.
- **Autonomy and intervention:** proportion of behaviours selected without manual prescription, correction frequency and intervention rate.
- **Runtime:** latency, throughput, memory and compute use on documented hardware.

Human ratings must not be conflated with objective motion metrics. Observable labels should not be treated as proof of a person's genuine internal emotional state. Human-participant studies require institutional ethics approval.

## 9. Expected contributions — subject to validation

Potential contributions are:
1. An inspectable behavioural-state representation combining identity, interaction context, memory and objectives.
2. An autonomous context-aware facial-behaviour planner.
3. Temporal and behavioural coherence mechanisms.
4. A shared behavioural representation with embodiment-specific adapters.
5. A reproducible evaluation protocol separating decision quality from visual realism.

No novelty claim is final until compared systematically with existing work.

## 10. Feasibility and compute

The project is personal-compute-first. Begin with small models, frozen encoders, short sequences, compact datasets and lightweight avatar assets. Record exact hardware, software versions, runtime and memory. Rent cloud GPU resources selectively only when an experiment cannot reasonably be run locally and the cost is justified. Keep a budget ceiling. No performance or hardware capability is assumed without inventory and measurement.

## 11. Work packages

1. Historical reconstruction and structured literature review.
2. Reproducible Python facial-animation platform.
3. Behavioural state, memory and identity.
4. Autonomous behaviour generation.
5. Cross-representation adapters.
6. Quantitative, qualitative and human evaluation.
7. Integration, dissemination and thesis writing.

## 12. Indicative 48-month schedule

| Period | Planned work |
|---|---|
| Months 1–6 | Literature, research design, scope and ethics planning |
| Months 7–12 | Animation platform, datasets and baselines |
| Months 13–21 | Behavioural state, memory and identity |
| Months 22–27 | Behaviour planner and integrated prototype |
| Months 28–33 | Two embodiments and cross-style experiments |
| Months 34–39 | Evaluation, ablations and publications |
| Months 40–48 | Thesis writing, revisions and defence |

This is an indicative full-time schedule. The institution and supervisor must validate it.

## 13. Risks and mitigations

- **Scope too broad:** restrict the initial behaviour vocabulary and staged deliverables.
- **Insufficient compute:** start with small models and frozen encoders; profile before scaling.
- **Dataset mismatch/licensing:** audit dataset terms and coverage before committing.
- **Subjective evaluation:** combine objective metrics, expert ratings and controlled user studies.
- **Unclear novelty:** conduct a systematic review and maintain a claim-to-evidence matrix.
- **Cross-style mismatch:** define semantic invariants and validate adapters separately.
- **Ethics/privacy:** seek approval before participant recruitment; minimise and protect data.
- **Overreliance on generative models:** retain interpretable baselines and deterministic runtime safeguards.

## 14. Scope and exclusions

The project concerns observable facial and head behaviour in interactive digital humans. It does not attempt to establish consciousness, sentience, genuine emotion, human-level general intelligence or a universal theory of emotion. Full-body animation, unrestricted conversational intelligence and photorealistic rendering research are outside the initial scope unless a supervisor-approved revision makes them essential.

## 15. Preliminary literature

This is a starting bibliography, not a completed systematic review. Bibliographic metadata, versions and relevance must be verified.

- Nguyen et al. (2026), “A survey on generative nonverbal facial behavior for highly realistic embodied agents,” *Intelligent Service Robotics*. https://doi.org/10.1007/s11370-025-00674-2
- Haque, Pavlou & Yumak (2025), “‘Wild West’ of Evaluating Speech-Driven 3D Facial Animation Synthesis: A Benchmark Study,” *Computer Graphics Forum*, 44(2), e70073. https://doi.org/10.1111/cgf.70073
- Cudeiro et al. (2019), “Capture, Learning, and Synthesis of 3D Speaking Styles,” CVPR. https://voca.is.tue.mpg.de/
- Wang et al. (2020), “MEAD: A Large-scale Audio-visual Dataset for Emotional Talking-face Generation,” ECCV. https://wywu.github.io/projects/MEAD/MEAD.html
- Lin et al. (2025), “GLDiTalker: Speech-Driven 3D Facial Animation with Graph Latent Diffusion Transformer,” IJCAI. https://doi.org/10.24963/ijcai.2025/173
- Thambiraja et al. (2025), “3DiFACE: Synthesizing and Editing Holistic 3D Facial Animation.” https://www.microsoft.com/en-us/research/publication/3diface-synthesizing-and-editing-holistic-3d-facial-animation/
- Meetoo, A. (2002), *MPEG-4 Facial Animation Generator — Programming Extension in VC++*, DEA mémoire, University of Geneva, MIRALab. Original source linked in repository README.

## 16. Decisions requiring supervisor confirmation

- Doctoral institution, programme, supervisor and proposal format.
- Full-time/part-time registration and completion schedule.
- Minimum behaviour vocabulary and operational autonomy definition.
- Avatar assets, facial representations and licences.
- Dataset selection, access agreements and ethics requirements.
- Personal hardware inventory and cloud-GPU budget.
- Whether a new interaction dataset is necessary.
- Final novelty claims after systematic review.
