# Changelog — FAGEN Reborn

## 2026-11-29 — Public project initialisation
- Confirmed project name and research direction: autonomous digital humans.
- Set target embodiments: photorealistic and stylised 3D avatars.
- Recorded intention to apply for a new PhD programme, using personal computing resources.
- Published the README, preliminary doctoral proposal v0.1 and context-transfer document.
- Linked the user's already-public 2002 DEA mémoire from the README.
- Preserved historical attribution: the mémoire documents extensions to existing FAGen software; no invention of MPEG-4 facial animation, FAPs, PCA, FAGen or the underlying engine is claimed.
- No implementation, experiments, trained models, datasets or scientific results are claimed.

## 2026-11-29 — Literature review milestone
- Added `docs/LITERATURE_REVIEW_AND_GAP_ANALYSIS_v0.1.md`, an exploratory synthesis of nonverbal facial behaviour, speech-driven 3D animation, retargeting, behavioural identity and evaluation.
- Refined the candidate research gap around inspectable behavioural state, multimodal context, temporally constrained planning and cross-embodiment preservation of behavioural intent.
- Clarified that the research gap and novelty remain provisional pending a systematic search and direct comparison with integrated systems.
- Updated README and context-transfer notes. No implementation or experimental results are claimed.

## 2026-11-29 — Systematic literature review protocol
- Added `docs/SYSTEMATIC_LITERATURE_REVIEW_PROTOCOL_v0.1.md` with review questions, eligibility criteria, information sources, search blocks, screening workflow, extraction fields, evidence appraisal and synthesis plan.
- Added search-log, screening-log and evidence-matrix schemas.
- Explicitly separated the exploratory literature map from the systematic review; no search completion, screening counts or findings are claimed.
- Next: run a logged pilot search, screen primary studies and validate the extraction framework before expanding the review.
- Conducted an exploratory pilot discovery search and added `docs/PILOT_SEARCH_LOG_AND_SEED_STUDIES_v0.1.md` with six seed records, search queries, preliminary observations, counterexamples and retrieval priorities.
- Explicitly recorded that the pilot is not a database-complete systematic search: six seed records registered, zero formal inclusions and zero full-text extractions at this stage.
- Narrowed the candidate contribution for testing to inspectable behavioural state, conversational behaviour selection/scheduling, multi-timescale temporal constraints, semantic embodiment adaptation and evaluation separating planning from rendering.
- Expanded the pilot seed-study register from 6 to 12 records after a second-pass search for primary listener-response systems. Added ReNeLiB (ICMI 2023), real-time nodding generation (ICMI 2025), Active Listener, CustomListener, multimodal/multi-identity listener generation (CVPR 2025), and the foundational Greta affective-state architecture (2003).
- Revised the novelty risk assessment: real-time neural listening behaviour, nodding prediction, continuous listener head motion, text-conditioned listener generation, multimodal listener generation, identity-conditioned motion and internal affective state are established prior art and cannot be claimed as novel in isolation.
- Refined the provisional research question toward a modular, inspectable, multi-timescale planner coordinating broader conversational facial/gaze/head actions using transient interaction state and explicit persistent behavioural configuration, with semantic embodiment adaptation and separate decision-quality evaluation. This remains unvalidated pending full-text and code-level comparison.
- Pilot register now contains 12 seed records; formal eligibility decisions and full-text extractions remain at zero.

- Published `docs/FULL_TEXT_COMPETITOR_ANALYSIS_v0.1.md`, the first comparative assessment of six important systems: ReNeLiB, CustomListener, Active Listener, Lai et al. (multimodal/multi-identity listener generation), Kato et al. (real-time nodding) and Greta.
- Inspected the main full-text PDFs for CustomListener, Lai et al., Active Listener and Kato et al.; for ReNeLiB and Greta, only official project/institutional or publisher abstract-level material was available in this batch. Supplementary materials and code audits remain outstanding.
- Recorded critical prior art: CustomListener already uses user-defined identity/personality/relationship/attitude attributes and past-guided motion continuity; Lai et al. already combine speech text, acoustics, emotion, speech history and identity-disentangled listener motion; ReNeLiB already supports FLAME and ARKit; Kato et al. already predict nodding timing/type in real time; Greta already models dynamic affective states driving coordinated verbal/nonverbal signals.
- Narrowed the provisional thesis proposition to explicit separation of stable agent configuration, transient interaction state, coordinated action planning, semantic action representation, embodiment adaptation and motion realisation. This remains a hypothesis, not a confirmed research gap.
- Updated the pilot log with evidence level and limitations. Seed register remains 12; formal inclusion decisions remain 0; systematic database searches and PRISMA counts are not yet complete.

