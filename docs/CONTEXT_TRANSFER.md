# FAGEN Reborn — Context Transfer

**Snapshot:** 2026-11-29  
**Canonical project:** FAGEN Reborn  
**Repository:** https://github.com/devilish2o/FAGEN-Reborn  
**Status:** Public repository initialised; preliminary proposal v0.1 published. No implementation, experiments or results claimed.

## Mission
Develop and evaluate an autonomous digital-human facial-behaviour framework. The system should select, schedule and adapt facial/head behaviour using multimodal observations, conversational context, interaction memory and a computational behavioural identity. Shared behavioural intent should be rendered through both photorealistic and stylised 3D avatars.

## User decisions
- Doctoral status: intends to apply for a new PhD programme.
- Field: AI.
- Scope: autonomous digital humans.
- Target representations: both photorealistic and stylised 3D avatars.
- Computing: personal equipment first.
- Priority: balanced scientific originality, feasibility and a demonstrable prototype.
- Public project: publish project artefacts in this public GitHub repository.
- Continuity: maintain dated context-transfer and changelog files.

## Historical foundation
The user's 2002 DEA mémoire, *MPEG-4 Facial Animation Generator — Programming Extension in VC++*, University of Geneva, MIRALab, is publicly available according to the user. Its exact public URL/path has not yet been independently identified, so it is not currently linked from the repository README. It documents a programming extension to existing FAGen software, including PCA-related integration; FAP editing/manipulation, weighting, blending, extraction and interpolation; waveform/audio tools; eyebrow controls; synchronised playback/threading; and keyframe improvements.

Preserve the author's historical framing and credit. Do not claim the author invented MPEG-4 facial animation, FAPs, PCA, FAGen or the underlying animation engine. The new AI research must not be retroactively attributed to the 2002 work.

## Working title
“Autonomous Digital Humans: A Multimodal AI Framework for Adaptive, Context-Aware and Temporally Coherent Facial Behaviour Across Photorealistic and Stylised Avatars.”

## Operational definition
Autonomy means the system can select, schedule and adapt observable facial/head behaviour without a human animator prescribing each movement. It does not imply consciousness, sentience or genuine emotion.

## Research questions
1. How to represent behavioural identity, interaction context, memory and behavioural objectives?
2. How to select/generate context-appropriate behaviour from multimodal observations?
3. Which temporal/behavioural constraints improve coherence?
4. Can shared behavioural representation preserve intent across photorealistic and stylised embodiments?
5. How to evaluate autonomy, appropriateness, temporal coherence, identity consistency and cross-style transfer?

## Proposed architecture
Multimodal perception → interaction understanding → behavioural state (identity, memory, goals) → behaviour planner → shared behavioural representation → photorealistic/stylised adapters → runtime monitoring/adaptation.

Use hierarchical timescales: long-term identity; interaction-level context; short-term behaviour; frame-level deterministic animation. Do not use an LLM to decide every animation frame.

## Technical direction
Python 3, NumPy, SciPy, PyTorch, torchaudio/librosa, OpenCV and Blender. FLAME or other parametric representations subject to license checks. Personal-compute-first, small models and lightweight assets. Cloud GPU only selectively and within an agreed budget; C++/GPU optimisation only after profiling.

## Candidate datasets (not approved)
VOCA/VOCASET, MEAD, BIWI and other appropriate benchmarks. Verify licenses, access terms, consent, annotations, coverage and suitability. Do not republish restricted data. New participant data only if justified and after institutional ethics approval.

## Evaluation
Compare scripted, reactive, context-aware and proposed autonomous systems. Measure behavioural appropriateness, temporal coherence, facial motion quality, speech synchronisation, identity consistency, cross-representation preservation, autonomy/manual intervention and runtime. Conduct ablations for memory, identity, context, constraints and shared representation. Human studies require ethics approval.

## Work packages
1. Historical reconstruction and structured literature review.
2. Python-first facial-animation platform.
3. Behavioural state, memory and identity.
4. Autonomous behaviour generation.
5. Cross-representation adapters.
6. Evaluation.
7. Integration, dissemination and thesis.

## Public repository governance
Repository is public at https://github.com/devilish2o/FAGEN-Reborn. Publish research plans, code, tests, experiment configurations, bibliography, reproducibility instructions and non-sensitive results. The original mémoire is already public and linked in the README. Before adding other third-party materials, verify rights and license terms. Never publish secrets, credentials, private participant data, restricted datasets or unlicensed model/assets.

