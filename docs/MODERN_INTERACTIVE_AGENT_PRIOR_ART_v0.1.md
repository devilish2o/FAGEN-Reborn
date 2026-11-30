# FAGEN Reborn — Modern Interactive-Agent Prior Art Audit v0.1

**Date:** 30 November 2026  
**Status:** Targeted literature and public-project audit; exploratory, not a completed systematic review.

## Executive finding

The modern literature further weakens the broad FAGEN Reborn proposal. Recent systems already combine conversational semantics, multimodal perception, memory/state, LLM-based planning, real-time or streaming facial behaviour, turn-taking, feedback loops, personality adaptation and temporal coherence.

The following directions are therefore not defensible as standalone novelty claims:
- context-aware nonverbal behaviour generation;
- LLM-guided conversational behaviour planning;
- continuous feedback from interlocutor behaviour;
- hierarchical or chunk-level semantic interpretation of speech;
- multimodal facial behaviour synchronized with speech;
- adaptive facial behaviour using user profiles or inferred readiness;
- cognitive reasoning for context-sensitive head orientation;
- persistent personality-consistent facial/nonverbal expression;
- uncertainty conveyed through nonverbal cues.

This does not prove that no doctoral contribution exists. It means the current integrated-framework concept is not a sufficient novelty statement. A specific unresolved failure mode, a new method, and a rigorous evaluation protocol must be identified before a proposal is revised.

## 1. Closest modern competitors

### 1.1 Greta 2.0 and Greta 2.1