- Added GLARE (arXiv preprint, 30 September 2026) as seed study SEED-0013 after inspecting its full text and appendices. It reports 147 hours of paired data, 64,557 event-level reactions, six reaction classes, reaction-specific metrics and a human evaluation of naturalness, contextual appropriateness and timing plausibility.
- Published `docs/GLARE_2026_PRIOR_ART_ASSESSMENT_v0.1.md` and updated the competitor comparison. This materially narrows the novelty space: reaction event annotation, reaction-aware generation, reaction-specific timing metrics and human evaluation of appropriateness cannot be claimed as missing.
- Recorded methodological questions for GLARE: detector-derived labels with manual verification, reference-based scoring despite multi-valid reactions, human-study scope, temporal context horizon, generalisation split, data permissions and substantial reported training compute (4× NVIDIA L40S).
- Updated seed register to 13 records. GLARE remains a preprint in the inspected record; peer-review status, code audit and independent dataset/licence verification are outstanding. No formal systematic-review eligibility decision is made.

- Added ARIG (ICCV 2025), INFP (CVPR 2025) and Learning to Listen (CVPR 2022) as seed studies SEED-0014 to SEED-0016 after inspecting their main papers.
- Published `docs/DYADIC_INTERACTIVE_GENERATION_PRIOR_ART_v0.1.md`. ARIG already combines long-range context, explicit conversational-state understanding, dual-track audio/visual motion and real-time framewise generation. INFP already combines unified speaking/listening generation, dual-track audio, learnable motion memory and appearance-independent motion latents. Learning to Listen already models multimodal, non-deterministic, long-horizon listener motion.
- Narrowed the provisional contribution again: distinguish explicit inspectable behavioural policy/action planning and semantic embodiment adaptation from state estimation and motion synthesis. This is still an unverified research hypothesis.
- Pilot register now contains 16 seed records; formal systematic-review inclusion decisions remain zero.

- Added AgentAvatar (2023 preprint), Social Agent (SIGGRAPH Asia 2025), GenECA (Interspeech 2025) and a personality-conditioned ECA scheduler (2021) as seed studies SEED-0017 to SEED-0020.
- Published `docs/LLM_BEHAVIOUR_PLANNING_AND_PERSONALITY_PRIOR_ART_v0.1.md`. AgentAvatar already separates planning/driving/rendering and includes agent persona plus conversation history as memory. Social Agent already uses an LLM Director to coordinate dyadic gaze, gesture synchrony, nodding and spatial relations, with decision integration and a feedback loop. GenECA already combines real-time multimodal sensing, conversation history, LLM dialogue/gesture selection and Unity avatar execution. Personality-conditioned ECA behaviour scheduling also has prior art.
- Further narrowed the candidate novelty hypothesis to a typed semantic action contract, explicit stable-policy/transient-state separation, temporal/conflict constraints and empirically measured semantic preservation across heterogeneous photorealistic and stylised rigs. This remains unconfirmed.
- Seed register now contains 20 records; no formal systematic-review eligibility decisions have been made.

