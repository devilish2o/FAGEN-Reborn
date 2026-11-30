# FAGEN Reborn — Competitor Implementation Audit v0.1

**Date:** 30 November 2026  
**Status:** Targeted source and primary-literature audit; not a systematic review.

## Executive conclusion

The broad autonomous multimodal planner, modality preference, alternative signal selection, abstract behaviour representation, cross-embodiment mapping, expressive motion template and automatic heterogeneous facial rigging ideas are all substantially represented in prior work.

The most important finding is the combination of Bevacqua's 2009 thesis and public Greta source. The thesis describes a working listener system with a communicative-function lexicon, agent-specific modality/expressivity baselines, candidate combination selection, BML timing, conflict resolution, and Greta/AIBO output. Greta's public repository contains implementation classes attributable to Bevacqua and related selection machinery.

Modern facial rigging is also not an open field for generic novelty claims: TopoRig and OmniFaceRig (2026) substantially advance FACS-conditioned rigging across heterogeneous topology.

## Evidence ledger

| Competitor | Primary source / code | What is established | What remains unverified |
|---|---|---|---|
| Bevacqua (2009) | [Doctoral thesis](https://paris8-omekas.s3.nl-ams.scw.cloud/original/b7bff0431aef136d75aa95904c42c3f65e2a170e.pdf); [Greta repository](https://github.com/isir/greta) | Backchannel lexicon; core/alternative signals; modality preferences; expressive baselines; candidate combination filtering; BML; FAP output; AIBO mapping described | Original AIBO mechanical adapter source; current build/reproduction of the historical application |
| Greta | [BackchannelTrigger.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/ListenerIntentPlanner/src/greta/core/intentplanner/listener/BackchannelTrigger.java); [MultimodalSignalSelector.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/BehaviorPlanner/src/greta/core/behaviorplanner/MultimodalSignalSelector.java); [BehaviorSet.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/BehaviorPlanner/src/greta/core/behaviorplanner/lexicon/BehaviorSet.java); [DynamicLine.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/BehaviorPlanner/src/greta/core/behaviorplanner/baseline/DynamicLine.java) | Code implements rule-based triggers, modality-specific state, candidate signal combinations and resource/timing checks | Full modern Greta 2.0 runtime audit and controlled reproduction |
| EVA (2014) | [Publisher article](https://doi.org/10.1080/08839514.2014.905819) | Hierarchical expressive motion templates, control-key composition, personality/communicative-function modulation, online interruption/override/recovery | Full implementation/source and exact facial-rig capability handling |
| Kipp et al. (2010) | [Full paper](https://www.dfki.de/fileadmin/user_upload/import/5213_kipp_etal2010.pdf) | BML-to-executable realisation planning, lexicons, timing constraints, alternative physical realisations | Detailed implementation comparison |
| AsapRealizer | [FaceBinding.java](https://github.com/ArticulatedSocialAgentsPlatform/AsapRealizer/blob/3fe04c64f4487ff5895c21031ad49c171f7ad8cd/Engines/AsapFaceEngine/src/asap/faceengine/facebinding/FaceBinding.java) | BML behaviours mapped through avatar-specific face bindings to face units; constraints and parameter mappings | Automated discovery of rig capabilities |
| SmartBody | [bml_face.cpp](https://github.com/worldforge/smartbody/blob/2b0e1dd7e1e1a5c9d7546fd5be2e85f01ef56776/libs/smartbody/SmartBody-bml/src/bml/bml_face.cpp); [official site](https://smartbody.ict.usc.edu/about) | FACS/AU face request parsing and invalid-request rejection; project advertises retargeting and autorigging | Full source/build audit and semantic equivalence across rigs |
| Zhu & Joslin (2024) | [Open-access paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC11653099/) | Semantic/anatomical facial motion retargeting across human-like and nonhuman faces | Conversational intent planning |
| TopoRig (2026) | [Paper](https://arxiv.org/abs/2609.15746); [project](https://andrewjmfleet.github.io/TopoRig/); [code](https://github.com/TaatiTeam/TopoRig) | Topology-preserving FACS-conditioned deformation on unseen topologies, with public code and data | Conversational behaviour planning and human communicative-function interpretation |
| OmniFaceRig (2026) | [Paper](https://arxiv.org/abs/2606.08043); [project](https://omnifacerig.github.io/); [code/data](https://github.com/facebookresearch/omnifacerig) | Automatic FACS rig construction across humans, humanoids and animals; public benchmark | Conversational behaviour planning and intent-preservation evaluation |

## Critical Bevacqua details

The thesis's behaviour-set representation contains:
- a communicative-intention name;
- candidate signals, potentially across modalities;
- a mandatory core subset;
- logical implications/constraints between signals.

The example for refusal includes head shake, gaze, facial frown with alternatives such as lip tension, and a gesture. Alternative facial signals are not an invention of FAGEN Reborn. The planner enumerates combinations, filters those violating mandatory signals or logical constraints, and ranks the remainder according to agent modality preference.

Agent baseline parameters include preference per modality and expressivity parameters for frequency, speed, spatial volume, energy, fluidity and repetitivity. The dynamic line combines this baseline with current intention/state.

In the eNTERFACE application, the same BML head-nod/smile request was sent to Greta and AIBO. The planner translated it to MPEG-4 FAPs for Greta and mechanical actions for AIBO. The thesis calls the AIBO mapping ad hoc; smile was rendered as tail wagging, ear movement and lights.

The thesis says the realiser synchronises modalities and resolves conflicts among signals using the same modality. Its Section 7.6 describes a conflict between a mimicked head nod and a response head shake; the reported implementation resolves this using the agent's mimicry-level threshold as a first approach. This limitation should be preserved in any comparison.

## Implementation-level observations

### Greta

The public repository has:
- configurable backchannel trigger rules;
- a selector interface receiving intention, behaviour set, dynamic line and existing signals;
- a multimodal selector that considers modality activation and available time where signals already occupy a modality;
- behaviour sets storing signal combinations and logical constraints;
- a dynamic line containing per-modality expressivity parameters.

This verifies that substantial parts of the thesis's architecture are present in source code. It does not verify that the historical AIBO integration is in the public repository.

### AsapRealizer

The FaceBinding source explicitly states that different avatars have different face bindings because some support morphs and others FAPs. It checks behaviour type/namespace and constraints, creates the corresponding face unit and maps parameters. This is configured binding, not automatic capability discovery.

### SmartBody

The BML face parser accepts FACS requests, parses AU, weight and side, and rejects unsupported/invalid requests. This is a concrete control-level implementation, not proof of a generalized communicative-intent capability model.

## Candidate thesis direction after this audit

Do not make the thesis about:
- inventing autonomous facial behaviour planning;
- a general multimodal signal planner;
- abstract behaviour-to-rig mapping;
- personality-based expressive motion;
- generic cross-embodiment behaviour;
- automatic FACS rigging;
- topology-agnostic facial deformation.

The plausible remaining territory is at the intersection of modern conversational state and nonverbal animation, but it must be tested against Greta 2.0 and other current conversational agents. Candidate directions include:

1. **Long-horizon coherence:** maintaining consistent yet context-sensitive nonverbal behaviour across extended interactions, not merely selecting a backchannel for the current event.
2. **Interruption and recovery:** preserving or revising pending facial/head behaviour coherently when speech, turn-taking or task context changes.
3. **Uncertainty-aware planning:** selecting, delaying or withholding nonverbal behaviour when dialogue interpretation is uncertain, and measuring the cost of false social signals.
4. **Perceptual intent preservation:** separating planner success, rig execution and observer interpretation, with controlled cross-avatar evaluation.

These are research hypotheses, not proven gaps. The next step is a focused comparison against Greta 2.0, Elckerlyc, EVA, SmartBody and recent generative conversational agents, followed by database-level systematic searches.

## Reproducibility and resource notes

- TopoRig publishes code and data. Check exact checkpoint/data sizes and dependencies before local installation.
- OmniFaceRig's repository reports a 1,345-asset v1 release and a FAIR Noncommercial Research License. Do not assume unrestricted commercial or redistribution rights.
- No code has been built or executed as part of this audit.
- No human evaluation or original experiments have been performed.
- No systematic database search has been completed.

## References

- Bevacqua, E. (2009). *Computational model of listener behavior for Embodied Conversational Agents*. Doctoral thesis. https://paris8-omekas.s3.nl-ams.scw.cloud/original/b7bff0431aef136d75aa95904c42c3f65e2a170e.pdf
- Mlakar, I., Kačić, Z. & Rojc, M. (2014). “Describing and Animating Complex Communicative Verbal and Nonverbal Behavior Using Eva-Framework.” https://doi.org/10.1080/08839514.2014.905819
- Zhu, C.-A. & Joslin, C. (2024). “A Facial Motion Retargeting Pipeline for Appearance Agnostic 3D Characters.” https://doi.org/10.1002/cav.70001
- Fleet, A. et al. (2026). “TopoRig: Topology-Agnostic Facial Rigging via Multi-Source Supervision.” https://arxiv.org/abs/2609.15746
- Wang, C. et al. (2026). “OmniFaceRig: Fully Automatic Inner-Mouth-Aware Face Rigging Across Diverse 3D Character Topologies.” https://doi.org/10.1145/3842582


## 15. Modern interactive-agent prior-art update — 30 November 2026

A further targeted search has identified several direct contemporary competitors. The new document is docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md.

Key findings:
- Greta 2.0/2.1 combines SAIBA and neural frame-by-frame generation, ASR, LLM, VAP turn management, VAD backchannels and MODIFF continuous facial behaviour.
- Social Agent (SIGGRAPH Asia 2025) uses an LLM Director, dyadic diffusion motion synthesis and a continuous feedback loop that observes interlocutors and infers intentions.
- MindFlow (2026) combines chunk-level audio semantics, evolving historical state, temporal consistency and high-frequency streaming facial motion.
- SCORE (SIGGRAPH Asia 2025) uses symbolic motivational drivers, VLM/LLM head-pose planning, bounded memory and online validation.
- GenECA (Interspeech 2025) combines multimodal sensing, dialogue history, LLM dialogue management and real-time synchronized facial/gesture behaviour.
- Personality-consistent behaviour and uncertainty signalling have substantial prior art, including Sonlu et al. (2021), the joint personality-emotion framework (IVA 2025), RealAct (2021), RUTH (2007) and UIST 2024 uncertainty cues.
- A possible narrow hypothesis is longitudinal nonverbal behavioural identity continuity when avatar appearance/embodiment changes. This is not yet a demonstrated research gap; earlier global-coherence and 2026 identity-continuity work are counterexamples that must be studied.

**Revised conclusion:** no broad research contribution is currently defensible from the proposed framework feature set. Do not revise the doctoral proposal yet. Continue with a problem-first pivot and systematic database searches.


## 15. Echo source-code audit — 30 November 2026

The public Echo-Motion/Echo repository was inspected beyond its paper metadata. It uses TWH-GENEA2023 dialogue/motion data, a history manager with All/K-N/Ebbinghaus modes, persistent pickle caching, and LLM prompts for global/local intention, emotion, topic, summary and sentence-level motion triggers. Motion triggers include a 1–10 intensity and textual reason. Its motion-generation integration imports DiffSHEG/DSG-style diffusion components and produces full-body gesture/motion sequences; the public README describes skeleton rendering, not facial-expression output.

This makes Echo a close competitor for hierarchical semantic dialogue analysis and LLM-guided motion generation. It is less direct for facial expression generation, live turn-taking and a continuously running autonomous avatar. The repository tree inspected did not expose a LICENSE file; code reuse rights remain unverified. The project was not built or executed.

P-GEM full text and the expanded ETH dissertation were also checked: its evaluation is text-based and classifier-driven, with no human ratings of believability. The paper itself calls for a user study and multimodal extensions. This limits its scope as a facial-behaviour competitor, but it does not restore personality/emotion consistency as a novelty claim.


## 16. Greta 2.1 real-time facial pipeline — source-level audit

The public Greta 2.1 repository contains a real-time MODIFF VQ-VAE pipeline in RealTimePipeVQ.py. It receives 17 OpenFace client AUs over TCP 5963, uses a VQ-VAE plus E3 conditional transformer to predict therapist/avatar AUs, and streams them back to Greta over TCP 5561. The code uses 18-frame chunks, an eight-chunk context window and optional Wav2Vec2 audio features. The VQ-VAE and predictor weights are checked into the repository (approximately 3.86 MB and 21.5 MB respectively).

Crucially, the code's own header says dialog acts are currently a zero placeholder and Mistral integration is pending. The facial pipeline is therefore interlocutor-AU-conditioned, optionally audio-conditioned, but the inspected implementation does not yet show populated semantic dialogue-act conditioning. A separate Sam VAP integration handles reactive turn-taking and backchannels; its model checkpoints are not included in Git.

The repository README reports GPL-3.0 for master and a prior LGPL-3.0 master-lgpl branch. Java 8 and Windows-oriented setup plus external speech/rendering dependencies affect reproduction. No build/run was performed.

This narrows the possible comparison: a semantically grounded facial response planner might add something beyond the current AU-conditioned listener pipeline, but MindFlow, Echo and other modern systems must be compared at full-text and implementation level first. This is not yet a novelty claim.


## 17. Cross-embodiment facial prior-art update

ROSE (2026) learns a shared facial-motion latent space across human, digital-human and robot observations, with text/audio-conditioned motion and robot actuation. Pose-Based Facial Animation Retargeting (2026) transfers FACS pose weights across source and target rigs without requiring target animation data. Blanco i Ribera et al. (2017) automatically preserve semantic facial-expression meaning when retargeting from real actors to stylized characters. Nyatsanga et al. (2025) empirically show that avatar retargeting can affect functional and social communication.

Therefore, generic cross-embodiment facial representations, FACS-based retargeting, semantic facial transfer to stylized characters and human evaluation of retargeted communication are already prior art. The remaining hypothesis is limited to their intersection with full-duplex conversational facial behaviour, temporal appropriateness and perceived agent identity. This is not yet a proven gap.


## 18. INFP (CVPR 2025) and EvolvingAvatar evaluation boundary

INFP (CVPR 2025) already generates a conversational head avatar from dual-track dyadic audio, switching dynamically between speaking and listening without explicit manual role switching. It introduces DyConv and reports over 40 FPS on a Tesla A10. This predates the 2026 full-duplex systems and must be treated as a direct baseline.

EvolvingAvatar's test-time learning is conversation-local adaptation on recorded audiovisual data. The paper does not demonstrate a live user study in which participants respond to generated avatar motion; live interaction is identified as future work. This distinction prevents overstating its current autonomy.


## 19. DIM, DiTaiListener, STEER and MagicPose

DIM (ECCV 2024) jointly models speaker/listener motion and generates 3D listener facial motion from dyadic context. DiTaiListener (ICCV 2025) generates high-fidelity listener response videos from speaker audio and facial motion, with causal temporal conditioning and long-form transition refinement. MagicPose (ICML 2024) retargets human poses/facial expressions while preserving identity.

**STEER (2026) is the closest direct competitor:** it combines partner-aware speaking/listening motion, explicit semantic controls for gaze/head rhythm/emotion, causal generation, a 61-D FLAME state and a learned bridge into a Universal Gaussian Head-Avatar Prior. It reports a 25 fps live deployment and releases inference code/annotations. Its current bridge targets a photorealistic Gaussian head prior; arbitrary heterogeneous/stylized rig interoperability is not demonstrated in the inspected materials.

This closes the general claim that full-duplex semantic facial control plus an avatar adapter is novel. Any remaining thesis contribution must specifically test cross-rig generalization and perceptual function/identity preservation beyond STEER's demonstrated embodiment.


## DIM, DiTaiListener, MagicPose and STEER

DIM (ECCV 2024) jointly models speaker/listener motion and generates 3D facial listener motion. DiTaiListener (ICCV 2025) generates partner-conditioned high-fidelity listener video with causal temporal conditioning and long-form transition refinement. MagicPose (ICML 2024) retargets human poses/facial expressions while preserving identity. STEER (2026) is the closest direct competitor: it combines partner-aware speaking/listening motion, explicit gaze/head/emotion controls, causal generation, a 61-D FLAME state and a learned bridge into a Universal Gaussian Head-Avatar Prior, with interactive 25 fps deployment. Its demonstrated bridge is photorealistic Gaussian-head based; arbitrary heterogeneous/stylized rig interoperability is not shown.