Maintain CHANGELOG.md and docs/CONTEXT_TRANSFER.md after substantial milestones. GitHub is the project source of truth; this file supports continuity but cannot guarantee perfect memory.

## Current artefacts
- README.md
- docs/doctoral-proposal-v0.1.md
- docs/CONTEXT_TRANSFER.md
- docs/LITERATURE_REVIEW_AND_GAP_ANALYSIS_v0.1.md
- CHANGELOG.md

## Current state and caveats
- Proposal v0.1 is preliminary, not supervisor-approved or admission-ready.
- No implementation, trained models, dataset collection, user study or experimental results exist.
- Literature review is preliminary, not systematic.
- Novelty claims are hypotheses requiring validation.
- Dataset/model/asset licensing and ethics requirements remain to be checked.

## Literature milestone (2026-11-29)
A preliminary literature review and research-gap analysis is now published at `docs/LITERATURE_REVIEW_AND_GAP_ANALYSIS_v0.1.md`. It covers recent surveys of generative nonverbal facial behaviour and socially interactive agents, speech-driven 3D facial animation evaluation, cross-character retargeting, and behavioural identity cues. It proposes a provisional gap around an inspectable behavioural state, multimodal context, temporally constrained planning and cross-embodiment intent preservation. This is not an SLR and does not establish novelty.

## Immediate next actions
1. Conduct a reproducible systematic search and screening process; build a paper-level evidence matrix.
2. Identify and compare the closest integrated systems before finalising novelty claims.
3. Select target doctoral programmes and potential supervisors.
4. Inventory personal compute hardware and set a cloud-GPU budget.
5. Define a minimum viable behaviour vocabulary.
6. Select two avatar rigs/representations with compatible licenses.
7. Establish dataset and evaluation protocols before model development.


## Critical literature update (2026-11-29)

The pilot seed register now contains **24 studies**. Focused assessments have examined:
- listener generation and reaction-aware systems (CustomListener, Lai et al., Active Listener, Kato et al., ReNeLiB, GLARE);
- unified dyadic speaking/listening and state-aware generation (Learning to Listen, INFP, ARIG);
- explicit LLM planning, profile/memory and nonverbal behaviour control (AgentAvatar, Social Agent, GenECA, personality-conditioned ECA scheduling);
- semantic facial retargeting and rig calibration (Zhu & Joslin, Choi et al., FreeAvatar, Omens et al.).

These findings substantially narrow the original thesis proposition. Context-aware generation, conversational state, motion history, profile/persona, LLM behaviour planning, gaze/gesture coordination, reaction-specific evaluation and semantic facial retargeting all have significant prior art. The project must not claim novelty for these elements individually.

The remaining candidate research question is currently at the intersection of **explicit communicative action planning and validated semantic realisation across heterogeneous avatar embodiments**, including missing controls and expressive-range differences. This is only a hypothesis. It must be tested against integrated systems and cross-domain literature before being used in a PhD application.

The 24 records are pilot seed studies, not 24 formally included studies. Formal eligibility screening is zero so far; PRISMA counts are not available. Some studies have only abstract/project-page evidence; supplementary materials, code, licenses and data access have not all been audited. No implementation, experiments or results are claimed.

## Next research actions

1. Execute documented database searches (ACM DL, IEEE Xplore, Scopus/Web of Science where access permits, SpringerLink, ScienceDirect, arXiv and relevant proceedings) using the registered protocol and exact date-stamped queries.
2. Deduplicate and screen records against predeclared criteria; record exclusion reasons and PRISMA flow counts.
3. Extract full-text evidence from the closest integrated systems, especially AgentAvatar, Social Agent, ARIG, INFP, GLARE, ReNeLiB and the retargeting systems.
4. Audit code, datasets, model weights, licenses and compute requirements for the most relevant baselines.
5. Search explicitly for integrated planner-to-rig semantic transfer systems and behaviour markup/control representations.
6. Revise the research questions and proposal only after the evidence matrix is sufficiently complete.


## Second-pass cross-embodiment update (2026-11-29)

