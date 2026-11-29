# FAGEN Reborn — Full-Text Competitor Analysis v0.1

**Date:** 29 November 2026  
**Status:** First comparative batch; partial full-text review.  
**Purpose:** Test the proposed thesis architecture against the strongest identified prior systems. This is not a completed systematic review and does not establish a final novelty claim.

## 1. Executive finding

The first comparison batch substantially narrows the safe novelty space.

The literature already demonstrates:
- real-time multimodal perception and neural listening-behaviour generation;
- facial/head listener-response generation conditioned on speaker signals;
- user-customisable listener attributes and text-guided behavioural control;
- use of past motion to maintain continuity and behavioural habits across generated segments;
- multimodal language-model generation using speech content, acoustics and speaker emotion;
- identity disentanglement for generating responses with different listener identities;
- real-time prediction of nodding timing and type;
- internal affective states driving coordinated verbal and nonverbal behaviour in conversational agents;
- integration with more than one facial representation or avatar interface.

Therefore, FAGEN Reborn cannot claim any of these elements as novel in isolation. A viable contribution, if the expanded review supports it, must be more precise than "autonomous facial behaviour", "persistent identity", "multimodal listener generation", "temporal coherence" or "cross-avatar animation".

The most promising remaining proposition is a **modular, inspectable behaviour-planning and evaluation framework** that explicitly separates stable agent configuration, transient interaction state, communicative action selection, temporal scheduling, embodiment adaptation and low-level motion realisation. Even this is only a hypothesis: no absence claim is justified until systematic searches and code-level comparisons are complete.

## 2. Evidence and review rules

This document distinguishes:
- **Demonstrated:** explicitly described in the retrieved paper or official project resource.
- **Not identified in inspected material:** not found in the sections or resources examined; this is not proof of absence.
- **Unverified:** requires additional full-text, supplementary-material, code or author clarification.

The comparison does not infer that a system lacks a capability merely because the abstract omits it. Where a complete paper was not available, the evidence level is stated.

## 3. Comparative capability matrix

Legend: **Y** = explicitly demonstrated/described; **P** = partial or narrower analogue; **NR** = not identified in inspected material; **U** = unverified because material inspected is insufficient.