- Added four cross-embodiment studies as seed records SEED-0021 to SEED-0024: Zhu & Joslin (2024) appearance-agnostic semantic facial retargeting; Choi et al. (2025) local-patch transfer to stylised characters; FreeAvatar (SIGGRAPH Asia 2024) multi-avatar semantic expression control; and Omens et al. (2026) semantic rig calibration.
- Published `docs/CROSS_EMBODIMENT_FACIAL_SEMANTICS_PRIOR_ART_v0.1.md`. Semantic expression transfer to nonhuman/stylised characters, shared multi-avatar expression models and rig semantic calibration are established prior art.
- Further narrowed the candidate research problem to the joint planning-to-realisation question: preserving a high-level communicative action selected by an autonomous planner across rigs with different expressive ranges and missing controls. This is still unverified and requires searching integrated systems.
- Pilot register now contains 24 seed records; no formal systematic-review eligibility decisions have been made.

- Second-pass targeted discovery added SEED-0025 Neural Face Skinning (Eurographics 2025) and SEED-0026 Lee et al. (2025) blendshape retargeting. Both strengthen prior art for cross-mesh expression cloning and avatar-independent blendshape output. Audited the Neural Face Skinning public repository README: it is not turnkey; several setup, evaluation, data and checkpoint items are TODO, and its project page reports temporal jitter and no head/neck motion.
- Amended the systematic review protocol to v0.2 with explicit BML/SAIBA/FML/SmartBody searches and extraction fields for action ontology, action-to-control mapping, rig capability, graceful degradation, behaviour description standards and temporal jitter/stability.
- Updated the competitor analysis, README and context transfer. Pilot seed register now contains 26 records. No formal systematic-review screening or inclusions are claimed; database searches and export/deduplication remain outstanding.

- Completed a targeted BML/SAIBA/behaviour-realisation prior-art pass and published `docs/BML_SAIBA_AND_BEHAVIOUR_REALISATION_PRIOR_ART_v0.1.md`. Added five pilot records (SEED-0027 to SEED-0031): SAIBA/BML 1.0, BEAT, SmartBody, Greta and Elckerlyc. Pilot register now contains 31 records, not formal included studies.
- Corrected the candidate novelty framing: SAIBA/BML already separates intent, planning and realisation; BML already includes unsupported-behaviour feedback and extension fallback; SmartBody documents online retargeting and behaviour transfer; Elckerlyc addresses flexible real-time plans; Greta 2.0 combines SAIBA and neural pipelines with LLM/turn-management components.
- Narrowed the open hypothesis to explicit capability-aware alternative realisation that preserves communicative function when a target rig lacks controls or expressive range. BML extension fallback is not equivalent to this semantic substitution. No novelty claim is established; implementation-level and adjacent-domain searches remain outstanding.

- Added BodyChat (1999), EVA framework (2014) and AsapRealizer implementation documentation as SEED-0032 to SEED-0034. BodyChat already maps conversational functions to combinations of communicative behaviours; EVA describes agent-dependent expressive dimensions and behaviour composition; AsapRealizer documents mappings from face lexemes to MPEG-4/morph controls. These findings further weaken generic function-to-signal and abstract-to-rig mapping novelty. EVA full-text inspection remains outstanding.
- Updated the focused prior-art assessment and context transfer. Pilot register now contains 34 records (including standards and implementation records), not formal included studies. Candidate gap remains unconfirmed and may prove non-novel or insufficiently doctoral.


## Reference library added (2026-11-29)

Added `references/fagen_reborn_references.bib` and `references/fagen_reborn_references.csv`, with a catalogue at `references/README.md`. The CSV preserves 34 seed IDs; BibTeX deduplicates to 33 unique works. Identified duplicate DOI 10.1111/cgf.15263 across SEED-0005/0022 (year conflict 2024/2025); verification remains outstanding. Renamed the Neural Face Skinning code audit to RESOURCE-0001 so it is not mistaken for a separate scientific study.


## Literature-review update — capability-aware realisation (2026-11-29)

Added SEED-0035 (Kipp et al., IVA 2010) after full-text inspection. Expanded SEED-0006 with full-text findings from Axelsson et al. (2022). Added protocol amendment v0.4 (Q15–Q18) to search modality availability, channel conflicts, alternative signal selection and capability-constrained facial realisation. Published a focused prior-art assessment that withdraws broad novelty claims for modality substitution and generic semantic-to-embodiment mapping. The candidate gap remains provisional.