Added SEED-0025/0026: Neural Face Skinning (Eurographics 2025) and Lee et al. (2025) blendshape retargeting. Both further establish expression transfer across different meshes or compatible blendshape avatars. Neural Face Skinning's public repository was inspected: code is present, but installation/inference/evaluation/data preparation and pretrained assets are not turnkey in the inspected README; temporal jitter and lack of head/neck movement are stated project limitations.

The review protocol was amended to v0.2 with BML/SAIBA/FML/SmartBody terminology, action-to-control mapping, rig capability, graceful degradation and temporal stability fields. This was an amendment prompted by pilot evidence, not a completed database search.

Pilot register count is now 26. Formal screening and included-study count remain zero. The current research question must not be stated as "mesh-agnostic semantic facial transfer"; that is already established. The narrower possible question is whether communicative action intent can be explicitly mapped and gracefully degraded across rigs with unequal action vocabularies and expressive ranges, within an autonomous conversational agent. Novelty remains unconfirmed.


## BML / SAIBA and behaviour-realisation milestone (2026-11-29)

Published `docs/BML_SAIBA_AND_BEHAVIOUR_REALISATION_PRIOR_ART_v0.1.md` and added SEED-0027 to SEED-0031 (BML/SAIBA, BEAT, SmartBody, Greta and Elckerlyc) to the pilot register. Pilot register now contains 31 records; this is not a formal included-study count.

Key correction to the novelty hypothesis:
- SAIBA already separates intent planning, behaviour planning and realisation.
- BML already specifies unsupported-behaviour feedback and extension fallback. The latter is fallback from an unsupported description extension to a core description, not proof of communicative-intent-preserving alternative-action selection.
- SmartBody's official documentation already lists online retargeting and runtime behaviour transfer.
- Elckerlyc already addresses flexible real-time multimodal plan modification.
- Greta 2.0's public repository documents a 2025 hybrid SAIBA/neural pipeline with LLM, turn-management and facial-expression components.

The candidate gap is therefore narrowed to capability-aware selection and validation of alternative realisations that preserve a communicative function when a target avatar lacks the required controls or expressive range. This is a research hypothesis only. It must be tested against code-level behaviour lexicons, retargeting implementations, social-signal ontologies and adjacent robotics/HCI/animation literature. No novelty is established.


## Additional search correction (2026-11-29): communicative function and expressive adaptation

Added SEED-0032 to SEED-0034:
- BodyChat (1999) already separates conversational phenomena from communicative behaviours and maps functions such as feedback and turn-yielding to combinations of visible signals.
- EVA framework (2014) describes agent-dependent expressive dimensions and even variations in behaviour composition, conditioned by agent features, personality and communicative function. Publisher abstract only; full-text inspection remains outstanding.
- AsapRealizer documentation describes face bindings from abstract lexemes to different face units, including MPEG-4 and morphs.

This materially weakens the simplistic novelty proposition of function-to-signal mapping, agent-adaptive expression and abstract-to-rig face mapping. The only remaining question is whether explicit target-rig capability models drive selection of alternative functionally equivalent actions, and whether this is experimentally evaluated across heterogeneous rigs. It may already exist under different terminology or may not constitute sufficient doctoral novelty. No gap is established. Pilot register now contains 34 records, not formal included studies.


## Reference-library milestone (2026-11-29)

Published a reference library under `references/`:
- `fagen_reborn_references.bib`: 33 unique works, with source links and evidence notes.
- `fagen_reborn_references.csv`: all 34 seed IDs with citation transcription, DOI, source URLs, evidence status, notes and outstanding verification.
- `references/README.md`: usage and metadata caveats.

The Neural Face Skinning code/reproducibility audit was renumbered RESOURCE-0001 so the scientific/standards seed numbering is unique. SEED-0005 and SEED-0022 were found to share DOI 10.1111/cgf.15263; both seed IDs remain in the CSV, while the BibTeX file deduplicates them into one entry. The pilot count is therefore 34 seed IDs and 33 unique bibliographic works. The year discrepancy (2024 vs 2025) remains unresolved pending publisher verification. No claim of systematic-review inclusion is made.


## Literature review — latest update (29 November 2026)