| System | Multimodal input | Behaviour output / scope | User/identity configuration | History / continuity | Real-time | Embodiment / representation | Main evidence limitation |
|---|---|---|---|---|---|---|---|
| ReNeLiB (2023) | Y: real-time multimodal social cues | Neural listening behaviour | U | U | Y: real-time toolkit and performance evaluation | Y: FLAME and ARKit | Official project page and institutional abstract inspected; complete paper/code audit outstanding |
| CustomListener (CVPR 2024) | Y: speaker motion, audio, speech content + text prior | Listener facial expression and head motion | Y: free-form text attributes including identity/personality/relationship/attitude | Y: past-guided motion prior and previous portrait/motion context for segment continuity | U: generation is segment-based; real-time deployment not established in inspected sections | P: 3DMM motion plus PIRenderer; target rig/style transfer not the paper's main claim | Main paper inspected; supplementary details and code audit outstanding |
| Active Listener (2024 preprint; later ICASSP 2025 record) | P: speaker audio | Continuous listener head pose (roll, pitch, yaw) | NR | P: sequential model uses temporal audio context; persistent agent profile not identified | Y: real-time generation claimed | P: head-pose output; avatar integration not established in inspected paper text | arXiv full text inspected; confirm final proceedings version and code details |
| Lai et al. (CVPR 2025) | Y: speech text, acoustic tokens and speaker emotion from facial motion | Listener facial-motion tokens / listening-head generation | Y: identity disentanglement and controllable listener identity | P: history speech content and prior listener response tokens appear in autoregressive sequence | U: model is sequential, but real-time interactive latency not established in inspected sections | P: 3DMM/VQ-VAE identity conditioning; heterogeneous rig/style transfer not demonstrated by inspected method | Main paper inspected; supplementary and code audit outstanding |
| Kato et al. (ICMI 2025) | Y: speaker and listener audio; VAD/VAP and backchannel prediction | Timing and type of nodding | NR | P: short-horizon voice activity projection and backchannel feedback; persistent profile not identified | Y: real-time avatar attentive-listening system | P: avatar system; cross-rig semantic transfer not identified | arXiv full text inspected; check exact final ACM version and user-study details |\n| GLARE (2026 preprint) | Y: speaker audio, prosody, audio-derived emotion, listener reference/context | Six event types: nod, shake, smile, laugh, frown, surprise | P: listener identity/reference image | P: previous audio and motion windows; persistent profile not identified | U: not established in inspected paper | P: reference-conditioned generated listener video; cross-rig semantic transfer not demonstrated | Full arXiv text and appendices inspected; code and peer-review status audit outstanding |
| Greta (2003) | P: conversational input and internal affective dynamics; exact sensor modalities require full-text inspection | Coordinated verbal and nonverbal signals | P: internal affective state model | P: dynamic activation/deactivation of affective states during dialogue | Y: paper abstract describes real-time 3D agent | U | Abstract and bibliographic record inspected; full paper extraction outstanding |
| INFP (CVPR 2025) | Y: dual-track agent and partner audio | Unified speaking/listening head motion and interactive feedback | P: appearance-independent motion latent; person-generic portrait conditioning | Y: learnable motion memory banks and previous 10 generated frames | Y: real-time generation claimed | P: person-generic portrait/video; stylised rig transfer not established | Main paper inspected; supplement/code and licence audit outstanding |
| ARIG (ICCV 2025) | Y: dual-track audio and visual motion | Unified frame-wise interactive head generation | NR: explicit stable agent policy not identified | Y: long-range context cache and previous motion | Y: 31 FPS reported | P: head motion coefficients and optical-flow rendering; cross-rig semantic transfer not demonstrated | Main paper inspected; supplement/code audit outstanding |
| Learning to Listen (CVPR 2022) | Y: speaker facial motion and speech audio | Non-deterministic autoregressive listener facial motion | NR | Y: autoregressive long-horizon motion; manifold intended to prevent drift | U | P: 3D facial motion with optional photorealistic rendering | Main paper inspected; code/data audit outstanding |
| AgentAvatar (2023 preprint) | P: instruction, environment, agent profile/persona, dialogue history | LLM-planned facial motion descriptions | Y: agent profile/persona | Y: conversation history explicitly used as memory | U | P: task-agnostic text-to-motion driver; photorealistic renderer | Main arXiv text and project page inspected; code audit outstanding |
| Social Agent (SIGGRAPH Asia 2025) | Y: dyadic audio, transcripts, scene context, previous motion descriptions and visual pose descriptions | LLM-directed gaze, gesture synchrony, nodding, spatial relations + dyadic motion | P: character settings/relationship and scene configuration | Y: previous-round motion/context and continuous feedback | P: round-based generation; low-latency real-time not established in inspected sections | P: full-body dyadic motion and MetaHuman facial animation; stylised facial rig transfer not demonstrated | Main paper inspected; code/supplementary audit outstanding |
| GenECA (Interspeech 2025) | Y: audio, video, facial/gaze/posture and paralinguistic features | Dialogue, gestures, backchannels, facial animation and lip sync | P: developer-configurable dialogue policies and avatar | Y: conversation history included in LLM prompt | Y: real-time framework described | P: Unity rigged avatar/blendshapes; cross-rig semantic transfer not demonstrated | Main paper inspected; code audit outstanding |
| Personality ECA scheduler (2021) | P: real-time user sensing including gesture/position | Facial, posture/gesture and gaze behaviour commands | Y: personality-related parameters | U | Y: real-time interaction system | P: animation engine with multimodal controls | Selected paper text/abstract inspected; full methodological extraction outstanding |

**Important:** "NR" means not identified in the inspected material. It does not mean the original authors did not implement the capability.

## 4. Detailed study assessments

### 4.1 ReNeLiB — real-time neural listening behaviour (ICMI 2023)

**Citation:** Withanage Don, D. S., Müller, P., Nunnari, F., André, E. & Gebhard, P. (2023). "ReNeLiB: Real-time Neural Listening Behavior Generation for Socially Interactive Agents." *Proceedings of the 25th ACM International Conference on Multimodal Interaction*, 507–516. DOI: https://doi.org/10.1145/3577190.3614133

**Evidence inspected:** Official project page and DFKI institutional publication abstract. The project page links the paper, code and data; the full ACM paper has not yet been extracted in this batch.