## Critical prior-art discovery — Bevacqua (2009) (2026-11-29)

Added SEED-0036 after retrieving and inspecting the full doctoral thesis. The thesis already demonstrates communicative-function-driven multimodal listener planning, per-agent modality preferences, alternative signal-combination selection, modality-conflict resolution, BML, MPEG-4 FAP/BAP output and Greta/AIBO cross-embodiment adaptation. AIBO's limited facial expressivity is addressed with an ad hoc mapping (e.g. smile to tail wag, ear movement and lights). This withdraws broad claims around autonomous multimodal planning and cross-embodiment substitution. The only remaining candidate is automated/generalised capability modelling and empirical function preservation for heterogeneous facial rigs, still unconfirmed.


## 2026-11-30 — Competitor implementation audit
- Inspected Bevacqua's institutional thesis PDF at primary-source level, including the behaviour-set lexicon, modality preferences, dynamicline, candidate selection, same-modality conflict handling, AIBO adapter description and future work.
- Located public Greta source for Bevacqua-attributed backchannel triggering and the associated multimodal signal-selection, behaviour-set and dynamic-line classes.
- Inspected selected AsapRealizer face-binding and SmartBody BML face-parser source.
- Added EVA (2014), TopoRig (2026) and OmniFaceRig (2026) as material prior art.
- Published docs/COMPETITOR_IMPLEMENTATION_AUDIT_v0.1.md and expanded the capability-constrained prior-art assessment.
- Revised the candidate research direction: automatic rigging is not a defensible standalone novelty claim; remaining candidates around long-horizon coherence, interruption/recovery and uncertainty-aware nonverbal planning remain unproven.
- No source projects were built or executed; no experiments, human evaluations or systematic database searches are claimed.


## 2026-11-30 — Modern interactive-agent prior-art audit
- Added direct competitors: Greta 2.0/2.1, Social Agent (SIGGRAPH Asia 2025), MindFlow (2026), SCORE (SIGGRAPH Asia 2025), GenECA (Interspeech 2025) and Echo (SIGGRAPH Asia 2025).
- Added prior art on personality-consistent conversational agents and nonverbal uncertainty signalling.
- Concluded that the broad integrated framework feature set is not currently a defensible novelty claim.
- Recorded a possible but unproven longitudinal nonverbal identity-continuity research hypothesis.
- Added docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md.
- Kept the doctoral proposal unchanged pending a problem-first pivot and systematic database searches.


## 2026-11-30 — Echo source-code audit
- Inspected the Echo-Motion/Echo public README, history manager, LLM extraction scripts, prompt suite and diffusion integration scripts.
- Confirmed its focus on hierarchical dialogue semantics and full-body motion generation rather than a live facial-expression avatar runtime.
- Recorded the absence of a visible LICENSE file in the inspected repository tree as a reuse-rights blocker.
- Expanded the P-GEM assessment using the full paper and ETH dissertation, noting text-only evaluation and the absence of human believability ratings.
- Updated SEED-0042 evidence notes and the pilot search log.


## 2026-11-30 — Greta 2.1 source-code audit
- Inspected MODIFF VQ-VAE real-time facial inference code, model checkpoints/configuration and turn-management integration.
- Confirmed OpenFace AU input, VQ-VAE/E3 facial AU prediction, optional audio, temporal chunking and TCP streaming.
- Recorded the source-level limitation that dialog acts are currently a zero placeholder and Mistral integration is pending.
- Updated SEED-0037, modern prior-art and competitor implementation audits.
- No build/run or reproduction performed.


## 2026-11-30 — Full-duplex avatar prior-art audit
- Identified FacePlex, Moshi-Face, Avatar Forcing, EvolvingAvatar, AV-Flow and BASE as direct full-duplex avatar competitors.
- Identified VideoFDB, Seamless Interaction and TurnBench as current benchmark/dataset resources.
- Added GENEA Challenge 2022 and Wolfert et al. (2024) as evaluation-method references.
- Published docs/FULL_DUPLEX_AVATAR_PRIOR_ART_v0.1.md and extended the pilot register and reference catalogue.
- Narrowed the remaining hypothesis to cross-embodiment functional equivalence for full-duplex nonverbal behaviour across heterogeneous facial rigs; novelty remains unproven.