- Reference catalogue now contains 35 seed IDs / 34 unique works. SEED-0005 and SEED-0022 are duplicate records for DOI 10.1111/cgf.15263, with 2024/2025 year discrepancy unresolved.
- Added SEED-0035: Kipp et al. (2010), full text inspected. Abstract BML gaze can be realised through eyes, head, upper body or whole-body movement.
- Expanded SEED-0006: Axelsson, Buschmeier & Skantze (2022) full text inspected. Bevacqua feedback lexicon accounts for modality availability and can select non-facial feedback when the face channel is occupied.
- Broad novelty claims for modality substitution and generic semantic-to-embodiment mapping are withdrawn.
- Current candidate to test: explicit facial-rig capability constraints plus selection of feasible alternative facial realisations and empirical validation that communicative function is preserved across heterogeneous rigs.
- Protocol amended to v0.4 with Q15–Q18. These are search families, not completed systematic database searches.
- Focused assessment: docs/CAPABILITY_CONSTRAINED_FACIAL_REALISATION_PRIOR_ART_v0.1.md.


## Critical prior-art discovery — Bevacqua (2009)

Full thesis retrieved and inspected. It implements communicative-intention-based listener planning, per-modality preferences, signal-combination selection, same-modality conflict resolution, BML, MPEG-4 FAP/BAP animation and a Greta/AIBO cross-embodiment example. AIBO's limited facial expressivity is handled by an ad hoc mapping (e.g. smile to tail wag, ear movement and lights). This substantially narrows the possible novelty to automated/generalised facial-rig capability modelling and empirically validated function preservation, still unconfirmed. See docs/CAPABILITY_CONSTRAINED_FACIAL_REALISATION_PRIOR_ART_v0.1.md.


## 2026-11-30 research update — competitor audit

The targeted competitor audit has advanced from paper-level review to selected public source-code inspection.

Key findings:
- Bevacqua (2009) remains the strongest direct historical competitor. The institutional thesis PDF was inspected at primary-source level, including the backchannel lexicon, architecture, signal selection, AIBO application and future work.
- Public Greta source contains Bevacqua-attributed BackchannelTrigger.java plus the associated SignalSelector, MultimodalSignalSelector, BehaviorSet and DynamicLine classes. These implement configurable triggers, multimodal candidate selection, per-modality parameters, and timing/resource checks. The original AIBO mechanical adapter was not located in that public repository.
- EVA (2014) already covers hierarchical expressive templates, personality/communicative-function modulation, online interruption and recovery.
- AsapRealizer source confirms avatar-specific face bindings to face units, including morph and FAP paths.
- SmartBody source confirms FACS/AU face-request parsing and invalid request rejection.
- TopoRig (2026) and OmniFaceRig (2026) make generic automatic/topology-agnostic FACS rigging an indefensible standalone novelty claim.
- The narrowed candidate is no longer automatic rigging. The next search must test long-horizon conversational coherence, interruption/recovery and uncertainty-aware nonverbal planning against modern systems.

**Current verdict:** no defensible novelty claim has yet been established. The original broad framework proposal should remain provisional until the modern interactive-agent comparison and systematic database search are completed.

New audit document: docs/COMPETITOR_IMPLEMENTATION_AUDIT_v0.1.md.
Expanded assessment: docs/CAPABILITY_CONSTRAINED_FACIAL_REALISATION_PRIOR_ART_v0.1.md.


## 2026-11-30 — Modern interactive-agent prior art

The second-stage modern competitor search materially narrows the project:
- Greta 2.0/2.1, Social Agent (2025), MindFlow (2026), SCORE (2025) and GenECA (2025) already combine various forms of conversational context, multimodal sensing, LLM/VLM reasoning, interaction state/memory, feedback, temporal facial/head motion and turn-taking.
- Personality consistency and nonverbal uncertainty communication also have substantial prior art.
- The current FAGEN Reborn framework feature list is not itself a defensible PhD contribution.
- A possible hypothesis around longitudinal nonverbal behavioural identity continuity across avatar transformations remains unproven and must be checked against prior global-coherence and identity-continuity research.
- The doctoral proposal has deliberately not been rewritten; a problem-first pivot is required after systematic searches and direct comparison.

New document: docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md.


## 2026-11-30 — Echo source-code and P-GEM full-text audit