**Demonstrated capabilities:** A toolkit integrating real-time multimodal social-cue feature extraction, neural behaviour generation and visualisation. It supports FLAME-based and Apple ARKit-based interactive agents. The project provides pretrained behavioural models derived from psychotherapy interactions and reports evaluation of real-time performance.

**Threat to FAGEN Reborn:** Very high for any claim that a unified real-time perception → neural listening behaviour → avatar integration pipeline is missing. The existence of both FLAME and ARKit support also makes a generic claim of multi-representation support indefensible.

**Potential distinction to test:** Does ReNeLiB define a semantic communicative action layer independent of the output representation, or are behaviours predicted directly in representation-specific parameter spaces? Does it maintain stable agent configuration and interaction history beyond the current session? Does it plan a coordinated repertoire including gaze, face and head actions with explicit temporal constraints? These are open inspection questions, not established omissions.

**Next:** Retrieve the ACM paper, inspect model architecture and feature schema, clone/read the public code if feasible, and map each input/output to the FAGEN Reborn candidate architecture.

Sources:
- Project: https://daksitha.github.io/ReNeLib/
- Institutional record: https://www.dfki.de/web/forschung/projekte-publikationen/publikation/14567
- DOI: https://doi.org/10.1145/3577190.3614133

### 4.2 CustomListener — text-guided responsive listener generation (CVPR 2024)

**Citation:** Liu, X., Guo, Y., Zhen, C., Li, T., Ao, Y. & Yan, P. (2024). "CustomListener: Text-guided Responsive Interaction for User-friendly Listening Head Generation." *Proceedings of CVPR 2024*, 2415–2424.

**Evidence inspected:** Main CVPR paper PDF, including introduction, framework, method, dataset annotation and metrics.

**Demonstrated capabilities:**
- The inputs include speaker motion coefficients, audio, speech content and a text prior.
- A GPT-generated text prior is built from user-customised listener attributes and speaker content.
- User attributes include identity, personality, relationship and attitude.
- The Static-to-Dynamic Portrait module combines text, audio and speaker-motion information to create time-dependent portrait tokens.
- The Past-Guided Generation module uses past motion to generate a motion prior and condition diffusion-based listener-motion generation.
- The paper explicitly targets coherent long-term generation and maintenance of customised behavioural habits across segments.
- The generated motion includes 64-dimensional expression and 6-dimensional pose coefficients.
- The study uses ViCo and RealTalk, adding text annotations for emotion, action units and head movement.
- The authors evaluate motion distance, variation/diversity, speaker-listener temporal correlation, temporal naturalness and image quality.

**Threat to FAGEN Reborn:** Very high. This is the strongest counterexample so far to claims that user-defined behavioural attributes, text-guided nonverbal responses, history-conditioned continuity or temporally coherent listener generation are unexplored.

**Critical distinction:** The past-guided mechanism is genuine prior art for continuity and habitual motion across segments. FAGEN Reborn must not relabel that mechanism as novel "persistent memory". A possible distinction is a formally separated state model that represents stable agent configuration and changing conversational interaction state as distinct objects, with explicit action-level scheduling and a semantic embodiment-independent output. This needs direct comparison with the full CustomListener implementation.

**Not established by inspected sections:** Persistent memory across separate conversations; general-purpose planning over a broad action ontology; independent communicative-intent transfer between photorealistic and stylised rigs; real-time closed-loop deployment. These must be checked against supplementary material and code before being treated as gaps.

**Next:** Inspect supplementary PDF and code, especially prompt-generation logic, segment handover, past-motion representation, long-video inference, and whether target rendering is tied to a fixed face model.

Source: https://openaccess.thecvf.com/content/CVPR2024/papers/Liu_CustomListener_Text-guided_Responsive_Interaction_for_User-friendly_Listening_Head_Generation_CVPR_2024_paper.pdf

### 4.3 Active Listener — continuous listener head motion

**Citation:** Ghosh, B., Li, E. & Guha, T. (2024). "Active Listener: Continuous Generation of Listener's Head Motion Response in Dyadic Interactions." arXiv:2409.20188; associated ICASSP 2025 publication record, DOI: https://doi.org/10.1109/ICASSP49660.2025.10889429.

**Evidence inspected:** arXiv full text and IEEE publication abstract.