## 2026-11-30 — Cross-temporal and interruption prior-art update
- Added CTEM (CHI 2026) as a direct counterexample to broad claims that long-term behavioural history can be linked to evolving state and moment-to-moment expression.
- Inspected Elckerlyc's 2011 doctoral dissertation for continuous-interaction requirements, fine-grained interruption, live parameter changes and timing adjustments under BML constraints.
- Expanded the modern interactive-agent prior-art assessment with CTEM, Elckerlyc and a refined semantic-continuity-under-interruption failure-case hypothesis.
- Reaffirmed that no positive novelty claim is established. The central doctoral proposal remains unchanged.
- No code was built, no experiments were performed and no systematic database search is claimed.


## 2026-11-30 — Cross-embodiment facial prior-art audit
- Added ROSE (2026), Pose-Based Facial Animation Retargeting (2026), Facial Retargeting with Automatic Range of Motion Alignment (2017), and The Impact of Avatar Retargeting on Pointing and Conversational Communication (2025).
- Narrowed the remaining candidate to full-duplex conversational facial behaviour transfer across heterogeneous rigs with preservation of communicative function, timing and perceived identity.
- Updated the full-duplex, modern prior-art, competitor and pilot search documents.


## 2026-11-30 — Direct facial-interruption prior art
- Inspected Cafaro et al. (2019), which models and perceptually evaluates multimodal nonverbal reactions to user interruptions, including facial smile/eyebrow controls, using Greta and FML/BML.
- Inspected Kim et al. (SIGGRAPH Asia 2024), which uses gesture phases and retraction transitions for interruption recovery in an LLM-driven conversational agent.
- Inspected Reidsma et al. (2011) on continuous multimodal adaptation while speaking and Crook et al. (2010) on affect-aware social-dialogue barge-in.
- Revised the candidate gap: generic interruption-aware facial reaction, gesture recovery, and continuous adaptation are established. Cross-rig communicative-function preservation under interruption remains only an unproven intersection hypothesis.
- Expanded docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md. No positive novelty claim is established.


## 2026-11-30 — ROSE cross-embodiment facial-motion prior art
- Inspected the full arXiv HTML paper for ROSE (arXiv:2611.20950, submitted 16 November 2026).
- Confirmed it learns an identity-independent shared facial-motion latent space across human, digital-human and robot observations, generates from text/audio, and maps directly to constrained robot actuators.
- This closes standalone novelty claims for shared cross-embodiment facial-motion representations and text/audio-driven execution across those embodiments.
- ROSE's inspected paper does not establish dialogue-state planning or perceptual preservation of specific communicative functions after interruption; this is only an unproven evaluation/problem intersection, not a confirmed gap.
- Expanded docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md. The doctoral proposal remains unchanged.


## 2026-11-30 — INFP and EvolvingAvatar clarification
- Added INFP (CVPR 2025) as an earlier direct full-duplex speaker/listener head-generation competitor.
- Qualified EvolvingAvatar: test-time adaptation is demonstrated on recorded audiovisual data, not a live user study with feedback from generated avatar motion.
- Added SEED-0063 to the pilot register and bibliography.


## 2026-11-30 — Pilot register expanded with interruption and cross-temporal studies
- Added SEED-0064 CTEM (CHI 2026), SEED-0065 Cafaro et al. (2022; online first 2019), SEED-0066 Kim et al. (SIGGRAPH Asia 2024), SEED-0067 Reidsma et al. (2011), and SEED-0068 Crook et al. (2010).
- Recorded the targeted queries and evidence boundaries in the pilot search log. These are exploratory discovery records, not formal systematic-review inclusions.
- Updated the CSV reference register, BibTeX bibliography and reference catalogue. The CSV now has 68 seed IDs; BibTeX has 67 entries after deduplication.
- Corrected the research assessment: interruption-aware facial reactions, gesture-phase recovery and continuous adaptation are established prior art. The remaining cross-rig communicative-function evaluation question is unproven and may be too narrow.
- No positive novelty claim is established; central doctoral proposal remains unchanged.