- Located and selectively inspected the public Echo-Motion/Echo repository. The code uses TWH-GENEA2023, All/K-N/Ebbinghaus history modes, cached LLM extraction of global/local intentions, emotion, topic, summary and motion triggers, and DiffSHEG/DSG-style full-body motion generation. The public code describes skeleton motion, not facial-expression output; it is batch/dataset-oriented rather than proof of a live autonomous avatar. The repository tree inspected did not expose a LICENSE file.
- Updated SEED-0042 with source-level evidence and limitations.
- P-GEM full text and the expanded ETH dissertation were checked: text-based LLM personality/emotion modulation, classifier-based evaluation, no human believability ratings, and future work on multimodal inputs/user studies.
- No code was built or executed; no model or dataset licence has been accepted for reuse.


## 2026-11-30 — Greta 2.1 source-code audit

- Inspected the current Greta MODIFF VQ-VAE real-time facial pipeline. It receives 17 OpenFace client AUs, predicts therapist/avatar AUs with a VQ-VAE/E3 transformer, and streams output back to Greta. Optional Wav2Vec2 audio features, 18-frame chunks and an eight-chunk context window are documented.
- The source explicitly states dialog acts are a zero placeholder and Mistral integration is pending. A separate Sam VAP module handles turn-taking/backchannels; its checkpoints are not in Git.
- Model weights are present in the repository; master is GPL-3.0, with an older LGPL branch. No build/run was performed.
- Updated SEED-0037 and both competitor audits.


## 2026-11-30 — Full-duplex avatar prior-art audit

Direct competitors now include FacePlex, Moshi-Face, Avatar Forcing, EvolvingAvatar, AV-Flow and BASE. Evaluation resources include VideoFDB (237 clips/11 dynamics), Seamless Interaction (4,000+ hours, CC-BY-NC 4.0, ~27 TB full corpus) and TurnBench (30-hour turn-taking corpus). GENEA Challenge 2022 and Wolfert et al. (2024) provide important evaluation-method guidance.

**Updated decision:** do not claim a general full-duplex autonomous avatar, semantic reaction router, speaking/listening facial generation, online adaptation or benchmark as novel. The only remaining hypothesis to investigate is cross-embodiment functional equivalence for full-duplex nonverbal behaviour across heterogeneous photorealistic/stylised rigs. This is not a proven gap.

New document: docs/FULL_DUPLEX_AVATAR_PRIOR_ART_v0.1.md.


## 2026-11-30 — Cross-temporal and interruption audit

- Added CTEM (CHI 2026): a 21-day companion-agent study links long-term behavioural history, evolving state and moment-to-moment expression. This closes broad novelty claims for longitudinal history-to-expression continuity, although the implementation is messaging-based rather than a 3D facial rig.
- Inspected van Welbergen's 2011 Elckerlyc dissertation: it specifies fine-grained interruption, live parameter changes, timing adjustments and graceful continuation under BML constraints. Generic interruption-aware realisation is established prior art.
- Updated `docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md` with the findings and a narrowly formulated failure case: semantic continuity when a communicative action must be revised or interrupted across heterogeneous facial embodiments.
- The failure case is a hypothesis, not a demonstrated gap. No positive novelty claim is established.
- Do not revise the central doctoral proposal yet. Next: inspect Echo's full paper and CTEM's full evaluation, compare Elckerlyc/Asap interruption semantics, and conduct logged scholarly database searches for communicative-function preservation after interruption and cross-embodiment semantic equivalence.
- No code was built, no experiments were performed and no systematic database search is claimed.


## 2026-11-30 — Cross-embodiment facial prior art

Further research identified ROSE (2026), a shared facial-motion latent space across human/digital-human/robot embodiments; Pose-Based Facial Animation Retargeting (2026), FACS-pose transfer across rigs; Blanco i Ribera et al. (2017), semantic facial retargeting to stylized characters; and Nyatsanga et al. (2025), empirical studies of functional/social communication after avatar retargeting.

The only remaining candidate is now full-duplex conversational facial behaviour transferred across heterogeneous photorealistic/stylized rigs with preservation of communicative function, timing and perceived agent identity. This remains an unproven intersection hypothesis, not a novelty claim.

New document: docs/CROSS_EMBODIMENT_FUNCTIONAL_EQUIVALENCE_AUDIT_v0.1.md.


## 2026-11-30 — Direct facial-interruption prior-art correction