**Demonstrated capabilities:** A graph-based cross-modal model maps speaker audio to continuous listener head-pose angles (roll, pitch, yaw). It avoids reducing all head motion to binary nod/shake events and reports evaluation on dyadic IEMOCAP sessions, including 4.5-degree overall error and real-time frame rate.

**Threat to FAGEN Reborn:** High for continuous, data-driven listener head-motion generation and real-time response. It reinforces that a broad facial-behaviour planner must be distinguished from a head-motion synthesiser.

**Potential distinction to test:** A broader coordinated action space, explicit conversational role/state, persistent agent configuration, action-level intent, gaze/facial coordination and embodiment-independent semantic controls. The inspected text does not establish these as absent.

**Next:** Verify the final peer-reviewed paper's details and inspect code, evaluation protocol, input window/history and latency.

Sources:
- https://arxiv.org/abs/2409.20188
- https://ieeexplore.ieee.org/document/10889429/

### 4.4 Lai et al. — multimodal and multi-identity listener generation (CVPR 2025)

**Citation:** Lai, P., Zhong, W., Qin, Y., Ren, X., Wang, B. & Li, G. (2025). "LLM-driven Multimodal and Multi-Identity Listening Head Generation." *Proceedings of CVPR 2025*, 10656–10666. DOI: https://doi.org/10.1109/CVPR52734.2025.00996.

**Evidence inspected:** Main CVPR paper PDF, including architecture, multimodal token sequence, identity disentanglement, datasets and ablations.

**Demonstrated capabilities:**
- Processes speech content, speech acoustic tokens and speaker emotion derived from facial motion.
- Uses an autoregressive multimodal language-model framework to generate listener-response tokens.
- Includes history speech content and previous listener-response tokens in the sequence.
- Uses an identity-disentangled VQ-VAE, with instance normalisation to remove identity-specific variation and adaptive instance normalisation to inject listener identity during decoding.
- Evaluates on L2L-trevor and RealTalk.
- Reports ablations for multimodal input and identity disentanglement.
- Reports a human preference evaluation in which volunteers preferred its output to LM-listener in 86.4% of comparisons and to ground truth in 65.8% of comparisons (as reported by the authors; interpretation depends on the study protocol).

**Threat to FAGEN Reborn:** Very high for multimodal listening-head generation, autoregressive history, and identity-separated facial response synthesis. A thesis claim that these elements have not been combined would be false.

**Critical distinction:** Listener identity conditioning is not automatically the same as a persistent behavioural policy/profile that governs *which* communicative action should be selected, when, and under what interaction state. Similarly, previous-token context is not automatically equivalent to explicit long-horizon interaction memory. These distinctions must be operationally defined and compared, not asserted rhetorically.

**Not established by inspected sections:** General-purpose multi-action scheduling, persistent profile updates across separate interactions, explicit gaze planning, cross-rig/photorealistic-to-stylised semantic transfer, and real-time interactive latency. Verify supplementary material and code.

**Next:** Inspect supplementary material, training data assumptions, token timing, model size/inference latency, identity generalisation protocol and evaluation design.

Source: https://openaccess.thecvf.com/content/CVPR2025/papers/Lai_LLM-driven_Multimodal_and_Multi-Identity_Listening_Head_Generation_CVPR_2025_paper.pdf

### 4.5 Kato et al. — real-time nodding timing and type (ICMI 2025)

**Citation:** Kato, K., Inoue, K., Lala, D., Ochi, K. & Kawahara, T. (2025). "Real-time Generation of Various Types of Nodding for Avatar Attentive Listening System." *Proceedings of the 27th ACM International Conference on Multimodal Interaction*, 209–217. DOI: https://doi.org/10.1145/3716553.3750764.

**Evidence inspected:** arXiv full text and ACM proceedings abstract.

**Demonstrated capabilities:**
- Extends Voice Activity Projection to predict the timing and type of nodding.
- Uses both speaker and listener audio, voice-activity prediction and verbal-backchannel prediction.
- Uses multi-task learning and pretraining on general dialogue data.
- Predicts nodding continuously and in real time, then integrates the model into an avatar attentive-listening system.
- Reports timing/type prediction experiments and subjective evaluations against a baseline that nods whenever a verbal backchannel occurs.

**Threat to FAGEN Reborn:** High for real-time event prediction, action timing and a feedback loop that suppresses excessive nodding. The paper's model predicts nod timing/type rather than a complete general-purpose facial/gaze/head action plan.