**Sources:** [Greta repository](https://github.com/isir/greta) · [Greta 2.0 paper](https://doi.org/10.1145/3717511.3747082) · [project documentation](https://greta-github.readthedocs.io/).

The public repository README records the June 2025 Greta 2.0 release with:
- SAIBA-based and frame-by-frame neural behaviour generation running in parallel;
- ASR and LLM integration;
- VAP-based turn management;
- VAD-based backchannel generation;
- MODIFF-8 facial expression generation.

The current repository describes Greta 2.1 as combining Sam VAP turn-taking/backchannel behaviours with MODIFF VQ-VAE continuous, context-dependent facial dynamics, integrated through OpenFace features.

**Implication:** a hybrid symbolic/neural architecture for conversational facial behaviour, real-time turn-taking and continuous facial dynamics is already implemented in a public research platform. FAGEN Reborn cannot claim that combination as new.

### 1.2 Social Agent (SIGGRAPH Asia 2025)

**Paper:** Zhang et al., “Social Agent: Mastering Dyadic Nonverbal Behavior Generation via Conversational LLM Agents.” DOI: https://doi.org/10.1145/3757377.3763879. [arXiv](https://arxiv.org/abs/2510.04637) · [project page](https://pku-mocca.github.io/Social-Agent-Page/).

The system uses an LLM-driven Director to reason about conversational phases and social intentions, controls an autoregressive diffusion generator for two-person motion, and periodically observes interlocutor movement to infer intentions and update behaviour in a continuous feedback loop. Its project page describes a Scene Designer and a Dynamic Controller that interpret the current state and choose interactive behaviours.

**Implication:** context-aware LLM planning plus low-level motion synthesis and feedback-driven adaptation are already directly represented. The paper focuses on dyadic full-body interaction, but its architecture is a close competitor to a broad autonomous social-agent proposal.

### 1.3 MindFlow (2026)

**Paper:** Chen et al., “MindFlow: Harmonizing Cognitive Semantics and Acoustic Dynamics for Facial Animation Generation in Dyadic Conversations.” [arXiv](https://arxiv.org/abs/2606.27779) · [project page](https://hejia.ch/MindFlow/). ECCV 2026.

MindFlow uses:
- a semantic Ventral pathway to derive context-aware evolving state from raw audio chunks;
- a streaming Chain-of-State that aggregates historical chunks and states for temporal consistency;
- a Dorsal pathway for high-frequency audio-conditioned facial motion;
- adaptive acoustic selection based on whether the avatar is speaking or listening.

The authors explicitly target the limitations of sentence-level semantic-to-action mapping and loss of prosodic information.

**Implication:** context-sensitive facial behaviour with temporal state, chunk-level semantic interpretation and high-frequency audio synchronisation is already being addressed. These are not safe novelty claims.

### 1.4 SCORE — cognitive reasoning for head rotation (SIGGRAPH Asia 2025)

**Paper:** Hwang et al., “How Does a Virtual Agent Decide Where to Look? Symbolic Cognitive Reasoning for Embodied Head Rotation.” DOI: https://doi.org/10.1145/3757377.3763849. [arXiv](https://arxiv.org/abs/2508.08930).

SCORE derives five motivational drivers from a VR study (N=20), uses VLM/LLM reasoning to plan time-stamped head orientations, stores relevant scene/action context in a bounded Foundational Memory Module, and validates planned actions with a lightweight online model before execution.

**Implication:** context-aware head behaviour, explicit cognitive drivers, an offline deliberative planner, persistent short-horizon state and online validation already exist in a recent system.

### 1.5 GenECA (Interspeech 2025)

**Paper:** Patapati, Tatineni & Srinivasan, “GenECA: A General-Purpose Framework for Real-Time Adaptive Multimodal Embodied Conversational Agents.” [ISCA paper](https://www.isca-archive.org/interspeech_2025/patapati25_interspeech.pdf).

GenECA combines audio/video perception of facial expressions, vocal tone, gaze and posture with dialogue history and LLM dialogue management, then synchronizes speech with gestures and backchannel facial animation in real time.

**Implication:** the general multimodal, context-aware, real-time ECA framework concept is already explicitly claimed and demonstrated.

### 1.6 Echo (SIGGRAPH Asia 2025)

**Paper:** Xue et al., “Echo: Enhancing Conversational Behavior Generation via Hierarchical Semantic Comprehension with Large Language Models.” DOI: https://doi.org/10.1145/3757377.3763998.

Bibliographic and venue records confirm the work. The full paper and implementation have not yet been inspected, so its exact architecture and evaluation remain open.

**Implication:** it is a mandatory close competitor for any proposal based on hierarchical LLM semantic comprehension for conversational behaviour. Do not make a detailed comparison until the paper is inspected.

### 1.7 Virtual Agent for Real-Time Motivational Interviewing

The 2026 report describes a system using Greta 2.0, MODIFF facial behaviour generation adapted to user facial expressions and readiness to change, an LLM dialogue model, a motivational-interviewing dialogue manager with reinforcement learning, and adaptation to different user profiles. The platform is described as open source.

**Implication:** even user-profile-aware dialogue and adaptive facial behaviour in a specific application domain have close contemporary implementations.

## 2. Personality and identity consistency are not open by default

Relevant prior art includes:
- Sonlu, Güdükbay & Durupinar (2021), “A Conversational Agent Framework with Multi-modal Personality Expression,” DOI: https://doi.org/10.1145/3439795. It provides a multimodal personality framework using verbal and nonverbal behaviours.
- “A Joint Personality-Emotion Framework for Personality-Consistent Conversational Agents” (IVA 2025), DOI: https://doi.org/10.1145/3717511.3747070. It explicitly models personality-emotion interaction over time to preserve coherent personality expression.
- “Expressing Personality Through Non-verbal Behaviour in Real-Time Interaction” (2021), DOI: https://doi.org/10.3389/fpsyg.2021.660895. It presents a real-time model for personality through gaze, posture, gesture and facial behaviour.
- “Designing Embodied Interactive Software Agents” (doctoral thesis, 2009) describes moderate global coherence across episodes and interactions, with persistent persona elements in conversation, gesture, facial expression and body language.
- A 2026 master’s thesis, “One soul, many forms,” experimentally studies identity continuity across multiple VR interactions and reports effects on rapport, emotional connectedness and credibility.

**Implication:** persistent behavioural identity, personality-conditioned expression and continuity across episodes have substantial prior art. A proposal must identify a narrower unsolved problem than “consistent avatar personality.”

## 3. Uncertainty signalling is also established

Prior work includes:
- Oh & Stone (2007), “Understanding RUTH: Creating Believable Behaviors for a Virtual Human under Uncertainty,” which models and evaluates nonverbal cues communicating uncertainty.
- Schmidt et al. (UIST 2024), “Natural Expression of a Machine Learning Model's Uncertainty Through Verbal and Non-Verbal Behaviors,” DOI: https://doi.org/10.1145/3654777.3676454. It collects, transfers, annotates and learns nonverbal uncertainty cues for virtual agents.
- Research on situated assistants has used gaze, facial expression and posture to communicate uncertainty and coordinate repair.

**Implication:** uncertainty-aware expression or simply making an avatar show uncertainty is not novel. A specific calibration, safety, robustness or cross-context problem would need to be established.

## 4. Revised status of candidate research directions

| Candidate | Prior-art status after this audit | Decision |
|---|---|---|
| General autonomous digital-human framework | Bevacqua, Greta, GenECA, Social Agent and others | Reject as a novelty claim |
| LLM-guided context-aware behaviour planning | Social Agent, SCORE, GenECA, Greta 2.x | Reject as a novelty claim |
| Streaming semantic facial behaviour | MindFlow, Greta MODIFF, other speech-driven work | Reject as a novelty claim |
| Temporal coherence and interruption | Elckerlyc, EVA, MindFlow, Greta incremental systems | Reject as a standalone claim |
| Persistent behavioural identity/personality | Bevacqua, EVA, RealAct, Sonlu et al., 2025 joint personality-emotion work | Reject as a standalone claim |
| Uncertainty expressed through nonverbal behaviour | RUTH, UIST 2024, other ECA work | Reject as a standalone claim |
| Cross-avatar FACS rigging/retargeting | Zhu & Joslin, TopoRig, OmniFaceRig, NFS and others | Reject as a standalone claim |
| Evaluation of failure under uncertainty, user variation and changing embodiments | Relevant ingredients exist, but exact research gap not established | Investigate only after systematic review |
| Longitudinal identity continuity of nonverbal behaviour across sessions and avatar transformations | Identity continuity and personality prior art exist; specific nonverbal behavioural continuity remains to be compared | Possible narrow hypothesis, not a gap claim |

## 5. Research decision

**Do not update the central doctoral proposal yet.** The current working title and broad architecture are useful as a project vision, but the combined feature list is not a defensible doctoral contribution.

The next step should be a problem-first pivot:
1. Define a specific failure or scientific question in conversational digital-human behaviour.
2. Identify at least three strongest baselines that already address adjacent parts.
3. Establish a measurable outcome not already covered by their evaluations.
4. Confirm an available dataset or a feasible ethics-approved study.
5. Only then define a method and thesis contribution.

A possible direction to investigate—not claim as novel—is the **longitudinal evaluation of nonverbal behavioural identity continuity when an agent's appearance or embodiment changes**, separating:
- identity continuity in the dialogue and interaction policy;
- continuity of observable facial/head behaviour;
- adaptation to immediate conversational context;
- human perception of identity, rapport and behavioural consistency.

This direction is only worth pursuing if a systematic review shows that prior identity-continuity studies do not already evaluate the nonverbal behaviour layer in this specific cross-embodiment setting. The 2026 master’s thesis and earlier global-coherence work are important counterexamples to broad claims.

## 6. Audit limitations

- This is targeted web discovery and selected primary-text review, not a systematic search of ACM DL, IEEE Xplore, Scopus or Web of Science.
- Echo's full paper has not yet been inspected.
- Greta 2.1 has been checked through current public repository documentation, not built or benchmarked.
- MindFlow and Social Agent have been inspected at arXiv full-text level; their code has not been built or benchmarked.
- The Motivational Interviewing implementation's full paper/code audit is outstanding.
- No experiments or human-subject studies have been conducted.
- No final novelty conclusion can be made from these searches alone.

## References

- Saga, T. et al. (2025). “Greta 2.0: Social Interactive Agent system, optimized for neural network integration.” https://doi.org/10.1145/3717511.3747082
- Zhang, Z. et al. (2025). “Social Agent: Mastering Dyadic Nonverbal Behavior Generation via Conversational LLM Agents.” https://doi.org/10.1145/3757377.3763879
- Chen, H. et al. (2026). “MindFlow: Harmonizing Cognitive Semantics and Acoustic Dynamics for Facial Animation Generation in Dyadic Conversations.” https://arxiv.org/abs/2606.27779
- Hwang, J. et al. (2025). “How Does a Virtual Agent Decide Where to Look? Symbolic Cognitive Reasoning for Embodied Head Rotation.” https://doi.org/10.1145/3757377.3763849
- Patapati, S. et al. (2025). “GenECA: A General-Purpose Framework for Real-Time Adaptive Multimodal Embodied Conversational Agents.” https://www.isca-archive.org/interspeech_2025/patapati25_interspeech.pdf
- Xue, H. et al. (2025). “Echo: Enhancing Conversational Behavior Generation via Hierarchical Semantic Comprehension with Large Language Models.” https://doi.org/10.1145/3757377.3763998
- Sonlu, S. et al. (2021). “A Conversational Agent Framework with Multi-modal Personality Expression.” https://doi.org/10.1145/3439795
- “A Joint Personality-Emotion Framework for Personality-Consistent Conversational Agents” (2025). https://doi.org/10.1145/3717511.3747070
- Schmidt, S. et al. (2024). “Natural Expression of a Machine Learning Model's Uncertainty Through Verbal and Non-Verbal Behaviors.” https://doi.org/10.1145/3654777.3676454
- Oh, I. & Stone, M. (2007). “Understanding RUTH: Creating Believable Behaviors for a Virtual Human under Uncertainty.” https://people.cs.rutgers.edu/~mdstone/pubs/hcii07.pdf


### Echo source-code follow-up

The public [Echo-Motion/Echo repository](https://github.com/Echo-Motion/Echo) was located and its README, principal LLM-analysis scripts, prompts and motion-generation integration were inspected selectively.

The code uses the TWH-GENEA2023 conversational motion dataset. Its ChappieLLM component has a conversation-history manager with All, K-N and Ebbinghaus-style modes and persists per-conversation/per-index analysis in pickle state files. The LLM extracts a dialogue summary, global intention, sentence-level local intention, emotion, topic and sentence-level motion triggers. The motion-trigger prompt requests an intensity from 1–10 and a textual reason; the local-intention prompt labels each sentence's intention and whether the speaker is active or passive.

The motion-generation integration imports DiffSHEG/DSG-style diffusion models and uses audio, text and motion features to generate full-body gesture/motion sequences. The public README describes skeleton rendering, not facial-expression output. The inspected scripts are dataset-driven/batch-oriented and call external LLM services; they do not establish a continuously autonomous live conversational avatar.

**Implication:** Echo is a strong source-level competitor for hierarchical semantic analysis of conversational history and its fusion with speech/motion generation. It directly undermines claims around dialogue-level context, global/local intention extraction, motion-trigger prediction and LLM-guided motion synthesis. It is less direct for facial-expression generation, autonomous turn-taking and live agent execution.

**Reproducibility/licensing warning:** the inspected default-branch repository tree did not expose a LICENSE file. Do not assume the code is licensed for reuse or redistribution until the authors clarify its licence. The repository also relies on external datasets, API credentials and separately integrated motion-generation components. No code was built or run in this audit.

### P-GEM full-text limitation check

The full P-GEM paper and an expanded ETH dissertation were located. The paper's evaluation infuses personality and emotion into LLM-generated text, then uses trained classifiers as proxies for perceived traits. It explicitly states that the evaluation did not include human ratings of personality/emotion believability and calls for a user study. It also identifies text-only emotion inference as a limitation and proposes future multimodal signals such as speech and facial cues.

**Implication:** P-GEM is direct prior art for personality-consistent emotion trajectories in LLM dialogue, but it is not evidence of a completed facial/nonverbal personality-control system. Its lack of human-perception validation is an evaluation limitation, not automatically a novelty gap for FAGEN Reborn.


### Greta 2.1 source-level implementation audit

The current public [Greta repository](https://github.com/isir/greta) was inspected at source level, including [RealTimePipeVQ.py](https://github.com/isir/greta/blob/master/bin/Common/Data/MODIFFVQ/RealTimePipeVQ.py), model configuration and repository tree.

The code documents this real-time data flow:
- OpenFace extracts 17 client Action Units (AUs) and Greta forwards them to Python over TCP port 5963.
- A VQ-VAE plus E3 conditional transformer predicts therapist/avatar AUs.
- Predicted AUs are streamed back to Greta over TCP port 5561 and rendered through MODIFF_VQFrame.
- The model uses 18-frame chunks and an eight-chunk context window; optional Wav2Vec2 audio features are supported.
- The checked-in model assets include a 3.86 MB VQ-VAE checkpoint, a 21.5 MB predictor checkpoint and normalization statistics.
- The code's own header says dialog acts are currently a zero placeholder and Mistral integration is pending. Thus the inspected facial pipeline is interlocutor-AU-conditioned (optionally audio-conditioned), not yet evidence of semantic dialogue-act-conditioned facial planning.

The separate Sam VAP integration handles reactive turn-taking/backchannels and maps actions such as head nods, verbal backchannels and turn shifts into FML messages. Its checkpoint weights are not stored in Git and must be requested from the research group.

The repository README states that the master branch is GPL-3.0 and the master-lgpl branch preserves a previous LGPL-3.0 version. The README also documents Java 8, Windows-oriented setup and external speech/rendering dependencies. This is useful reproducibility context, but the project was not built or run.

**Implication:** Greta 2.1 is an even closer competitor than the initial README-only review suggested: it has a working streaming facial response pipeline, explicit temporal chunking and a separate real-time turn-taking module. The observed limitation is the current lack of populated dialog-act conditioning in the checked-in MODIFF VQ-VAE pipeline. Any claimed gap must be specifically about what this missing semantic-conditioning layer adds, and must be compared with MindFlow, Echo, Social Agent and other systems before novelty can be asserted.


## 7. Full-duplex avatar prior-art update

A further audit identifies FacePlex, Moshi-Face, Avatar Forcing, EvolvingAvatar, AV-Flow and BASE as direct full-duplex avatar competitors. VideoFDB, Seamless Interaction and TurnBench provide complementary evaluation datasets/benchmarks. The detailed comparison and resource/licensing assessment are in [Full-Duplex Avatar Prior-Art Audit](FULL_DUPLEX_AVATAR_PRIOR_ART_v0.1.md).

The remaining hypothesis is not a generic autonomous avatar framework. It is cross-embodiment functional equivalence for full-duplex nonverbal behaviour across heterogeneous photorealistic/stylised rigs. This remains unproven and must be systematically searched before proposal revision.


## 8. Additional cross-temporal and continuous-interaction evidence — 30 November 2026

### 8.1 Cross-Temporal Emotion Modeling (CHI 2026)

**Citation:** Zheng et al. (2026), “Toward Natural and Companionable Virtual Agents via Cross-Temporal Emotional Modeling.” CHI 2026. DOI: https://doi.org/10.1145/3772318.3790917. [Microsoft Research publication page](https://www.microsoft.com/en-us/research/publication/toward-natural-and-companionable-virtual-agents-via-cross-temporal-emotional-modeling/).

The paper argues that long-term conversational agents often lack continuity because past interactions do not meaningfully update their emotional state and that state does not shape subsequent behaviour. Its Cross-Temporal Emotion Modeling (CTEM) framework links long-term behavioural history to moment-to-moment expression: past experiences update an evolving state, the state conditions immediate interactions, and user feedback revises both memory and state. It instantiates the method in Auri and reports a 21-day in-the-wild study with improved perceived naturalness, coherence and emotional harmony.

**Scope distinction:** the reported Auri implementation is an instant-messaging companion, not evidence of a 3D facial-animation controller or cross-rig avatar system. It nevertheless closes the broad claim that linking longitudinal interaction history to current expressive/emotional behaviour is itself novel.

### 8.2 Elckerlyc: interruption and live-plan modification are established

**Primary source:** van Welbergen, H. (2011), *Behavior Generation for Interpersonal Coordination with Virtual Humans: On Specifying, Scheduling and Realizing Multimodal Virtual Human Behavior*, University of Twente doctoral dissertation. [Full dissertation](https://ris.utwente.nl/ws/files/6035043/thesis_H_van_Welbergen.pdf).

The dissertation's continuous-interaction requirements specify rapid, fine-grained interruption, changing parameter values during execution, activating pre-planned behaviours, interrupting running/scheduled behaviours, and adjusting timing without violating existing BML constraints. It also describes graceful continuation after interruption, including return-to-rest behaviour.

**Implication:** interruption-aware and temporally constrained realisation cannot be claimed as new. A possible contribution would have to address a different scientific problem—such as preserving the communicative meaning and perceived identity of the revised behaviour after an interruption—not merely support interruption itself.

### 8.3 Social Agent: explicit director and feedback loop

The SIGGRAPH Asia 2025 project description identifies two LLM-agent roles:
- a Scene Designer that establishes initial proxemic conditions before the conversation;
- a Dynamic Controller activated each round to interpret current state and interlocutor intentions and determine interactive behaviour.

The project describes LLM-derived interaction constraints feeding a dyadic motion generator, with a feedback-oriented process for context-aware behaviour. Its target is full-body dyadic motion, not a heterogeneous facial-rig interoperability system.

**Implication:** an LLM director that reasons over conversational context and controls low-level nonverbal generation is established prior art. The remaining distinction cannot be a simple two-level planner/generator architecture.

## 9. Updated candidate research decision

The candidate directions now have the following status:

| Candidate claim | Evidence now directly challenging it | Decision |
|---|---|---|
| Persistent interaction history shapes current expression | Bevacqua (2009), Greta 2.1, CTEM (CHI 2026) | Not novel alone |
| Behaviour remains coherent over long periods | CTEM 21-day study; MindFlow historical state; prior global-coherence work | Not novel alone |
| Ongoing behaviour can be interrupted and revised | Elckerlyc, AsapRealizer, EVA | Not novel alone |
| LLM reasoning selects context-aware social motion | Social Agent, SCORE, Echo, GenECA | Not novel alone |
| Real-time multimodal facial adaptation | Greta 2.1 MODIFF, GenECA, MindFlow and full-duplex systems | Not novel alone |
| Cross-avatar semantic facial transfer | Existing retargeting, rig calibration and automatic FACS rigging systems | Not novel alone |

**No positive novelty claim is established by this audit.** The most defensible next action is not to combine all these features into a larger architecture. It is to identify a concrete failure case where existing systems demonstrably fail, then test whether a new method can solve it.

One candidate failure case worth investigating is **semantic continuity under interruption across heterogeneous facial embodiments**:
- an agent has committed to a communicative action with a specific function;
- new user input, turn-taking evidence or updated interpretation arrives while that action is pending or executing;
- the action must be revised, interrupted or replaced;
- the avatar's rig may lack the original control or have different expressive limits;
- the revised motion must remain temporally feasible and be interpreted by observers as the intended communicative function, without breaking the agent's established behavioural identity.

This is a problem formulation for testing, not a claim that prior art has failed to solve it. It combines known components, so the thesis would need a genuinely new formal model, algorithm or experimentally demonstrated insight—not merely an integration.

## 10. Next mandatory work before proposal revision

1. Inspect Echo's full paper and compare its semantic hierarchy and history representation against MindFlow and Greta 2.1.
2. Inspect the complete CTEM paper and its evaluation measures; determine whether it models observable nonverbal actions or primarily conversational/emotional state.
3. Compare Elckerlyc/Asap interruption semantics against the proposed interruption failure case.
4. Search scholarly databases for interruption-aware facial animation, communicative-function preservation after interruption, and cross-embodiment semantic equivalence.
5. Build a small failure-case taxonomy and map each case to the strongest baseline and an evaluation measure.
6. Do not revise the central doctoral proposal or announce a research gap until this evidence matrix is complete.

### Evidence limitations

This update is targeted primary-source/project-page discovery. It is not a Scopus, Web of Science, ACM DL or IEEE Xplore systematic search. The CTEM paper was assessed from its official research page and DOI metadata; its complete experimental protocol and supplementary materials have not yet been audited. The Elckerlyc dissertation was inspected at full-text level for continuous-interaction requirements. No code was built or executed and no experiments were performed.


## Cross-embodiment facial motion prior art

ROSE (arXiv:2611.20950) learns an identity-independent shared facial-motion latent space across human, digital-human and robot observations, maps text/audio to motion and converts it to constrained robot actuation. Pose-Based Facial Animation Retargeting (2026) transfers FACS-pose weights from source rigs to target rigs with minimal target data. Blanco i Ribera et al. (2017) already preserve semantic facial-expression meaning when retargeting from real actors to stylised characters. Nyatsanga et al. (2025) empirically study how body/avatar retargeting affects functional and social communication.

The possible remaining question is now narrowly about full-duplex conversational facial function, timing and perceived identity across heterogeneous photorealistic/stylised rigs. It is an unproven intersection hypothesis, not a novelty claim.


## 11. Direct interruption and facial-reaction prior art — 30 November 2026

This search materially weakens the proposed “semantic continuity under interruption” hypothesis.

### 11.1 Cafaro, Ravenet & Pelachaud — nonverbal reactions to conversational interruptions

**Citation:** Cafaro, A., Ravenet, B. & Pelachaud, C. (2019). “Exploiting evolutionary algorithms to model nonverbal reactions to conversational interruptions in user-agent interactions.” *IEEE Transactions on Affective Computing*. [Full paper PDF](https://www.angelocafaro.info/files/papers/journals/TAFFC19_Cafaro_etal_EvolutionaryAlgorithmsInterruptions.pdf).

The full paper was inspected. It directly studies how an ECA should react nonverbally when a user interrupts it, including:
- a taxonomy distinguishing cooperative and disruptive interruptions;
- detection and annotation of user interruptions, with a distinction between backchannels and attempts to take the floor;
- a model of multimodal nonverbal reactions expressing interpersonal friendliness or hostility;
- a 16-gene representation of reactions including facial, eye, head and upper-body behaviours;
- facial controls including smile and eyebrow raising, each with intensity and duration;
- FML/BML descriptions rendered by the VIB/Greta platform;
- an interactive evolutionary user study in which participants selected and rated interruption reactions.

The study recruited 180 participants; 60 completed the process and selected a final solution. The resulting data included 60 usable genomes (26 friendly and 34 hostile). Example friendly reactions included longer smiles and raised eyebrows; hostile reactions included shorter, lower-intensity smiles and shorter gesture retraction.

**Important limitations of the demonstrated study:** it focused on a constrained “halt” reaction and the friendly/hostile dimension; the authors identify additional interruption types and dominance/submission as future work. It did not demonstrate cross-rig facial realisation or general semantic-equivalence preservation across different avatar embodiments.

**Implication:** facial and multimodal nonverbal reaction planning for conversational interruptions is established prior art. A claim about an agent preserving social meaning while reacting facially to interruptions is not new in general.

### 11.2 Kim et al. — gesture-phase interruption recovery in conversational agents

**Citation:** Kim, S., Chang, M., Kim, Y. & Lee, J. (2024). “Body Gesture Generation for Multimodal Conversational Agents.” SIGGRAPH Asia 2024 Conference Papers, Article 88, 1–11. DOI: https://doi.org/10.1145/3680528.3687648. [Publisher full text](https://doi.org/10.1145/3680528.3687648).

The publisher full text was available through search indexing and was inspected. The system combines:
- an LLM that emits conditional and triggering directives;
- audio- and beat-conditioned co-speech gesture generation;
- gesture phases (rest, stroke, hold and retraction);
- motion matching and inertialization;
- retraction-phase transitions to release a gesture smoothly after sudden user interruption;
- restoration of the prior conditional state after the triggered gesture finishes.

The authors manually annotate gesture phases. Their ablation compares phase-aware transition strategies with vanilla motion matching and a version without phase-based transitions. The reported implementation is focused on body gestures, not facial action-unit generation or cross-rig facial semantics.

**Implication:** LLM directives, context-aware conversational body gesture generation, phase-aware interruption recovery and preserving the communicative stroke/hold portion of a gesture are established. The remaining distinction cannot be generic phase-aware interruption handling.

### 11.3 Reidsma et al. — continuous interaction while the agent is speaking

**Citation:** Reidsma, D. et al. (2011). “Continuous interaction with a virtual human.” *Journal on Multimodal User Interfaces*, 4, 97–118. DOI: https://doi.org/10.1007/s12193-011-0060-x. [Publisher full text](https://link.springer.com/article/10.1007/s12193-011-0060-x).

The paper describes a virtual human that attends to its interaction partner while speaking and modifies its communicative behaviour on the fly based on observed partner behaviour. It reports scheduling and interrupting multimodal behaviour, automatic classification of listener responses, generation of response-eliciting behaviour, and strategies for reacting to listener responses, with two user studies.

**Implication:** continuous adaptation while speaking, listener-response recognition and interruption-aware multimodal scheduling are established well before current LLM agents.

### 11.4 Crook et al. — social-dialogue barge-in

**Citation:** Crook, N. et al. (2010). “Handling User Interruptions in an Embodied Conversational Agent.” AAMAS 2010. [Full paper PDF](https://www.csc.kth.se/~jboye/publications/aamas2010_interruptions.pdf).

The paper describes barge-in detection and management in a social conversational agent that produces long, affectively motivated utterances. It combines acoustic analysis, turn-taking, dialogue acts, sentiment analysis and emotional appraisal to decide how to respond when a user interrupts.

**Implication:** affect-aware interruption management in social ECAs is established prior art; it is not a new contribution to add barge-in detection to a conversational avatar.

## 12. Revised candidate decision after interruption literature

| Candidate | Direct prior art | Remaining unverified distinction |
|---|---|---|
| Facial reaction to interruption | Cafaro et al. (2019), Bevacqua (2009), Reidsma et al. (2011) | Cross-rig functional preservation for a facial action whose original control is unavailable |
| Gesture phase-aware recovery | Kim et al. (2024), Elckerlyc, AsapRealizer | Facial-specific semantic continuity across heterogeneous rigs, if not already covered elsewhere |
| LLM-driven interruption response | Kim et al. (2024), Social Agent, Greta, GenECA | A measurable failure not already addressed by their semantic planning |
| Continuous adaptation while speaking | Reidsma et al. (2011), Greta 2.x and full-duplex systems | Specific, validated cross-embodiment behaviour continuity under concurrent speaking/listening |
| Friendly/hostile or social-attitude signalling after interruption | Cafaro et al. (2019) | More general communicative-function semantics, but the novelty and feasibility must be established |

The intersection of facial-specific communicative-function preservation, real-time interruption, and heterogeneous facial rigs remains a possible research question. This search does **not** establish that it is a gap. Cafaro et al. already evaluate facial reactions to interruption, while earlier systems already support alternative facial controls and cross-embodiment mapping. A complete search must establish whether those strands have already been combined.

**Updated position:** the proposed interruption-based pivot is not ready for a doctoral proposal. Do not frame it as novel. Continue with systematic searches and direct implementation comparison, and be prepared to reject it if the intersection is already covered or too narrow for a PhD.

## References added

- Cafaro, A., Ravenet, B. & Pelachaud, C. (2019). “Exploiting evolutionary algorithms to model nonverbal reactions to conversational interruptions in user-agent interactions.” *IEEE Transactions on Affective Computing*. https://www.angelocafaro.info/files/papers/journals/TAFFC19_Cafaro_etal_EvolutionaryAlgorithmsInterruptions.pdf
- Kim, S., Chang, M., Kim, Y. & Lee, J. (2024). “Body Gesture Generation for Multimodal Conversational Agents.” SIGGRAPH Asia 2024. https://doi.org/10.1145/3680528.3687648
- Reidsma, D. et al. (2011). “Continuous interaction with a virtual human.” https://doi.org/10.1007/s12193-011-0060-x
- Crook, N. et al. (2010). “Handling User Interruptions in an Embodied Conversational Agent.” AAMAS 2010. https://www.csc.kth.se/~jboye/publications/aamas2010_interruptions.pdf


## 13. ROSE (16 November 2026): direct cross-embodiment facial-motion prior art

**Citation:** Fu, Y., Cao, M., Zhou, Y., Lin, F., Hansen, M. F. & Cao, G. (2026). “ROSE: A Shared Cross-Embodiment Facial-Motion Latent Space for Humanoid Robot Expression.” arXiv:2611.20950, submitted 16 November 2026. [arXiv record](https://arxiv.org/abs/2611.20950) · [full HTML paper](https://arxiv.org/html/2611.20950v1).

The full preprint was inspected. ROSE is a particularly important counterexample to the remaining cross-embodiment hypothesis. It:
- learns an identity-independent shared facial-motion latent space from human, digital-human and face-robot observations;
- factorises identity and motion;
- uses text, audio or combined text/audio conditioning to generate motion-latent trajectories;
- maps generated latents directly to constrained robot actuator commands, using calibration, joint limits and rate limits;
- demonstrates physical execution on a 34-actuator biomimetic robot face;
- evaluates cross-identity motion transfer, text/audio-conditioned expression, lip synchronisation, robot execution and human ratings of realism, emotional resonance and lip-sync.

The training data described in the paper include 32,021 clips for representation learning, 24,021 clips for conditional generation and 129,431 synchronized robot image/actuator frames for actuator mapping. The paper reports cross-identity tests on unseen HDTF identities and physical robot tests.

**What this closes:** a broad claim that a shared executable facial-motion representation across humans, digital humans and robots is missing; cross-embodiment latent facial-motion learning; text/audio-driven motion in that shared space; and direct mapping to a robot's constrained actuation.

**What remains distinct in the inspected paper:** ROSE is a facial-motion representation/generation and robot-control framework. Its text conditioning includes descriptions such as smiles, brow raises, surprise, skepticism, gaze and head pose, but the inspected experiments do not establish an autonomous conversational dialogue-state planner, a formal communicative-function ontology, or preservation of a specific interactional function when a planned facial action is interrupted and replaced. Its human evaluation rates realism, emotional resonance and lip-sync, not the observer's interpretation of dialogue-specific communicative functions after interruption.

**Implication:** even the proposed cross-embodiment facial-function-preservation direction must now be formulated more carefully. It cannot claim a shared facial-motion space, identity-independent cross-embodiment representation, multimodal text/audio conditioning, or direct constrained execution as new. The only possible remaining distinction would be a conversational planning/evaluation problem layered over such representations, and even that requires systematic comparison with ROSE and the full set of modern ECA systems.

### 13.1 Important evaluation caveat

ROSE's cross-identity and cross-embodiment results are important, but do not by themselves establish that a particular communicative function (e.g. acknowledgement, repair initiation, turn yielding, disagreement) is interpreted equivalently by human observers across the different embodiments. Its user study reports realism, emotional resonance and lip-synchronization ratings on robot clips. That leaves a potential measurement question, not proof of a research gap. Existing work on semantic retargeting and interruption reactions remains relevant.

## 14. Updated research decision after ROSE

The following are now closed as standalone novelty claims:
- a shared facial-motion latent space across human, digital-human and robot embodiments;
- identity-independent facial-motion transfer across embodiments;
- text/audio-conditioned facial-motion generation in a shared representation;
- mapping a shared facial-motion representation to constrained robot actuation;
- generic cross-embodiment facial-motion generation and execution.

The candidate intersection is now narrower still:

> Can a conversational agent maintain and recover a specified interactional communicative function when a facial behaviour is interrupted or must be replaced, while the available facial controls differ across embodiments, and can the preservation of that function be measured perceptually?

This question is **not established as novel**. Cafaro et al. (2019) already study facial/nonverbal interruption reactions; ROSE already addresses shared cross-embodiment facial motion and human evaluation; Bevacqua (2009) already plans communicative-function-driven alternatives and maps across Greta/AIBO. The remaining question would need to demonstrate a specific capability or evaluation absent from all these systems, not merely combine their components.

A more fundamental conclusion is possible: this intersection may be too narrow to support the intended breadth of a PhD, while a broader system proposal is already crowded with prior art. Do not force the project to retain its original architecture if the systematic review shows no defensible research problem.

## 15. Immediate research action

Before proposing any new central thesis question:
1. Inspect ROSE's supplementary materials, code/data availability and licensing, if released.
2. Compare ROSE's text conditioning and human evaluation with communicative-function taxonomies and Cafaro's interruption-reaction study.
3. Search scholarly databases for function-level semantic evaluation across facial embodiments, including robot faces, stylised avatars and photorealistic digital humans.
4. Determine whether a measurable research question exists beyond a benchmark or integration exercise.
5. If no sufficiently deep gap survives, pivot to a different AI research problem where the 2002 FAGen work is historical motivation rather than an imposed technical constraint.

**No positive novelty claim is established.** ROSE is an arXiv preprint, not yet a peer-reviewed publication in the inspected record. This assessment is based on its full arXiv HTML text; code execution and independent reproduction were not performed.


## Earlier full-duplex head-generation prior art

INFP (CVPR 2025) already takes dual-track dyadic audio and a portrait image, dynamically switches a generated head between speaking and listening, and introduces the DyConv dataset. It does not use partner visual input or general heterogeneous-rig adapters, but full-duplex speaker/listener head generation is not a 2026 invention.

EvolvingAvatar's test-time adaptation must be described precisely: the model updates conversation-local fast weights using recorded audiovisual context. The paper's experiments do not establish a live user-facing feedback loop in which people respond to generated avatar motion; the authors identify live interaction as future work.


## Additional direct dyadic and retargeting competitors

- DIM (ECCV 2024) jointly models speaker/listener motion with masked/contrastive dyadic pretraining and generates 3D listener facial motion.
- DiTaiListener (ICCV 2025) generates high-fidelity listener videos from speaker audio and facial motion, with causal temporal conditioning, long-form transition refinement and human evaluation.
- STEER (2026) combines partner-aware speaking/listening motion, explicit gaze/head/emotion controls, a causal generator and a learned FLAME-to-Gaussian-avatar bridge at 25 fps.
- MagicPose (ICML 2024) retargets human poses and facial expressions while preserving identity.

STEER is the closest competitor to the remaining candidate. The only possible distinction is generalization beyond its demonstrated photorealistic Gaussian-avatar prior to heterogeneous/stylized rigs with validated preservation of communicative function and identity. This remains unproven.


## Additional direct competitor: ProAct (SIGGRAPH Asia 2026)

**Citation:** Zhang, Z., Kang, Z., Zhao, R., Feng, Y., Jiang, B., Ji, H. & Liu, L. (2026). “ProAct: Harnessing Streaming Motion Generation and Agentic Reasoning for Real-Time Embodied Social Interaction.” *ACM Transactions on Graphics*, 45(6), Article 241; SIGGRAPH Asia 2026 Journal Track. DOI: https://doi.org/10.1145/3842576. [Project page](https://proactrobot.github.io/) · [arXiv:2602.14048](https://arxiv.org/abs/2602.14048) · [official code](https://github.com/ProActRobot/ProAct-Official).

The official project page and public repository were inspected. ProAct directly combines:
- a low-latency Behavioral System for streaming verbal and nonverbal interaction;
- a slower Cognitive System for long-horizon social reasoning and proactive intentions;
- a context encoder that compresses accumulated dialogue/visual history into bounded memory;
- a Behavior Planner that assesses motivation and chooses proactive action or restraint;
- a streaming flow-matching motion generator conditioned on semantic intentions through a disentangled ControlNet branch;
- asynchronous intention injection, allowing reactive and proactive gestures to transition within a continuous motion stream;
- dyadic audio-conditioned generation of speaker gestures and listener behaviours;
- physical humanoid deployment and ProActBench for proactive trigger detection and restraint.

The official repository states that it includes real-time interaction and streaming motion inference on a Unitree G1, pretrained motion models, processed motion datasets, data preparation/training and motion-retargeting tools, and ProActBench evaluation scripts. The source-code repository is MIT-licensed; model, dataset, figure and third-party component terms are separate and must be checked individually.

**What this closes:** a broad dual-timescale architecture combining persistent context, long-horizon social reasoning, proactive behaviour planning and continuous low-latency nonverbal motion generation is already implemented and evaluated. This is a very close competitor to the proposed autonomous-agent architecture.

**Scope distinction:** ProAct's inspected project description and code focus on humanoid body motion, locomotion and gesture generation, not a dedicated facial-expression planner or heterogeneous facial-rig semantics. It does not, on the evidence inspected, demonstrate function-level facial-expression equivalence across photorealistic and stylised avatar rigs.

**Implication:** FAGEN Reborn cannot claim a dual-system cognitive/behavioural architecture, proactive context reasoning, bounded memory, asynchronous semantic intention injection or continuous nonverbal motion as novel. Any remaining question must be facial-specific and experimentally distinct from ProAct, ROSE, Greta, Bevacqua and the interruption studies. Merely adding a facial output channel to ProAct's architecture would not automatically constitute a doctoral contribution.

**Reproducibility boundary:** The official source repository is public and MIT-licensed, but pretrained model assets, processed data and third-party dependencies have their own terms. No installation, build, inference run, model download or benchmark reproduction was performed. The physical deployment uses a Unitree G1; compute requirements and hardware assumptions must be extracted before treating it as a feasible baseline on personal hardware.

**Decision:** keep the doctoral proposal unchanged. The project may need a different central research problem rather than a more elaborate integration of existing systems.


## Additional direct competitors

DIM (ECCV 2024) jointly models speaker/listener motion and generates 3D listener facial motion. DiTaiListener (ICCV 2025) generates high-fidelity partner-conditioned listener video with long-form temporal refinement and human evaluation. MagicPose (ICML 2024) performs identity-aware facial-expression retargeting. STEER (2026) combines partner-aware speaking/listening motion, explicit gaze/head/emotion controls, causal generation and a learned FLAME-to-Gaussian-avatar bridge at 25 fps. STEER is the closest current competitor; the remaining possible distinction is arbitrary heterogeneous/stylized rig generalization with validated communicative-function and identity preservation, not yet a proven gap.


## 18. Full-text audit: STEER, ROSE, facial semantic retargeting

### 18.1 STEER — strongest conversational facial-behaviour competitor

**Primary source:** Teotia et al., *STEER: Steerable Dyadic Head Avatars* (2026), full paper PDF: https://kartik-teotia.github.io/STEER/assets/paper/STEER_arxiv.pdf. Project and code: https://kartik-teotia.github.io/STEER/ and https://github.com/Kartik-Teotia/STEER.

Full-text sections inspected: system overview, method, experiments, live deployment, limitations and future work.

**Established capabilities**
- Conditions target generation on partner audio, partner motion and target audio.
- Provides explicit semantic controls: gaze (contact/avert), head rhythm (still/nod/shake/tilt) and seven emotion classes.
- Builds pseudo-labels from dyadic video using tracking and annotation.
- Uses a causal flow-matching transformer for partner-aware target motion.
- Connects 61-D FLAME motion to a Universal Gaussian Head-Avatar Prior through a learned translator.
- Reports 10,555 filtered clips: 9,790 training and 765 held out.
- Reports a live interactive pipeline at 25 fps on one NVIDIA RTX 5090.
- Offers identity swap, view control and semantic control overrides.

**Authors' explicit limitations**
- The semantic control axes are discrete and do not cover the continuous space of human expressive variation.
- The full avatar pipeline depends on a high-end GPU.
- In live mode, tokens are committed before future context arrives, potentially causing high-frequency head motion absent offline.
- Desired semantic controls are supplied externally; the authors explicitly identify a higher-level planner driven by conversational content, dialogue state, partner cues or user intent as future work.
- The training uses a single corpus, with demographic coverage and annotation/tracking biases.
- Subject-specific behaviour is captured only over short windows; online personalization is future work.
- Full-body coupling is future work.

**Research implication:** STEER already implements partner-aware dyadic generation, semantic gaze/head/emotion controls, causal temporal modelling, a photorealistic avatar bridge and live interaction. A proposed planner that simply supplies STEER-like controls would be an integration, not a demonstrated scientific contribution. Possible open problems include robust continuous semantic control, causal late-context correction, long-horizon personalization and generalization beyond one corpus, but each requires comparison with other systems and a precise measurable hypothesis.

### 18.2 ROSE — shared cross-embodiment facial representation

**Primary source:** Fu et al., *ROSE: A Shared Cross-Embodiment Facial-Motion Latent Space for Humanoid Robot Expression* (arXiv:2611.20950, 16 November 2026). https://arxiv.org/abs/2611.20950

Full arXiv HTML text inspected, including architecture and evaluation.

**Established capabilities**
- ROSE-VAE learns an identity-independent shared facial-motion latent across human, digital-human and robot observations.
- ROSE-Flow generates motion trajectories conditioned on text, audio or both.
- ROSE-ACT maps shared latents directly to constrained robot actuator commands, avoiding intermediate video reconstruction.
- The physical face uses 34 tendon-sheath actuators in a 19.5 cm biomimetic head.
- Training data include 32,021 clips across human, digital-human and robot observations; ROSE-Act uses 129,431 synchronized robot image/actuator frames.
- Evaluations include cross-identity motion representation, video quality, expression/pose distributions, lip synchronisation, robot landmark error, frame rate and a user-satisfaction question.

**Research implication:** a shared human/digital-human/robot facial-motion latent and direct constrained actuator execution are already proposed. Generic cross-embodiment facial latent representation is therefore not novel. ROSE is a very recent preprint; its peer-review status, full reproducibility, code/data access, licences and the exact extent of semantic communicative-function supervision still need verification. Its reported experiments do not, by themselves, establish equivalence of conversational functions across heterogeneous stylised 3D avatar rigs.

### 18.3 Zhu & Joslin (2024) — important direct counterexample to stylized/nonhuman retargeting

**Primary source:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11653099/ ; DOI 10.1002/cav.70001.

Full text inspected, including limitations.

**Established capabilities**
- Converts marker-based motion capture into FACS action units and intensities.
- Automatically parameterizes target faces with an anatomy-inspired transferable muscle rig.
- Reports semantically accurate and visually plausible retargeting to human, human-like and nonhuman characters.
- Provides blendshape-free quantitative evaluation.

**Explicit limitations reported by the authors**
- Marker-based capture does not yet provide enough information for actions such as cheek puff and lip suck.
- Patch-specific scalars for different facial structures are assigned manually; automatic optimization is future work.
- The muscle rig normalizes target faces to the template topology. Highly stylized or animal-like faces may be difficult to normalize and parameterize.
- The authors identify optimization using geometric warping as possible future refinement.

**Research implication:** it is incorrect to claim that semantic facial retargeting to nonhuman or stylized characters is absent. A narrower candidate may concern automated, robust calibration/parameterization for highly heterogeneous or stylized rigs without topology normalization and manual patch scalars, with explicit measurement of semantic accuracy. This remains a candidate, not a confirmed gap.

### 18.4 Omens et al. (2026) — facial rig semantic calibration

**Primary source:** Omens, Thurman, Yu & Fedkiw, *Improving Facial Rig Semantics for Tracking and Retargeting*, *Computer Graphics Forum* (first published 15 April 2026), DOI 10.1111/cgf.70417. https://face-calibration.github.io/

Full publisher abstract and project description inspected.

The method calibrates rigs using a designed set of Simon-Says expressions and regularizers, then fine-tunes the tracker so its controls become more semantically meaningful. It uses the same rig framework for tracking and animation, including different capture conditions, trackers and rig frameworks. This is close prior art for rig calibration and semantic control quality.

**Research implication:** automated rig calibration and semantic-control improvement are not novel by themselves. A possible remaining question would need to address a demonstrably different setting, such as topology-agnostic capability inference or conversational-function preservation on rigs that do not share a common control framework. The paper's use of a common rig framework is a scope boundary, not proof that such a gap is open.

## 19. Revised competitor comparison and gap status

| Research dimension | Closest prior art | Status for FAGEN Reborn |
|---|---|---|
| Autonomous multimodal behaviour planning | Bevacqua; SAIBA/BML; ProAct | Established; not a novelty claim |
| Persistent context and proactive dual-timescale reasoning | ProAct; CTEM | Established; not a novelty claim |
| Dyadic speaker/listener facial behaviour | DIM; DiTaiListener; STEER | Established |
| Explicit gaze, head rhythm and emotion control | STEER | Established |
| Shared human/digital-human/robot facial latent | ROSE | Established as a recent preprint |
| Facial semantic transfer to nonhuman characters | Zhu & Joslin | Established |
| Rig semantic calibration | Omens et al. | Established |
| Identity-aware expression retargeting | MagicPose | Established in 2D |
| Cross-rig semantic equivalence under arbitrary rig topology, controls and constraints | No conclusive absence established | Open question; search required |
| Automated discovery of facial rig capabilities without shared topology or manual calibration | Zhu & Joslin and Omens are close | Open question; search required |
| Human-validated preservation of conversational function across heterogeneous rigs and interaction contexts | Bevacqua, ROSE and STEER are partial/adjacent | Open question; search required |

**Important distinction:** a paper's limitations section identifies its authors' scope, not a research gap by itself. An open question becomes a defensible doctoral contribution only after a reproducible search shows that no equivalent solution exists and a feasible experiment can falsify the proposed hypothesis.

## 20. Interim research direction — do not freeze

The most promising problem family is now **robust semantic facial control across heterogeneous character rigs**, not a new autonomous-agent architecture.

A testable candidate formulation:

> How can conversationally meaningful facial behaviours be represented and realised across heterogeneous 3D character rigs with different topology, control spaces and expressive capabilities, while preserving perceptual communicative intent and character identity?

Possible research questions:
1. Can a rig's effective facial capabilities be inferred or calibrated from controlled probes without requiring a shared topology, hand-authored per-rig semantic map or extensive manual rigging?
2. Can a semantic behaviour be realised as a feasible, temporally coherent control sequence on rigs with different and incomplete control sets?
3. Can human observers reliably identify the intended conversational function across realistic and stylised embodiments, including when the target rig cannot reproduce the source expression literally?
4. How do automatic calibration, semantic fidelity, identity preservation, naturalness, latency and authoring effort trade off against manual mappings and existing retargeting baselines?

This candidate must be stress-tested against further prior art in facial rig auto-rigging, FACS/AU transfer, topology-agnostic deformation, differentiable rig calibration, facial action unit retargeting, expressive nonhuman character animation, and human-robot facial expression mapping. No novelty claim is approved at this stage.


## 21. TopoRig (2026) — direct prior art that closes topology-agnostic rigging as a broad gap

**Primary source:** Fleet, A., Mehraban, S., Adeli, V., Clifford, C. & Taati, B. (2026). *TopoRig: Topology-Agnostic Facial Rigging via Multi-Source Supervision*. arXiv:2609.15746. https://arxiv.org/abs/2609.15746 · [Project page/code/dataset](https://andrewjmfleet.github.io/TopoRig/).

Full arXiv text inspected, including related work, method, experiments, discussion and limitations.

**Established capabilities**
- Predicts FACS-conditioned per-vertex deformations directly on the input mesh, preserving vertex count, connectivity and UV parameterization; it does not require a fixed canonical topology, vertex ordering or cross-mesh correspondence.
- Uses local surface geometry, landmark-relative semantic features, global facial shape and requested AU controls.
- Combines common-topology ICT FaceKit targets, topology-diverse transferred Pixal3D targets and targeted image-based supervision.
- Reports 3,496 generated identities and 45 non-gaze controls from the 53-control ICT FaceKit vocabulary.
- Evaluates on held-out identities and unseen mesh topologies; qualitative examples include stylized in-the-wild characters.
- Explicitly compares with NFR, NFS, RigAnyFace and AU-BlendNet, and discusses OmniFaceRig.

**Important limitations stated by the authors**
- Transferred Pixal3D targets are not independent artist-authored ground truth; quantitative results measure agreement with the transferred canonical expression space, not perceptual rig quality alone.
- Stylized in-the-wild examples are qualitative only and are not quantitatively evaluated against artist-authored rigs.
- Training and quantitative evaluation activate individual AU controls; compound expressions are not systematically supervised or evaluated.
- Image-guided refinement currently targets eight eye-region controls.
- The authors identify compound controls, difficult facial regions, artist-authored rigs and perceptual judgments as future evaluation needs.

**Research implication:** topology-agnostic FACS-conditioned facial rigging is now directly established prior art. Do not claim this as the gap. The more precise possible issue is whether AU-conditioned deformation models can preserve *interaction-level communicative functions* under temporal constraints, control conflicts, missing capabilities and context-dependent alternatives, with human validation. This is not solved merely by TopoRig's geometric AU control; however, its presence narrows the problem and requires comparison with conversational behaviour systems and human-robot expression research. The lack of compound-AU/perceptual evaluation is an author-stated limitation, not proof that no one else has addressed it.

## 22. Further prior art on stylized retargeting and range-of-motion alignment

### 22.1 Choi et al. (2024/2025 issue), local-patch facial retargeting

**Primary source:** Choi, Y. et al., *Deep-Learning-Based Facial Retargeting Using Local Patches*, *Computer Graphics Forum* 44(1), e15263. First published 25 October 2024. DOI: 10.1111/cgf.15263. https://onlinelibrary.wiley.com/doi/full/10.1111/cgf.15263

Full article and limitations inspected.

The method uses automatic local-patch extraction, patch reenactment and weight estimation to transfer source-video expressions to stylized target 3D characters with large facial-proportion differences. It explicitly aims to preserve semantic expression meaning while exploiting the target's range of motion. It also supports character-to-character transfer through rendered source animation and does not require identical source/target mesh structures.

**Limitations:** human-like exaggerated faces are in scope, but unique nonhuman anatomy (e.g. trunks or antennae) is difficult; sufficient target range-of-motion data is required; fine details can only transfer if the target rig supports them; complete eye closure and yaw/pitch transfer have reported issues; target-specific training is used; the user must select target vertices for landmarks; head-pose variation is not handled. The authors identify automatic landmark selection, optimal local-patch selection based on target ROM, and multi-performer generalization as future work.

**Implication:** stylized-character semantic retargeting, mesh-agnostic local patches and target ROM exploitation are established. The remaining question cannot simply be “how to preserve expression semantics on stylized faces.”

### 22.2 Blanco i Ribera et al. (2017), automatic range-of-motion alignment

**Primary source:** *Facial Retargeting with Automatic Range of Motion Alignment*, ACM TOG 36(4), Article 154. DOI: 10.1145/3072959.3073674. https://doi.org/10.1145/3072959.3073674

Publisher record inspected. The method automatically retargets facial animation to stylized characters by aligning source and target blendshape motion spaces using manifold alignment and sparse correspondences. It is foundational prior art for preserving expression semantics while accounting for different character ranges of motion.

**Implication:** target ROM alignment is not a new contribution. New work would need to address a different formal problem, such as online conversational-function feasibility and temporal fallback under dynamic interaction, and must compare directly with this method.

## 23. Revised decision after TopoRig

Reject the following as standalone novelty claims:
- topology-agnostic facial rigging;
- automatic FACS-conditioned facial deformation on unseen mesh topology;
- semantic retargeting to stylized/nonhuman faces;
- local-patch expression transfer;
- target range-of-motion alignment;
- generic semantic rig calibration.

The only remaining candidate research question is more interaction-centric:

> During live interaction, how can an embodied agent preserve a target communicative function when a requested facial action is unavailable, incompatible, saturated or temporally unsafe on the current character rig, while choosing a perceptually acceptable alternative and maintaining temporal coherence?

This question is deliberately provisional. Bevacqua already selects alternative multimodal signals; STEER and other dyadic systems model partner-aware motion; TopoRig covers individual AU controls; ROSE maps to robot actuators; robotics planning has capability models. The novelty, if any, would need to lie in a rigorously defined facial-specific feasibility/utility model, online detection of facial control limitations, constrained alternative selection, and perceptual validation of communicative-function preservation under dynamic interaction. Search Q23–Q27 and additional interaction/fallback queries before treating this as a viable PhD topic.


## 24. Schwarz et al. (2026) — automated human-to-robot facial transfer with constrained actuators and human evaluation

**Primary source:** Schwarz, P. S., Spanknebel, S., Immel, D., Hurlemann, R., Hein, A. & Hellmers, S. (2026). “Automated capture and transfer of human facial expressions to humanoid robots for realistic patient simulation.” *Frontiers in Robotics and AI*, 13, 1798227. Published 24 March 2026. DOI: https://doi.org/10.3389/frobt.2026.1798227. https://www.frontiersin.org/journals/robotics-and-ai/articles/10.3389/frobt.2026.1798227/full

Full article inspected.

**Established capabilities**
- Uses MediaPipe FaceMesh and 52 blendshape coefficients to capture human expressions.
- Maps a subset of blendshape values to the 13 controllable facial actuators of an Ameca humanoid robot.
- Uses a simulation-in-the-loop iterative optimization to account for mechanical and representational constraints.
- Evaluates the result on both a virtual avatar and physical robot.
- Conducts a human study with 40 participants, comparing human faces, virtual avatars and a humanoid robot for seven basic emotions; tests static and dynamic stimuli, with and without speech, and evaluates realism/uncanny-valley responses.
- Reports that dynamic expressions accompanied by speech significantly improve recognition; subtle emotions such as anger and disgust are poorly recognized on the limited-actuation robot.

**Research implication:** automated capture-to-avatar/robot transfer, constrained actuator mapping, iterative optimization and human evaluation of expression recognition are already demonstrated. The paper focuses on seven basic emotions and a particular robot/avatar setup, not online selection among alternative conversational functions in a dyadic agent. This narrows but does not establish the remaining gap. A new thesis cannot claim the general chain “capture human expression → map to constrained robot → perceptual evaluation” as novel.

## 25. Further interpretation of the remaining candidate

The candidate problem is now not generic rigging, retargeting, expression transfer or actuator mapping. Those are established. The remaining possible question is whether an interactive agent can preserve a *dialogue-level communicative function* when its current face cannot perform the requested action, by choosing a different feasible facial realisation or a contextually appropriate alternative signal, while respecting ongoing actions and temporal constraints.

This has substantial prior-art pressure:
- Bevacqua (2009) already selects alternative multimodal signals and resolves same-modality conflicts.
- The 2022 feedback review explicitly describes selecting a non-facial feedback signal when the face is occupied by a higher-priority behaviour.
- Schwarz et al. (2026) map expressions to constrained robot actuators and validate emotion recognition.
- ROSE maps shared facial motion to constrained robot actuators.
- STEER models dyadic conversational head behaviour with explicit controls.
- ProAct and other systems establish proactive/continuous embodied behaviour planning.

A viable contribution, if one exists, would need to show something materially beyond these: a facial-specific, online capability/feasibility model linked to dialogue-function preservation, with dynamic arbitration between facial alternatives and cross-modal fallback, evaluated in real interaction rather than static emotion classification. The exact distinction must be found in full-text comparison and formal searches; it is not yet a novelty claim.