- Cafaro et al. (2019) directly model multimodal nonverbal reactions to user interruptions, including facial smile and eyebrow controls, rendered through VIB/Greta with FML/BML and evaluated through an interactive user study.
- Kim et al. (SIGGRAPH Asia 2024) use gesture phases and retraction transitions to preserve communicative gesture content while handling sudden interruption.
- Reidsma et al. (2011) already demonstrate on-the-fly multimodal behaviour modification while the virtual human is speaking; Crook et al. (2010) cover affect-aware social-dialogue barge-in.
- Therefore, generic interruption-aware facial reactions, gesture recovery and continuous adaptation are not defensible novelty claims.
- The possible intersection—communicative-function preservation under interruption across heterogeneous facial rigs—remains unproven and may be too narrow. It must be searched systematically before any proposal pivot.
- Updated `docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md`. The central doctoral proposal remains unchanged. No code, experiments or systematic database searches have been completed.


## 2026-11-30 — ROSE cross-embodiment facial-motion discovery

- Inspected ROSE (arXiv:2611.20950, submitted 16 November 2026) at full HTML text level.
- ROSE learns a shared identity-independent facial-motion latent space across human, digital-human and robot observations; supports text/audio-conditioned facial motion; and maps directly to constrained robot actuator commands.
- This closes broad novelty claims for shared cross-embodiment facial-motion representation, multimodal text/audio generation in that space and direct robot execution.
- ROSE's inspected evaluation does not establish autonomous conversational dialogue-state planning or human-validated preservation of specific communicative functions after interruption. This remains only a possible evaluation/problem intersection, not a research gap.
- Updated `docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md`. Do not revise the central doctoral proposal until database searches and a full competitor matrix are complete.
- ROSE is currently an arXiv preprint; no code build, reproduction or independent evaluation was performed.


## 2026-11-30 — INFP and EvolvingAvatar clarification

- Added INFP (CVPR 2025): dyadic-audio-driven head generation that dynamically alternates speaking/listening behaviour, with the DyConv dataset.
- Clarified that EvolvingAvatar's conversation-local test-time adaptation is evaluated on recorded audiovisual conversations; live user-facing interaction and feedback from generated motion remain future work in the paper.
- Updated the full-duplex and competitor audits, pilot log and reference catalogue.


## 2026-11-30 — Pilot seed register expansion

- Added SEED-0064 CTEM (CHI 2026), SEED-0065 Cafaro et al. on nonverbal interruption reactions, SEED-0066 Kim et al. on gesture-phase recovery, SEED-0067 Reidsma et al. on continuous virtual-human interaction and SEED-0068 Crook et al. on affect-aware barge-in.
- CSV register now has 68 seed IDs; deduplicated BibTeX has 67 entries. Formal systematic-review inclusion decisions remain separate and are not implied by seed registration.
- Pilot search log records targeted discovery queries P-0005 to P-0009. No Scopus, Web of Science, ACM DL or IEEE Xplore systematic database search has yet been completed.
- Direct prior art now covers facial interruption reactions, phase-aware recovery, continuous adaptation and affect-aware barge-in. Combined with ROSE, this leaves only an unproven question about function-level conversational evaluation across heterogeneous facial embodiments after interruption/replacement.
- This candidate may be too narrow or already covered in other terminology. Do not force a PhD novelty claim; continue with formal database searching and a problem-first decision.
- Central doctoral proposal remains unchanged. No code was built or experiments performed.


## 2026-11-30 — DIM, DiTaiListener, MagicPose and STEER

The newest closest competitors include:
- DIM (ECCV 2024): dyadic speaker/listener representation and 3D facial listener-motion generation.
- DiTaiListener (ICCV 2025): partner-conditioned high-fidelity listener video with long-form transition refinement and human evaluation.
- MagicPose (ICML 2024): identity-preserving 2D facial-expression/pose retargeting.
- STEER (2026): full-duplex partner-aware facial motion, explicit gaze/head/emotion controls, causal generation, FLAME motion and a learned Gaussian-avatar bridge, with 25 fps interactive deployment.

STEER closes the general combination of full-duplex semantic facial control and an avatar adapter. The only remaining hypothesis is cross-rig/stylized generalization with human-validated preservation of communicative function, timing and perceived identity. No novelty claim is established.


## 2026-11-30 — ProAct direct competitor