**Potential distinction to test:** Coordination of multiple behaviour channels, action conflicts, gaze and facial actions, persistent behavioural profile, multi-timescale planning and semantic transfer across embodiments. These are candidate distinctions, not confirmed absences.

**Next:** Inspect final ACM paper and source code; extract the human evaluation protocol, participant count, timing definitions and latency.

Sources:
- https://arxiv.org/abs/2507.23298
- https://doi.org/10.1145/3716553.3750764
- https://github.com/MaAI-Kyoto/MaAI

### 4.6 Greta — internal affective state and coordinated nonverbal behaviour (2003)

**Citation:** de Rosis, F., Pelachaud, C., Poggi, I., Carofiglio, V. & De Carolis, B. (2003). "From Greta's mind to her face: modelling the dynamics of affective states in a conversational embodied agent." *International Journal of Human-Computer Studies*, 59(1–2), 81–118. DOI: https://doi.org/10.1016/S1071-5819(03)00020-X.

**Evidence inspected:** Publisher abstract and bibliographic record only.

**Demonstrated at abstract level:** A real-time 3D embodied conversational agent manifests dynamically activated/deactivated affective states through coordinated and synchronised verbal and nonverbal signals.

**Threat to FAGEN Reborn:** High against any claim that internal state driving facial behaviour in an embodied conversational agent is new. It is foundational prior art and should be treated as such.

**Next:** Retrieve full text and extract the state model, behaviour-selection mechanisms, timing/synchronisation and evaluation.

Source: https://www.sciencedirect.com/science/article/pii/S1071-5819(03)00020-X

## 5. Refined problem formulation

The original broad proposition—autonomous, context-aware, temporally coherent facial behaviour across photorealistic and stylised avatars—is not yet sufficiently differentiated. Multiple subcomponents already exist.

A narrower proposition worth testing is:

> A reproducible, modular and inspectable architecture that explicitly separates stable agent configuration from transient interaction state; selects and schedules coordinated conversational facial, gaze and head actions over multiple timescales; represents communicative intent independently of avatar-specific controls; and evaluates action-selection quality separately from motion synthesis and rendering across heterogeneous embodiments.

The distinction between components must be operational:

1. **Stable agent configuration:** explicitly specified, versioned behavioural parameters and constraints. This is not a claim to infer a real person's personality.
2. **Transient interaction state:** current role, turn-taking phase, recent conversational events, attention target, uncertainty and relevant short-term history.
3. **Behaviour planner:** selects action classes and schedules onset, duration, intensity, interruption, priority and transition.
4. **Semantic action representation:** records communicative function and action parameters without binding them to a particular rig.
5. **Embodiment adapter:** maps semantic action intent to available controls and expressive range on a target rig.
6. **Motion realiser:** performs low-level motion synthesis, interpolation and rendering.

This decomposition may be useful as an engineering and evaluation framework, but architecture diagrams alone are not a doctoral contribution. The research must demonstrate measurable benefits over strong baselines and ablations.

## 6. Revised candidate research questions

These are working questions, subject to revision after the wider review.

- **RQ1 — State separation:** Does explicitly separating stable agent configuration from transient interaction state improve behavioural consistency and context sensitivity compared with systems that condition generation on current inputs and/or recent motion history?
- **RQ2 — Action planning:** Does explicit selection and scheduling of a coordinated set of facial, gaze and head actions improve communicative appropriateness over single-channel or direct motion-generation baselines?
- **RQ3 — Temporal control:** Do explicit multi-timescale constraints and action-transition rules improve temporal coherence, reduce conflicting/excessive behaviour and preserve responsiveness?
- **RQ4 — Semantic embodiment adaptation:** Does a communicative-intent representation plus embodiment-specific adapters preserve behavioural function better than direct low-level parameter retargeting across photorealistic and stylised rigs?
- **RQ5 — Evaluation:** Can planner decision quality be measured independently from motion fidelity and rendering quality, and do these measures predict human judgements of appropriateness and coherence?

No hypothesis is confirmed. Each question needs an operational definition, measurable outcome and feasible baseline.

## 7. Baselines and experiments implied by the prior art

The baseline plan must be stronger than scripted versus proposed:

- **B0 — Scripted/rule-based:** deterministic hand-authored behaviour rules.
- **B1 — Reactive model:** current multimodal input only.
- **B2 — Motion-history conditioned:** current input plus previous generated motion/context, reflecting approaches such as CustomListener.
- **B3 — Identity-conditioned generator:** separates target identity from response motion, reflecting Lai et al.
- **B4 — Event-specific real-time predictor:** nodding/backchannel timing/type, reflecting Kato et al.
- **B5 — Proposed modular planner:** explicit stable configuration + transient interaction state + coordinated action scheduling + semantic embodiment adapter.

Where feasible, reproduce or adapt public baselines. Where exact reproduction is blocked by unavailable data, licenses, hardware or dependencies, document the limitation and use a clearly labelled approximation rather than claiming reproduction.

Required ablations:
- remove stable configuration;
- remove interaction history;
- remove explicit temporal constraints;
- remove action coordination;
- replace semantic embodiment adapter with direct parameter mapping;
- compare planner outputs under matched motion realisers.

## 8. Evaluation consequences

The reviewed papers show why one aggregate animation score is insufficient.

Separate at least four layers:

**A. Decision/planning quality**
- event/action appropriateness against annotated or expert-labelled references;
- onset timing error and duration error;
- action precision/recall and calibration;
- excessive or contradictory action rate;
- response latency.

**B. Temporal/motion quality**
- position/rotation continuity;
- velocity, acceleration and jerk distributions;
- transition discontinuities;
- motion diversity without instability;
- coordination/cross-correlation with relevant conversational events.

**C. Embodiment/visual quality**
- semantic action preservation after adaptation;
- rig-limit violations and clipping;
- identity preservation;
- rendering quality and perceptual realism.

**D. Human-centred outcomes**
- perceived responsiveness, appropriateness, coherence and consistency;
- separate ratings for photorealistic and stylised embodiments;
- controlled comparisons with randomised presentation and preregistered analysis where possible.

Avoid using predicted or annotated emotion labels as proof of a person's true internal emotional state. Measure observable behaviour and perceived communication function.

## 9. Immediate next work

1. Retrieve and analyse the full ReNeLiB paper and public code.
2. Inspect CustomListener supplementary material and code, focusing on past-guided continuity and long-video generation.
3. Inspect Lai et al. supplementary material and code, focusing on autoregressive history and identity disentanglement.
4. Verify the final Active Listener and Kato publication versions and extract evaluation details.
5. Retrieve Greta full text.
6. Expand citation chasing from these papers to RLHG, Learning2Listen, ELP, LM-listener, RealTalk, ViCo, listener backchannel prediction, gaze/turn-taking and multimodal conversational-agent architectures.
7. Add each extracted study to the evidence matrix with source, page/section, evidence level, limitations and screening status.
8. Only after these steps revise the proposal's novelty and contribution claims.

## 10. Status

- Seed records registered in pilot log: 12.
- Competitor studies assessed in this document: 6.
- Main-paper/full-text materials inspected: CustomListener, Lai et al., Active Listener and Kato et al.
- Official project/institutional abstract inspected: ReNeLiB.
- Publisher abstract/bibliographic record inspected: Greta.
- Supplementary/code audits completed: 0.
- Formal systematic-review inclusion decisions: 0.
- Database-complete searches: not yet performed.
- PRISMA counts: not available.
- Novelty claim: provisional and unconfirmed.


## 11. Additional major competitor: GLARE (2026 preprint)

Liao et al., "GLARE: Generating Listening Heads with Appropriate Reactions" (arXiv:2609.40317; posted 30 September 2026) is a highly relevant new competitor.

GLARE reports 107,149 paired speaker-audio/listener-video samples, approximately 147 hours, and 64,557 event-level reaction annotations across six classes. It uses a flow-matching transformer conditioned on speaker audio, emotion, prosody, listener reference/context and previous audio/motion windows. It introduces reaction-specific metrics R-F1, R-tIoU, R-ATD and R-FID. It also reports a human evaluation of 100 generated videos, 165 reaction events and 23 participants, rating naturalness, contextual appropriateness and timing plausibility.

**Consequences:** We must abandon any claim that reaction event detection/timing/type, reaction-aware generation, reaction-specific metrics or human assessment of listener reaction appropriateness are missing from the field.

