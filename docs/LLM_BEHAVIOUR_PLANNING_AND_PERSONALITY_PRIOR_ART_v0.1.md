# LLM Behaviour Planning and Personality — Prior-Art Assessment v0.1

**Date:** 29 November 2026  
**Purpose:** Test whether explicit behaviour planning, agent profiles/persona, conversation memory, behaviour scheduling and modular planning/driving/rendering are already established.  
**Status:** Targeted prior-art assessment; no systematic-review eligibility decisions made.

## 1. Executive finding

This search materially weakens the current candidate novelty claim.

The following are already demonstrated in prior work:
- explicit separation of LLM-based facial-motion planning, task-agnostic driving and neural rendering (AgentAvatar);
- planner input containing instructions, environment and agent profile/persona;
- conversation history explicitly treated as the agent's memory;
- text descriptions of facial behaviour as an intermediate interface between planning and motion execution;
- LLM-based dyadic behaviour direction with a Director/Dynamic Controller that predicts spatial relations, gaze, gesture synchrony, imitation and nodding, then converts them into low-level constraints for a motion generator (Social Agent);
- real-time multimodal embodied conversational agents combining audio/visual perception, dialogue history, LLM response generation, gesture selection and facial animation (GenECA);
- personality-conditioned behaviour controllers and a scheduler that prioritises competing requests across facial expression, posture/gesture and gaze (personality-driven ECA work, 2021).

Therefore, a thesis cannot claim novelty merely for separating planning from rendering, using agent profiles, including conversation history, employing an LLM to select nonverbal behaviour, coordinating gaze and gestures, or using a behaviour scheduler.

## 2. AgentAvatar — Disentangling Planning, Driving and Rendering for Photorealistic Avatar Agents

**Citation:** Wang, D., Dai, B., Deng, Y. & Wang, B. (2023). "Disentangling Planning, Driving and Rendering for Photorealistic Avatar Agents." arXiv:2311.17465.  
**Status:** arXiv preprint; no peer-reviewed venue verified in this assessment.  
**Paper:** https://arxiv.org/abs/2311.17465  
**Project:** https://dorniwang.github.io/AgentAvatar_project/

### Demonstrated capabilities

The authors explicitly propose three separate components:
1. LLM-based planner;
2. task-agnostic driving model;
3. neural rendering model.

The planner takes a tuple of instruction, environment and agent profile/persona, and generates detailed text descriptions of facial motion. The driving engine maps natural-language descriptions to discrete facial motion tokens; a renderer then produces photorealistic animated video.

The authors explicitly state that conversation history can be appended to the agent profile as memory. In the dyadic evaluation, they use multi-turn DailyDialog conversations and compare planning with and without conversation history/persona. They report that removing memory/persona degrades planner scores. The paper also demonstrates monadic interaction with an environment, and dyadic speaker/listener facial-motion planning.

### Threat to FAGEN Reborn

**Very high.** AgentAvatar already contains the exact broad separation—planning, driving, rendering—that had been considered for FAGEN Reborn. It already uses an agent profile/persona, environment context and conversation history/memory, and it uses text as a representation that can be consumed by different driving engines.

The candidate contribution must not be framed as inventing an explicit planner, a stable agent profile, conversational memory, natural-language semantic control, or a modular planner-to-realiser pipeline.

### Potential distinction to test

The inspected paper is focused on photorealistic facial animation and text-driven motion descriptions. It does not establish validated preservation of a common communicative intent across heterogeneous photorealistic and stylised *rigged 3D embodiments* with different control vocabularies and expressive ranges. That is a possible empirical question, not a proven gap.

The planner's evaluation uses an LLM critic to rank generated descriptions against other candidate descriptions, and the paper itself notes low Hit@1 values and non-deterministic valid outcomes. This creates a methodological opportunity to evaluate behaviour decisions using independent human/annotator judgements, explicit action semantics and multi-valid outcome criteria—but Social Agent and GLARE also provide human evaluation prior art, so this cannot be claimed as wholly missing.

## 3. Social Agent — Mastering Dyadic Nonverbal Behavior Generation via Conversational LLM Agents

**Citation:** Zhang, Z., Zhou, Y., Yao, H., Ao, T., Zhan, X. & Liu, L. (2025). "Social Agent: Mastering Dyadic Nonverbal Behavior Generation via Conversational LLM Agents." *SIGGRAPH Asia 2025 Conference Papers*. DOI: https://doi.org/10.1145/3757377.3763879.  
**Status:** Peer-reviewed SIGGRAPH Asia 2025 conference paper.  
**Paper:** https://arxiv.org/abs/2510.04637

### Demonstrated capabilities

Social Agent combines an autoregressive diffusion motion generator with an LLM-based agentic Director:
- A Scene Designer processes dialogue context and sets initial proxemic relationships and positions.
- A Dynamic Controller is activated for each generation round and examines scene context, previous motion descriptions, current orientation/distance, head orientation, upcoming transcripts and visual descriptions of the participants' poses.
- Separate channels predict spatial relation changes, gesture synchrony (matching/meshing, including imitation or nodding), and gaze contact with target timing.
- A Decision Integrator selects a coherent combination of proposed adjustments or no adjustment.
- A Control Signal Parser maps high-level outputs to low-level motion constraints for the diffusion generator.
- The system uses a continuous feedback loop and evaluates human likeness, beat matching and interaction level in user studies.
- The paper describes facial animation through the Unreal Engine MetaHuman plugin, alongside full-body motion generation.

### Threat to FAGEN Reborn