- Inspected ProAct (SIGGRAPH Asia 2026 Journal Track), official project page and public code README.
- ProAct combines bounded history memory, long-horizon social reasoning, proactive behaviour planning and continuous streaming nonverbal motion generation in a physical humanoid.
- Added SEED-0069 to the pilot register, BibTeX and reference catalogue. The CSV now has 69 seed IDs; the deduplicated BibTeX bibliography has 68 entries.
- The broad dual-timescale autonomous-agent architecture is not defensible as novel. ProAct focuses on humanoid body motion rather than dedicated facial-rig semantics, but this does not establish a facial-specific gap.
- The central doctoral proposal remains unchanged. Do not freeze a new research question until systematic database searches and a full competitor matrix are complete.
- No code build, inference run or benchmark reproduction was performed.


## 2026-11-30 — Seed ID collision reconciliation
- A concurrent register update assigned SEED-0064 through SEED-0067 to DIM, DiTaiListener, MagicPose and STEER. Renumbered the earlier CTEM, Cafaro, Kim and Reidsma records to SEED-0070 through SEED-0073. Crook remains SEED-0068 and ProAct SEED-0069.
- Repaired CSV line boundaries and verified 73 CSV records with unique sequential IDs SEED-0001 through SEED-0073.
- Renamed BibTeX keys; verified 72 unique bibliography entries. The Choi metadata discrepancy remains visible as two seed IDs but one deduplicated BibTeX entry.
- Updated pilot search log, reference catalogue and changelog. Do not rely on the earlier 68/69 reference counts in historical notes.


## 2026-11-30 — Standing working instruction from user

For FAGEN Reborn, proceed autonomously according to research best practice. Do not wait for the user to write every instruction, approve routine steps, or repeatedly ask for a go-ahead. Ask only consequential, difficult questions when essential information cannot be established responsibly from evidence or prior context. Make defensible decisions, document assumptions and evidence, maintain the repository, and clearly distinguish verified findings from hypotheses. Do not overstate novelty or fabricate research progress.

## 2026-11-30 — Revised facial-specific research direction

- Full-text audits added for STEER, ROSE, Zhu & Joslin (2024), and Omens et al. (2026).
- New direct competitor matrix: `docs/DIRECT_COMPETITOR_MATRIX_v0.1.md`.
- Modern prior-art audit expanded with exact capabilities and author-stated limitations.
- Systematic literature review protocol amended to v0.6 with Q23–Q27, focusing on topology-agnostic rig calibration, facial control capability inference, constrained semantic action transfer, cross-embodiment functional validation and stylized/nonhuman faces.
- Pilot search log updated with P-0011 to P-0015. These are targeted web/full-text searches, not formal database searches.
- The current candidate is robust semantic facial control across heterogeneous rigs. It is only a hypothesis; no novelty claim is approved and the doctoral proposal remains unchanged.
- Important evidence: Zhu & Joslin already retarget semantic FACS/muscle actions to nonhuman faces, but report manual patch scalars and difficulty with highly stylized/animal topology. Omens et al. already calibrate rig semantics, but use the same rig framework for tracking and animation. STEER already combines dyadic partner-aware motion with explicit gaze/head/emotion controls; ROSE already learns a shared human/digital-human/robot facial latent.


## 2026-11-30 — TopoRig and constrained robot transfer findings
- Added TopoRig (SEED-0074): topology-agnostic FACS-conditioned deformation across unseen mesh topologies. This closes topology-agnostic rigging as a standalone novelty claim.
- Added Schwarz et al. (SEED-0075): automated human expression capture, 52 MediaPipe blendshape coefficients mapped to 13 Ameca actuators, simulation-in-the-loop optimization and a 40-participant recognition/realism study.
- Choi et al. and Blanco i Ribera et al. establish stylized semantic retargeting and range-of-motion alignment. Do not claim these as absent.
- Protocol amended to v0.8 with Q28–Q34. These are proposed query families only; formal Scopus/Web of Science/ACM/IEEE searches are still outstanding.
- The remaining candidate is dialogue-level communicative-function preservation with online facial feasibility, arbitration and cross-modal fallback. This is severely constrained by Bevacqua (2009) and Axelsson et al. (2022), which already cover alternative signal selection and modality conflict handling. No novelty claim is approved.
- Reference register verified at 75 unique CSV seed IDs and 74 unique BibTeX entries.
- User's standing instruction remains: proceed autonomously using best practice; do not wait for routine approval; ask only consequential, genuinely necessary questions.