**Potentially unresolved distinctions to test:** explicit separation of stable agent configuration from transient interaction state; broad coordinated planning over gaze, blink, expression, head pose and turn-management actions; semantic decision-making among multiple valid responses; persistent long-horizon policy/state; and communicative-intent preservation across photorealistic and stylised rigs.

**Methodological cautions:** GLARE's labels are generated by a visual reaction detector and manually verified, not all independently hand-labelled semantic judgements. Its metrics compare generated events with reference events despite the paper acknowledging that multiple reactions can be valid. The human study is valuable prior art, but its sample and design need close inspection. Training reportedly uses 4× NVIDIA L40S GPUs, so it is not a practical baseline to reproduce wholesale on the project's initial personal-compute setup. The authors describe dataset terms and a no-raw-media redistribution policy; any reuse must independently verify source dataset permissions.

A focused assessment is published at `docs/GLARE_2026_PRIOR_ART_ASSESSMENT_v0.1.md`.

**Status:** full arXiv text and appendices inspected; public code audit and independent dataset/licence verification outstanding; peer-review status not established; no formal screening decision made.


## 12. Unified dyadic interaction systems: ARIG, INFP and Learning to Listen

A targeted extension beyond listener-only generation is documented in `docs/DYADIC_INTERACTIVE_GENERATION_PRIOR_ART_v0.1.md`.

- **ARIG (ICCV 2025)** already combines dual-track audio and visual motion, long-range contextual summaries, explicit conversational-state understanding (including interruptions, pauses, feedback and waiting), previous motion and real-time frame-wise generation. It is a very strong counterexample to a novelty claim based merely on context/state-aware real-time head generation.
- **INFP (CVPR 2025)** already uses a unified generator for speaking/listening transitions, dual-track audio, learnable motion memory banks and an appearance-independent motion latent. It is a strong counterexample to a novelty claim based on role-independent dyadic generation or learned motion memory.
- **Learning to Listen (CVPR 2022)** already generates multiple plausible listener motions autoregressively from multimodal speaker input and reports long-horizon generation without motion drift.

**Research consequence:** The candidate thesis must distinguish state estimation and motion synthesis from an explicit, inspectable behavioural policy/planner that selects communicative actions under stable agent configuration and maps their semantic intent across heterogeneous embodiments. This remains unproven as a gap.


## 13. LLM planning, agent profiles and behaviour scheduling

A further prior-art assessment is published at `docs/LLM_BEHAVIOUR_PLANNING_AND_PERSONALITY_PRIOR_ART_v0.1.md`.

- **AgentAvatar (2023 preprint)** explicitly separates LLM planning, task-agnostic driving and rendering; takes instruction, environment and agent profile/persona; and explicitly permits conversation history to be appended as agent memory.
- **Social Agent (SIGGRAPH Asia 2025)** uses an LLM-based Director/Dynamic Controller to plan dyadic gaze, gesture synchrony, nodding and spatial relations, integrates decisions and maps them to low-level motion constraints with a feedback loop.
- **GenECA (Interspeech 2025)** combines real-time multimodal sensing, conversation history, LLM dialogue management, LLM gesture selection, facial/backchannel animation and Unity rendering.
- **Personality-conditioned ECA scheduling (2021)** already uses personality-related parameters and a priority scheduler across facial, posture/gesture and gaze behaviours.

**Research consequence:** the broad separation of planning/driving/rendering, agent profiles, history, LLM-based behaviour selection, gaze/gesture coordination and priority scheduling are all established prior art. The remaining candidate must be tested at the level of a formally specified semantic action contract, stable policy/state separation, temporal/conflict constraints and measured cross-rig semantic preservation. No novelty claim is confirmed.


## 14. Cross-embodiment semantic facial transfer

The assessment `docs/CROSS_EMBODIMENT_FACIAL_SEMANTICS_PRIOR_ART_v0.1.md` reviews several direct comparators.

- **Zhu & Joslin (2024)** map marker-based motion to anatomy-inspired FACS/muscle parameters and transfer semantic facial expression to human, human-like and nonhuman characters. Their limitations include shared-topology requirements, manually tuned patch scalars and difficulty with highly stylised/animal-like faces.
- **Choi et al. (2025)** use semantically corresponding local facial patches to transfer expressions from source performance video to stylised 3D characters with different feature proportions.
- **FreeAvatar (SIGGRAPH Asia 2024)** describes an expression-driven multi-avatar animator mapping expressive semantics to avatar controls and using shared multi-avatar training.
- **Omens et al. (2026)** calibrate facial rigs and trackers to produce more semantically meaningful controls across different rig frameworks.