**Extremely high** for the broad concept of an LLM-based behaviour planner coordinating nonverbal actions in dyadic interaction. Social Agent already has hierarchical reasoning, multi-scale behaviour channels, action timing, gaze, nodding, imitation, decision integration, low-level control mapping and feedback.

### Potential distinction to test

The inspected paper focuses on dyadic body motion, spatial relation, gaze and gesture synchrony; its face rendering is handled through MetaHuman audio-driven animation. It does not establish a general-purpose semantic action layer that has been validated across heterogeneous stylised and photorealistic facial rigs, nor a persistent per-agent policy that remains stable across separate sessions. These are candidate distinctions only.

Its study also relies on user evaluations and compares against single-person gesture models because suitable dyadic code was unavailable at writing time. A future FAGEN Reborn experiment must compare directly with strong available interactive systems or clearly disclose why exact reproduction is impossible.

## 4. GenECA — General-Purpose Framework for Real-Time Adaptive Multimodal Embodied Conversational Agents

**Citation:** Patapati, S., Tatineni, A. & Srinivasan, T. (2025). "GenECA: A General-Purpose Framework for Real-Time Adaptive Multimodal Embodied Conversational Agents." *Interspeech 2025*.  
**Paper:** https://www.isca-archive.org/interspeech_2025/patapati25_interspeech.pdf

### Demonstrated capabilities

The paper describes a modular real-time system combining:
- webcam/microphone multimodal sensing;
- facial landmark, head pose, eye gaze and posture tracking;
- audio transcription and paralinguistic features;
- lightweight classifiers and composite scores for triggering behaviours;
- dialogue management using an LLM, with conversation history and nonverbal cues in the prompt;
- gesture selection using an LLM or Behavior Markup Language;
- facial expressions, backchannel behaviours, lip synchronisation and TTS;
- Unity rendering with a rigged avatar and a queue to synchronise gestures and facial movement.

The paper's authors describe the system as autonomous and context-aware, without a human operator. It also supports developer-configurable models, dialogue policies and action mappings.

### Threat to FAGEN Reborn

High for modular real-time multimodal ECAs, dialogue-history conditioning, LLM-based gesture selection and synchronized speech/facial animation.

### Potential distinction to test

GenECA's described behaviour layer relies substantially on threshold-triggered pathways, pre-authored animation libraries or a Gesture Judge. Its avatar is a rigged Unity character with predefined blendshapes. It is not a demonstrated general-purpose semantic cross-rig planner for heterogeneous photorealistic and stylised avatars. However, this must be checked against further integrated ECA work.

## 5. Personality-conditioned nonverbal behaviour and scheduling

**Citation:** "Expressing Personality Through Non-verbal Behaviour in Real-Time Interaction" (2021), *Frontiers in Psychology*.  
**Source:** https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2021.660895/full

The system describes behaviour controllers for facial expressions, posture/gestures and gaze. A behaviour scheduler prioritises and selects among multiple behaviour requests and sends the selected action to the animation engine. Personality-related parameters influence both emotional expression and how behaviours are executed.

This is direct prior art against any claim that personality-conditioned nonverbal behaviour or priority-based scheduling of multiple action requests is new. The paper's trait model is limited and its interaction scope differs from modern LLM-based digital humans, but the architecture concept already exists.

## 6. What remains plausible — and what does not

### Not novel by itself

- planning/driving/rendering separation;
- LLM-generated facial-motion descriptions;
- an agent profile/persona as planner input;
- conversational history as memory;
- high-level text as a motion-control interface;
- LLM-driven gaze/gesture/nodding decisions;
- multimodal real-time ECA pipelines;
- behaviour controllers and priority schedulers;
- a feedback loop from generated/observed movement to future nonverbal actions.

### Candidate contribution to investigate

A narrower research programme could test whether an **explicit, typed, inspectable and embodiment-validated semantic action contract** can preserve communicative function across heterogeneous photorealistic and stylised facial rigs.

This would require:
1. A formally specified action ontology (e.g., attention allocation, acknowledgment, uncertainty display, turn-yielding, affiliative response) with observable operational definitions.
2. A stable, configurable agent policy represented separately from transient interaction state and from inferred human psychological traits.
3. Explicit temporal and conflict constraints for concurrent facial, gaze and head actions.
4. An adapter interface with measurable semantic preservation and graceful degradation when a target rig lacks a control.
5. Matched-realiser experiments to isolate the planner and adapter from visual rendering quality.
6. Evaluation across multiple genuinely different rigs, including stylised and photorealistic embodiments, using both objective control-level checks and human assessment of communicative function.

Even this is not yet confirmed as novel. Search must expand into behaviour markup languages, embodied conversational agent architectures, facial action retargeting, multimodal animation control and semantic motion representations.

## 7. Research integrity and practical implications

- AgentAvatar is an arXiv preprint in the record inspected; do not cite it as peer-reviewed without verification.
- Social Agent is a peer-reviewed SIGGRAPH Asia 2025 paper and must be treated as a major direct competitor.
- GenECA is a peer-reviewed Interspeech 2025 paper, but its "first" claims are author claims and should not be repeated without qualification.
- The 2021 personality scheduler is prior art for personality-conditioned behaviour and scheduling.
- A research contribution cannot be established by renaming existing modules. It must be demonstrated through explicit definitions, baselines, ablations and reproducible evidence.

## 8. Status

- AgentAvatar project page and main arXiv text inspected: yes.
- Social Agent main arXiv/published-paper text inspected: yes.
- GenECA Interspeech paper inspected: yes.
- Personality/scheduler study publisher page inspected: abstract/selected sections only.
- Supplementary/code audits: outstanding.
- Formal systematic-review inclusion decisions: not made.
- Novelty claim: not confirmed.