## 2026-11-30 — ProAct (SIGGRAPH Asia 2026) added as direct competitor
- Inspected ProAct's official project page, arXiv metadata and public implementation README.
- Confirmed its dual-system architecture combines bounded conversational memory, long-horizon social reasoning, proactive behaviour planning and continuous low-latency nonverbal motion generation on a physical humanoid.
- Added SEED-0069 to the pilot CSV, BibTeX, pilot search log and reference catalogue.
- The broad dual-timescale autonomous-agent architecture is not a defensible novelty claim. ProAct focuses on humanoid body motion rather than facial-rig semantics; any facial-specific gap remains unproven.
- The proposal remains unchanged. No code was installed or executed and no benchmark was reproduced.


## 2026-11-30 — Seed-register ID reconciliation
- A concurrent addition of DIM, DiTaiListener, MagicPose and STEER occupied SEED-0064 through SEED-0067. Renumbered the previously added CTEM, Cafaro, Kim and Reidsma records to SEED-0070 through SEED-0073; Crook remains SEED-0068 and ProAct SEED-0069.
- Repaired CSV record boundaries and verified 73 rows with unique sequential IDs SEED-0001 through SEED-0073.
- Renamed duplicate BibTeX keys and verified 72 unique BibTeX entries (the Choi metadata discrepancy remains represented by two CSV seed IDs and one deduplicated bibliography entry).
- Updated pilot log and reference catalogue accordingly.


## 2026-11-30 — Full-text competitor audit and review pivot

- Added full-text audits of STEER (2026), ROSE (2026 preprint), Zhu & Joslin (2024), and Omens et al. (2026) to the modern prior-art assessment.
- Created `docs/DIRECT_COMPETITOR_MATRIX_v0.1.md` with capabilities, evaluation, limitations, candidate dimensions, baselines and feasibility gates.
- Amended systematic literature review protocol to v0.6 with Q23–Q27 on topology-agnostic rig calibration, capability inference, constrained semantic transfer, functional validation and stylized/nonhuman characters.
- Added pilot search actions P-0011 to P-0015. They are targeted web/full-text audits, not formal scholarly database searches.
- Rejected broad agent architecture, dyadic generation, explicit gaze/head/emotion controls, shared cross-embodiment latent spaces, generic nonhuman retargeting and generic rig semantic calibration as standalone novelty claims.
- Retained topology-agnostic facial capability inference and function-preserving constrained realisation only as unproven research hypotheses.
- Recorded user's standing instruction to proceed autonomously and ask only consequential questions.
- Proposal unchanged; no code reproduction or experiments claimed.


## 2026-11-30 — TopoRig and constrained robot transfer prior art
- Added full-text audits of TopoRig (2026 preprint), Choi et al. local-patch retargeting and Schwarz et al. (2026) automated expression transfer to Ameca.
- TopoRig closes topology-agnostic FACS-conditioned facial rigging as a broad novelty claim. Choi et al. and Blanco i Ribera et al. close generic stylized semantic retargeting and range-of-motion alignment. Schwarz et al. close generic constrained actuator mapping and static/dynamic basic-emotion recognition evaluation as novelty claims.
- Added SEED-0074 and SEED-0075. Verified 75 unique CSV seed IDs and 74 unique BibTeX entries.
- Amended review protocol to v0.8 with Q32–Q34 on function-to-signal alternatives, perceptual preservation and capability-aware online multimodal arbitration. Formal database searches remain outstanding.
- Remaining candidate is dialogue-level communicative-function preservation with online facial feasibility, arbitration and context-appropriate cross-modal fallback. This is under severe prior-art pressure from Bevacqua and Axelsson et al.; no novelty claim approved.
- No proposal rewrite, code reproduction or experiment claimed.
