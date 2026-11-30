# FAGEN Reborn — Full-Duplex Avatar Prior-Art Audit v0.1

**Date:** 30 November 2026  
**Status:** Targeted primary-source/project audit; not a systematic review.

## Executive verdict

The broad FAGEN Reborn idea is now directly challenged by multiple 2025–2026 systems that already produce interactive, dyadic, full-duplex avatar behaviour. Several generate facial motion while listening, not only while speaking. Others adapt during the conversation, use semantic reaction routing, or provide full-duplex benchmarks.

Therefore, the following are not defensible standalone novelty claims:
- full-duplex avatar generation;
- speaking-and-listening facial animation;
- real-time reactions to user audio and visual behaviour;
- semantic reaction routing during both speaking and listening;
- online adaptation as conversations unfold;
- full-duplex 3D avatar embodiment layers;
- generic benchmark creation for turn-taking or audiovisual nonverbal behaviour.

The most plausible remaining hypothesis is narrower: **preserving communicative function, temporal appropriateness and avatar-specific behavioural identity when full-duplex nonverbal behaviour is rendered across heterogeneous facial rigs and visual styles.** No novelty claim is made; the intersection must be searched systematically.

## 1. Direct full-duplex avatar competitors

### 1.1 FacePlex (2026)

**Paper:** Lim et al., “FacePlex: Full-Duplex Joint Speech-Facial Motion Generation for Conversational Avatars.” arXiv:2606.30145. [Paper](https://arxiv.org/abs/2606.30145) · [Project page](https://hahminlew.github.io/faceplex/).

FacePlex:
- jointly generates speech and facial-motion tokens in a streaming pass;
- uses a shared streaming timeline and Gaussian-splatting avatar rendering;
- predicts short speech continuation to anticipate upcoming facial articulation;
- introduces SemReact, a dataset aligning dialogue context, reaction semantics and facial motion;
- uses a semantic behaviour router for context-dependent nonverbal behaviour during both speaking and listening;
- reports 122 ms end-to-end avatar interaction latency.

**Code/data status:** the project page labels code and data as TBD at the time inspected.

**Implication:** dialogue-grounded semantic facial reaction routing, continuous speaking/listening behaviour and low-latency full-duplex facial animation are already direct prior art. FacePlex is the closest contemporary competitor to any proposal built around those features.

### 1.2 Moshi-Face (2026)

**Paper:** Jiang, Ohashi & Higashinaka, “Integrating Facial Generation into Full-Duplex Spoken Dialogue Systems.” arXiv:2606.21970. [Paper](https://arxiv.org/abs/2606.21970).

Moshi-Face extends a full-duplex speech dialogue model with:
- a VQ-VAE face codec that converts 3D head meshes into discrete face tokens;
- a Face Transformer that generates face tokens non-autoregressively;
- joint processing of user audio and facial input while generating synchronized speech and facial motion in real time.

**Implication:** adding 3D facial generation to a full-duplex speech model is already an explicit research direction. It is a direct competitor to a general speech-plus-face interaction architecture.

### 1.3 Avatar Forcing (CVPR 2026)

**Paper:** Ki et al., “Avatar Forcing: Real-Time Interactive Head Avatar Generation for Natural Conversation.” CVPR 2026, pp. 18074–18084. [Paper](https://openaccess.thecvf.com/content/CVPR2026/html/Ki_Avatar_Forcing_Real-Time_Interactive_Head_Avatar_Generation_for_Natural_Conversation_CVPR_2026_paper.html) · [Official code](https://github.com/TaekyungKi/AvatarForcing) · [Project](https://taekyungki.github.io/AvatarForcing/).

Avatar Forcing conditions interactive head-avatar motion on real-time user audio and motion, including reactions to speech, nods and laughter. It uses diffusion forcing and preference optimization with synthetic negative samples. The paper reports approximately 500 ms latency and over 80% preference against its baseline.

**Implementation caveat:** the public repository describes a minimal PyTorch inference pipeline using a reference image, avatar audio and user video. It explicitly says real-time conversation demos are not included. Model weights must be downloaded separately; the project page reports a single H100 GPU with 14 GB memory for its low-latency setup.

**Implication:** real-time user-conditioned head-avatar reactions and preference-optimized expressive motion are not novel as general capabilities. A fully reproducible live application is not provided by the public repository.

### 1.4 EvolvingAvatar (2026)

**Paper:** Chen et al., “EvolvingAvatar: Interactive 3D Head Generation That Adapts as Conversations Unfold.” arXiv:2609.35616. [Paper](https://arxiv.org/abs/2609.35616) · [Project page](https://blog.evolving-avatar.com/).

EvolvingAvatar:
- generates both speaking and listening motion from user face video and dyadic audio;
- uses causal test-time training with a dyadic context-prediction objective;
- accumulates persistent fast-weight updates within each conversation, alongside transient jaw adaptation;
- introduces InterHead-Bench, a 455.95-hour benchmark;
- reports improved conversational motion statistics as the conversation unfolds, including an 11.1% reduction in mismatch on its hardest out-of-distribution split.

**Code/data status:** the project page says code and data will be publicly released; release was not confirmed during this audit. The paper's experiments use recorded conversations and do not demonstrate a live user study in which people react to the generated avatar. The authors identify live interaction as future work; there is no evidence that the avatar learns from the effect of its generated motion on a live partner.

**Implication:** online adaptation, persistent within-conversation behavioural learning and speaking/listening generation are already direct prior art.

### 1.5 AV-Flow (ICCV 2025)

**Paper:** Chatziagapi et al., “AV-Flow: Transforming Text to Audio-Visual Human-like Interactions.” ICCV 2025, pp. 14270–14282. DOI: https://doi.org/10.1109/ICCV51701.2025.01324. [Paper](https://openaccess.thecvf.com/content/ICCV2025/papers/Chatziagapi_AV-Flow_Transforming_Text_to_Audio-Visual_Human-like_Interactions_ICCV_2025_paper.pdf).

AV-Flow jointly generates speech, facial motion and head pose for photorealistic 4D avatars from text. In dyadic conversations it demonstrates an always-on avatar that actively listens and reacts to the user's audio-visual input, including expression backchannels.

**Implication:** always-on dyadic 4D avatars with active listening and reactive facial behaviour predate the 2026 full-duplex papers.

### 1.6 BASE (November 2026)

**Paper:** Yang, Jiang & Liao, “BASE: A Backend-Agnostic Streaming Embodiment Layer for Full-Duplex Conversational Avatars.” arXiv:2611.30388, 23 November 2026. [Paper](https://arxiv.org/abs/2611.30388).

BASE separates a dialogue model from its avatar embodiment. It uses only the emitted speech as its dialogue-model interface and a conversation-state manager to handle speaking, listening, idling, barge-in and proactive turns. It reformulates an offline two-second flow-matching gesture model into sliding-window streaming inference and introduces Drift-Aware History Perturbation to reduce accumulated motion-history errors. It reports FGD 0.342 on BEAT2, comparable to MIBURI's 0.333, and 82% forced-choice preference over MIBURI body motion.

**Scope limitation:** BASE is an audio-driven body-motion embodiment layer, not a facial-behaviour generator. Its listening behaviour does not yet respond to the semantic content of what the user says. The reported user preference study is small and body-only.

**Implication:** backend-agnostic streaming embodiment, speaking/listening state management and real-time body gesture streaming are also established. The audio-only interface trades away semantic understanding of user content.

### 1.7 INFP (CVPR 2025)

**Paper:** Zhu et al., “INFP: Audio-Driven Interactive Head Generation in Dyadic Conversations.” CVPR 2025, pp. 10667–10677. DOI: https://doi.org/10.1109/CVPR52734.2025.00997. [Paper](https://openaccess.thecvf.com/content/CVPR2025/html/Zhu_INFP_Audio-Driven_Interactive_Head_Generation_in_Dyadic_Conversations_CVPR_2025_paper.html) · [Project/code/data](https://grisoon.github.io/INFP/).

INFP takes dual-track audio from a dyadic conversation and a single portrait image, then dynamically synthesizes an agent head that alternates between speaking and listening without explicit manual role switching. It learns facial communicative behaviour in a low-dimensional motion latent space and maps dyadic audio to those motion codes. The project introduces the DyConv dataset and reports inference above 40 FPS on an NVIDIA Tesla A10.

**Scope limitation:** the model is driven by dual-track audio; it does not use the partner's visual behaviour as an input. It is a single portrait/head-generation framework, not a general heterogeneous-rig adapter or an LLM-based semantic planner.

**Implication:** interactive speaker/listener head generation and audio-driven dyadic facial behaviour were already established in 2025, before the 2026 full-duplex systems.

## 2. Full-duplex evaluation and datasets

### 2.1 VideoFDB (2026)

**Paper:** Mazumdar et al., “VideoFDB: Evaluating Full-Duplex Vision-Speech Capabilities in Conversational Agents.” arXiv:2605.30256. [Paper](https://arxiv.org/abs/2605.30256) · [Project/leaderboard](https://research.nvidia.com/labs/amri/projects/video-fdb/) · [Dataset](https://huggingface.co/datasets/nvidia/video-full-duplex-benchmark).

VideoFDB provides:
- 237 expert-annotated dyadic clips from natural video calls;
- 11 conversational dynamics, including turn-taking, backchannels, gaze aversion, adaptors and affect displays;
- separate perception and generation taxonomies;
- 0–5 rubric scores and timing metrics;
- a public evaluation space and leaderboard.

The dataset is gated: access requires a request and acceptance of NVIDIA's dataset terms. It is not an unrestricted open dataset.

**Implication:** a general full-duplex audiovisual conversational benchmark is already available. A new benchmark would need to target something VideoFDB does not evaluate, such as semantic function preservation across 3D rig families or style-specific perceptual equivalence.

### 2.2 Seamless Interaction (2025)

**Paper:** Agrawal et al., “Seamless Interaction: Dyadic Audiovisual Motion Modeling and Large-Scale Dataset.” arXiv:2506.22554. [Paper](https://arxiv.org/abs/2506.22554) · [Project](https://ai.meta.com/research/seamless-interaction/) · [Dataset/code](https://github.com/facebookresearch/seamless_interaction).

The dataset contains 4,000+ hours of in-person dyadic interaction, 4,000+ participants, 65,000+ interactions, 5,000+ annotations and 1,300+ prompts. Meta reports models generating synchronized dyadic body motion and facial expressions from speech and interlocutor visual behaviour, with 2D and 3D rendering integrations and controllable emotion/expressivity.

**Resource and licence implications:**
- The dataset is CC-BY-NC 4.0, so it is non-commercial.
- The full dataset is approximately 27 TB.
- The repository offers smaller samples: a single example around 100 MB and a sample set around 1 GB; a full batch is around 50 GB.
- Full-scale local training is not a realistic starting point for a budget-conscious individual PhD. A small licensed sample or selected interactions are the sensible first feasibility test.

### 2.3 TurnBench (2026)

**Paper:** Jiang et al., “TurnBench: A Multi-Domain Benchmark for Turn-Taking Dynamics in Spoken Dialogue.” arXiv:2608.25218; accepted to IEEE SLT 2026. [Paper](https://arxiv.org/abs/2608.25218) · [Code/data and leaderboard](https://github.com/SesameAILabs/turnbench) · [Dataset viewer](https://turnbench.sesame.com/).

TurnBench contains 30 hours of triple-annotated dyadic speech, 154 dialogues and six conversation types, plus a 104-hour training set. It benchmarks 14 turn-taking systems for end-of-turn and interruption detection. The paper reports that interruption false positives vary significantly by conversation type and that no current system is simultaneously fast, selective and high-recall.

**Scope limitation:** TurnBench is an audio turn-taking benchmark, not a facial animation or avatar-perception benchmark. Its dataset has a separate non-commercial licence prohibiting voice cloning; the code is MIT.

### 2.4 Evaluation-method prior art

Two important references should guide any proposed experiment:
- GENEA Challenge 2022 evaluation (Kucherenko et al., 2024; DOI: https://doi.org/10.1145/3656374) used common motion data, common embodiments and a large crowdsourced evaluation. Objective metrics correlated poorly with human-likeness except FGD, and synthetic gestures remained less appropriate to speech than motion capture.
- Wolfert, Henter & Belpaeme (2024), “Exploring the Effectiveness of Evaluation Practices for Computer-Generated Nonverbal Behaviour.” DOI: https://doi.org/10.3390/app14041460. Six user studies found that subtle listening behaviour is difficult to evaluate and that direct ratings of human-likeness/appropriateness can be more sensitive than questionnaires.

**Implication:** a new evaluation must separate motion fidelity, timing, communicative appropriateness, human interpretation and avatar identity/style. A single geometric or distribution metric will not be enough.

## 3. Competitor matrix

| System | Full duplex | Facial output | User visual input | Semantic/context input | Cross-embodiment evidence | Main limitation for this comparison |
|---|---|---|---|---|---|---|
| Greta 2.1 | Listening/speaking modules | Real-time AU output | OpenFace client AUs | Dialog acts placeholder in inspected MODIFF pipeline | FAP/morph bindings exist; not full-duplex cross-rig study | Semantic conditioning incomplete in inspected code |
| AV-Flow | Dyadic active listening | Facial + head + speech | User audio-visual | Text prompt and audio-visual reaction | 2D/3D rendering integrations | No demonstrated general rig-interoperability benchmark |
| Moshi-Face | Yes | 3D mesh face tokens | User audio and face | Dialogue model state | Mesh codec, not cross-rig equivalence | No evidence of a generalized semantic rig adapter |
| Avatar Forcing | Interactive speaking/listening | Head-avatar motion | User audio and motion | User conditions and preference optimization | Reference-image head avatar | Public repo lacks live conversation demo |
| EvolvingAvatar | Speaking/listening | 3D head motion | User face video and dyadic audio | Context prediction and test-time adaptation | One head-generation framework | Code/data release not confirmed |
| FacePlex | Yes | Facial tokens + Gaussian-splatting rendering | User audio in ongoing interaction | SemReact and semantic behaviour router | Gaussian-splatting avatar representation | Code/data marked TBD; no cross-rig benchmark shown |
| Social Agent | Dyadic interaction | Primarily full-body motion | Interlocutor movement | LLM Director and social intentions | Not a facial-rig interoperability study | Full-body focus |
| MindFlow | Dyadic speaking/listening | Facial animation | Dyadic audio | Chunk-State semantic pathway | No general heterogeneous-rig benchmark shown | Code/reproducibility not established |
| BASE | Yes | No facial output | Audio/VAD | Audio-driven state manager | Backend-agnostic body embodiment | No semantic user-content or facial control |
| VideoFDB | Evaluation benchmark | Scores facial/nonverbal outputs | Video and audio | Human event labels and rubric | Not a 3D rig benchmark | Gated dataset; no rig-family equivalence test |

This is a targeted comparison, not a completed systematic review. “Not shown” is not proof that a capability does not exist.

## 4. Revised possible research direction

The original broad framework should not be submitted as a novelty claim. Most of its components are already implemented.

The most defensible remaining *hypothesis to investigate* is:

> **Cross-embodiment functional equivalence for full-duplex nonverbal behaviour:** how can the same conversational communicative function be rendered in real time across heterogeneous photorealistic and stylised facial rigs while preserving timing, perceptual clarity and avatar-specific behavioural identity?

This is narrower than a general autonomous digital human framework. It would focus on the intersection of two mature areas:
1. full-duplex conversational behaviour generation (Greta, FacePlex, Moshi-Face, EvolvingAvatar, AV-Flow, MindFlow);
2. semantic face control, rig binding, automatic rigging and retargeting (AsapRealizer, SmartBody, TopoRig, OmniFaceRig, NFS and related work).

A possible research design would:
- define a rig-independent set of communicative facial/head events and temporal constraints;
- characterize each target rig's supported controls and expressive limitations;
- compare direct FAP/AU mappings, configured semantic bindings and learned adapters;
- render the same full-duplex interaction scenarios on photorealistic and stylised avatars;
- measure timing, action/control fidelity, human recognition of intended communicative function, naturalness and identity/style consistency;
- test failure cases where a target rig cannot express a source behaviour and must select a functionally adequate alternative.

This is **not yet a proven gap**. The contribution could be incremental if the literature already contains equivalent cross-rig semantic evaluation. The next review must search for work on cross-avatar conversational behaviour retargeting, semantic equivalence metrics, style/identity preservation and full-duplex 3D avatar benchmarks.

## 5. Feasibility and resource decision

- Do not download the full 27 TB Seamless Interaction dataset. Start with one 100 MB example or a 1 GB sample set and verify licence, annotations and feature coverage.
- VideoFDB access is gated; request access only if its licence and research protocol fit the planned study.
- Avatar Forcing has public inference code and downloadable checkpoints but its README says the live conversation application is not included; reported real-time configuration uses an H100-class GPU.
- FacePlex code/data are still marked TBD.
- EvolvingAvatar code/data were announced for future release but were not confirmed available.
- BASE is a recent preprint and is body-motion/audio-driven, not a facial rig solution.
- No model was installed, built or executed in this audit.

## 6. Research decision

Do not rewrite the doctoral proposal yet. The current proposal title may remain a working vision, but its broad integrated framework is not a sufficient research contribution.

The next stage should be a systematic search specifically around:
- semantic facial behaviour retargeting across heterogeneous rigs;
- communicative-function equivalence and perceptual evaluation;
- cross-avatar preservation of behavioural identity/style;
- full-duplex facial behaviour under target-rig limitations;
- interaction benchmark design beyond video-only or audio-only evaluation.

Only after that search should the thesis question be frozen.


## 7. Cross-embodiment facial motion and communicative fidelity — additional prior art

### 7.1 ROSE (November 2026): shared facial-motion latent across human, digital-human and robot

**Paper:** Fu et al., “ROSE: A Shared Cross-Embodiment Facial-Motion Latent Space for Humanoid Robot Expression.” arXiv:2611.20950. [Paper](https://arxiv.org/abs/2611.20950).

ROSE-VAE learns an identity-independent shared facial-motion latent space from human, digital-human and robot observations. ROSE-Flow maps text, audio or their combination directly to trajectories in that shared motion space, and ROSE-ACT maps trajectories into constrained actuator commands for a 34-actuator biomimetic robot head.

**Implication:** a shared cross-embodiment facial-motion representation spanning humans, digital humans and physical robots is already proposed. The work is focused on expressive robot hardware and actuator execution, not a complete conversational dialogue/turn-taking planner or a human-validated measure of communicative-function preservation across heterogeneous avatar rigs. However, it directly threatens any generic claim around cross-embodiment facial latent spaces.

### 7.2 Pose-Based Facial Animation Retargeting (May 2026)

**Paper:** Anadon Leon & Bütepage, “Pose-Based Facial Animation Retargeting.” *Proceedings of the ACM on Computer Graphics and Interactive Techniques*, 9(1), 1–18. DOI: https://doi.org/10.1145/3804499.

The method decomposes facial expressions into weighted FACS poses, learns FACS weights from source animation data only, and applies them to target-rig FACS poses after refinement. It aims to transfer facial animation across rigs/topologies without paired target data or complex correspondence mappings, while allowing artistic edits to target poses.

**Implication:** FACS-based cross-rig transfer with minimal target data is directly addressed. A new project cannot claim generic automatic semantic FACS retargeting as novel.

### 7.3 Facial Retargeting with Automatic Range of Motion Alignment (2017)

**Paper:** Blanco i Ribera, Zell, Lewis, Noh & Botsch, “Facial Retargeting with Automatic Range of Motion Alignment.” *ACM Transactions on Graphics*, 36(4), Article 154. DOI: https://doi.org/10.1145/3072959.3073674.

This work automatically transfers facial animation from an actor to stylized characters by aligning the motion spaces of actor and target blendshape rigs using manifold alignment. Its stated goal is to preserve the semantic meaning of the facial animation even when the target character has different facial proportions and blendshape sets.

**Implication:** semantic facial-expression preservation across realistic and stylized characters is not a new problem. This is foundational prior art that must be included in any cross-rig argument.

### 7.4 The Impact of Avatar Retargeting on Pointing and Conversational Communication (2025)

**Paper:** Nyatsanga, Roble & Neff, *IEEE Transactions on Visualization and Computer Graphics*, 31(5), 3108–3118. DOI: https://doi.org/10.1109/TVCG.2025.3549171.

Three studies investigate how retargeting between differently proportioned avatars changes pointing accuracy, iconic gesture communication and social signals in speech. Semantic inverse kinematics preserves pointing accuracy while changing pose; retargeting choice also changes perceived avatar personality in one speech task.

**Implication:** the social and functional consequences of retargeting are already empirically studied. The experiments focus on body/hand communication rather than full-duplex facial behaviour, but they make “human evaluation of communicative function after retargeting” a less novel general claim.

## 8. Final narrowed hypothesis — still not a proven gap

The cross-embodiment hypothesis must now be narrowed further:

> **Do full-duplex conversational facial behaviours preserve their intended communicative function, timing and perceived agent identity when transferred between heterogeneous photorealistic and stylised facial rigs with different expressive capabilities?**

Why this may still merit investigation:
- FacePlex, Moshi-Face, EvolvingAvatar and AV-Flow address full-duplex conversational generation, but do not establish a common human-validated cross-rig functional-equivalence benchmark.
- ROSE addresses a shared cross-embodiment facial-motion space across human/digital-human/robot data, but is not a full conversational intent/turn-taking system.
- Pose-Based Facial Animation Retargeting and the 2017 range-of-motion method address cross-rig facial motion transfer, but do not evaluate full-duplex conversational communicative function.
- Avatar Retargeting (2025) studies functional/social consequences of body-motion retargeting, not facial behaviours in full-duplex conversation.

This is only an **intersection hypothesis**. A combination of existing components is not automatically a doctoral contribution. The systematic review must search for direct prior work on full-duplex facial behaviour retargeting, cross-avatar social signal recognition, semantic facial equivalence and style/identity preservation. If an equivalent system or evaluation already exists, this direction must be abandoned or reframed.


## 10. Additional direct dyadic/listener-generation competitors

### 10.1 DIM: Dyadic Interaction Modeling for Social Behavior Generation (ECCV 2024)

**Paper:** Tran, Chang, Siniukov & Soleymani. DOI: https://doi.org/10.1007/978-3-031-72913-3_27. [Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/05491.pdf) · [Project/code](https://boese0601.github.io/dim/).

DIM jointly models speaker and listener motions through masked and contrastive pretraining to learn dyadic context. It uses VQ-VAE discrete latent representations and fine-tunes a listener-motion generator. The project describes photorealistic listener videos driven by the speaker's multimodal inputs.

**Implication:** dyadic context representations and 3D facial/listener motion generation predate the 2025–2026 full-duplex systems.

### 10.2 DiTaiListener (ICCV 2025)

**Paper:** Siniukov et al., “DiTaiListener: Controllable High Fidelity Listener Video Generation with Diffusion.” DOI: https://doi.org/10.1109/ICCV51701.2025.01115. [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Siniukov_DiTaiListener_Controllable_High_Fidelity_Listener_Video_Generation_with_Diffusion_ICCV_2025_paper.html) · [Project/code](https://ihp-lab.github.io/DiTaiListener/).

DiTaiListener generates listener response video segments conditioned on speaker speech and facial motion. A causal temporal multimodal adapter integrates speaker audio/visual cues; a second video-diffusion model refines transitions for long-form continuity. The paper reports photorealism and motion-distribution improvements and human-study preferences for feedback, diversity and smoothness.

**Scope limitation:** it focuses on listener video generation, not a unified speaking/listening avatar agent or arbitrary 3D rig retargeting.

**Implication:** high-fidelity, partner-conditioned listener facial/head motion with long-form temporal refinement and human evaluation are established.

### 10.3 STEER: Steerable Dyadic Head Avatars (2026)

**Paper:** Teotia et al., arXiv:2607.23840. [Paper](https://arxiv.org/abs/2607.23840) · [Project](https://kartik-teotia.github.io/STEER/) · [Code](https://github.com/Kartik-Teotia/STEER).

STEER is the closest current competitor to the narrowed FAGEN Reborn hypothesis:
- partner audio, partner facial motion and target audio condition a causal flow-matching model;
- explicit controls expose gaze (contact/avert), head rhythm (still/nod/shake/tilt) and emotion;
- output is a 61-D FLAME state including expression, jaw, neck, eye rotation and eyelids;
- a learned translator maps FLAME motion into a Universal Gaussian Head-Avatar Prior;
- it reports an interactive live deployment at 25 fps;
- its annotation pipeline contains 10,555 filtered clips (9,790 training, 765 held-out).

The official repository provides inference code and packaged examples. The reported release is CC BY-NC 4.0, but FLAME 2020 and third-party assets have separate licences. The 639 MB STEER prior checkpoint and 6 MB motion autoencoder must be downloaded separately; a GPU and FLAME registration are required.

**Scope limitation:** the demonstrated avatar bridge targets a photorealistic Gaussian head-avatar prior and FLAME state. The three identity examples in the project page are within that avatar representation; they do not demonstrate arbitrary heterogeneous facial-rig or stylised-character interoperability.

**Implication:** full-duplex partner-aware facial behaviour, semantic gaze/head/emotion controls, causal generation, temporal coherence and a learned avatar bridge are already combined in one system. Do not claim that combination as novel. The only remaining possible distinction is generalising such behaviour across genuinely heterogeneous rig families/styles while preserving communicative function and perceived identity.

### 10.4 MagicPose (ICML 2024)

**Paper:** Chang et al., “MagicPose: Realistic Human Poses and Facial Expressions Retargeting with Identity-aware Diffusion.” *PMLR* 235, 6263–6285. [Paper/code](https://proceedings.mlr.press/v235/chang24d.html).

MagicPose uses identity-aware diffusion to retarget 2D human poses and facial expressions while preserving the target person's appearance/identity, generalising to unseen identities without per-identity fine-tuning.

**Scope limitation:** 2D image generation/retargeting, not 3D facial-rig capability mapping or conversational full-duplex planning.

**Implication:** identity-preserving facial-expression retargeting is already established in image-generation systems.


## Additional direct dyadic and retargeting competitors — 30 November 2026

### DIM (ECCV 2024)
Tran, Chang, Siniukov & Soleymani, “DIM: Dyadic Interaction Modeling for Social Behavior Generation.” DOI: https://doi.org/10.1007/978-3-031-72913-3_27. [Paper](https://www.ecva.net/papers/eccv_2024/papers_ECCV/papers/05491.pdf) · [Project/code](https://boese0601.github.io/dim/). Masked/contrastive pretraining jointly models speaker and listener motion; VQ-VAE latents support 3D listener facial motion, expressions, blinks and head gestures. This establishes dyadic-context representations and 3D listener facial generation.

### DiTaiListener (ICCV 2025)
Siniukov et al., “DiTaiListener: Controllable High Fidelity Listener Video Generation with Diffusion.” DOI: https://doi.org/10.1109/ICCV51701.2025.01115. [Paper](https://openaccess.thecvf.com/content/ICCV2025/html/Siniukov_DiTaiListener_Controllable_High_Fidelity_Listener_Video_Generation_with_Diffusion_ICCV_2025_paper.html) · [Project](https://ihp-lab.github.io/DiTaiListener/). Generates listener response video segments conditioned on speaker speech and facial motion, with causal multimodal conditioning and diffusion-based transition refinement for long-form continuity. Human studies favour its feedback, diversity and smoothness. It is listener-focused, not a unified speaking/listening avatar or arbitrary rig retargeter.

### MagicPose (ICML 2024)
Chang et al., “MagicPose: Realistic Human Poses and Facial Expressions Retargeting with Identity-aware Diffusion.” PMLR 235, 6263–6285. [Paper/code](https://proceedings.mlr.press/v235/chang24d.html). Identity-aware diffusion retargets 2D human poses and facial expressions while preserving appearance and generalizing to unseen identities. It is not 3D rig capability mapping or conversational planning.

### STEER (2026) — closest current competitor
Teotia et al., “STEER: Steerable Dyadic Head Avatars.” arXiv:2607.23840. [Paper](https://arxiv.org/abs/2607.23840) · [Project](https://kartik-teotia.github.io/STEER/) · [Code](https://github.com/Kartik-Teotia/STEER).

STEER combines partner audio/motion and target audio in a causal flow-matching model with explicit gaze, head-rhythm and emotion controls. It outputs a 61-D FLAME state (expression, jaw, neck, eyes, eyelids), then maps it through a learned translator into a Universal Gaussian Head-Avatar Prior. It reports a 25 fps live deployment and 10,555 filtered clips (9,790 train, 765 held-out). The repository provides inference code and annotations under CC BY-NC 4.0; FLAME 2020 is separately licensed, and the 639 MB prior plus 6 MB motion autoencoder must be downloaded.

**Scope boundary:** STEER already combines full-duplex partner-aware facial behaviour, semantic gaze/head/emotion controls, causal generation and an avatar bridge. Its demonstrated bridge targets a photorealistic Gaussian head prior, not arbitrary heterogeneous or stylized rigs. This closes the general combination claim. The only remaining hypothesis is cross-rig/stylized generalization with human-validated preservation of communicative function, timing and perceived identity. This is not yet a proven gap.