**Consequence:** Semantic expression transfer, stylised retargeting, multi-avatar expression models and rig semantic calibration are all established prior art. A potential distinction is the *joint* planning-to-realisation problem: preserving a high-level communicative action selected by an autonomous planner across different rigs, including missing controls and differing expressive ranges. This remains unverified and must be searched against integrated systems.


## 15. Additional cross-embodiment systems: NFS and blendshape retargeting

- **Neural Face Skinning (Eurographics 2025)** directly retargets expression between different face meshes, including stylised examples, using global identity/expression codes and per-vertex skinning weights. Its project page reports temporal jitter, no head/neck motion and reduced performance outside the training shape distribution. The public repository is incomplete in the inspected state, with several TODOs for inference, evaluation, data preparation and checkpoints.
- **Lee et al. (2025)** predict 51 Apple ARKit blendshape coefficients from 3D facial deformation features, with FLAME experiments and claimed avatar transfer where compatible blendshapes are available. They report 66 FPS on an RTX 4090.
- These works further weaken broad claims around mesh-agnostic expression transfer or portable blendshape-level output. They do not, based on inspected material, establish autonomous communicative action selection or a general action-level policy that adapts when a rig lacks a control. That distinction remains a hypothesis, not a confirmed gap.

See `docs/CROSS_EMBODIMENT_FACIAL_SEMANTICS_PRIOR_ART_v0.1.md` and SEED-0025/0026 in the pilot register.


## BML / SAIBA / realiser comparison update (29 November 2026)

The foundational comparison must include BEAT (2001), SAIBA/BML (2006), SmartBody (2008), Greta (2009; current 2025 update) and Elckerlyc. See `docs/BML_SAIBA_AND_BEHAVIOUR_REALISATION_PRIOR_ART_v0.1.md` for the detailed assessment.

| System / standard | Established capability relevant to FAGEN Reborn | Remaining question |
|---|---|---|
| BEAT | Linguistic/contextual nonverbal generation; integration with personality/style/scene constraints | No evidence here of capability-aware cross-rig semantic substitution |
| SAIBA / FML / BML | Explicit intent → behaviour planning → realisation separation; timing, feedback, unsupported-behaviour warnings and extension fallback | Does not define communicative intent-preserving substitution across target rigs |
| SmartBody | BML realisation, scheduling, online retargeting, runtime behaviour transfer | Does transfer use explicit action semantics and target capability constraints? |
| Greta | Modular socio-emotional ECA; 2025 hybrid SAIBA/neural, LLM, turn-management and facial-expression pipeline | Does its lexicon/realiser perform validated semantic substitution for missing target controls? |
| Elckerlyc | Flexible, incrementally modifiable multimodal plans with timing/naturalness constraints | Does not establish cross-embodiment semantic substitution from inspected evidence |

Do not claim novelty for modular ECA architecture, context-aware nonverbal generation, BML scheduling, unsupported-behaviour feedback, generic character retargeting, behaviour transfer, flexible scheduling or LLM integration. Candidate question remains capability-aware alternative realisation with measured preservation of communicative function. The current evidence is insufficient to claim that this has not been done.


### Additional foundational and adaptive-realisation competitors

BodyChat (Cassell & Vilhjálmsson, 1999) already models conversational phenomena separately from communicative behaviours and maps a function to multiple visible signals. EVA (Mlakar et al., 2014; abstract-level evidence only in this pass) describes adapting expressive dimensions and even behaviour composition to agent features, personality and communicative function. AsapRealizer documentation describes face-lexeme bindings to MPEG-4 and morph controls.

These systems mean the project must not claim novelty for:
- representing communicative functions separately from signals;
- mapping a communicative function to a combination of gaze/head/face behaviours;
- varying expressive dimensions or composition according to agent characteristics;
- abstract face lexeme mappings to different facial control systems.

The unresolved question is much narrower: explicit target-rig capability modelling that drives selection among alternative realisations while preserving a specified communicative function, evaluated across heterogeneous rigs. Evidence is insufficient to claim absence. EVA full text, BodyChat implementation details, AsapRealizer code and adjacent-domain literature remain to be reviewed.
