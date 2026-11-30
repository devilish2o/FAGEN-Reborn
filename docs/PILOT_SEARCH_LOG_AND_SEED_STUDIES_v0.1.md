# FAGEN Reborn — Pilot Search Log and Seed-Study Register

**Version:** 0.1  
**Date:** 30 November 2026  
**Status:** Exploratory web-discovery pilot only; not database-complete, not screened to full-text eligibility, and not a completed evidence matrix.

## 1. Important status statement

This pilot tested whether the protocol's search concepts retrieve relevant and potentially competing work. It used broad web discovery and publisher/academic pages. It did **not** constitute searches of Scopus, Web of Science, IEEE Xplore, ACM Digital Library or other subscription databases. Search-engine result counts are not reliable database record counts and are not reported as systematic-review totals.

The following records are seed studies for retrieval and screening. Abstract-level notes below are provisional. Full-text extraction, metadata verification and formal inclusion decisions remain outstanding.

## 2. Pilot search log

| Search ID | Source | Date | Executed query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0001 | Web scholarly discovery | 2026-11-29 | autonomous nonverbal behavior generation embodied conversational agents facial gaze head motion context-aware memory | Find behaviour planning and interaction-history systems | Retrieved 2026 surveys and relevant system leads |
| P-0002 | Web scholarly discovery | 2026-11-29 | generative nonverbal facial behavior embodied agents survey adaptive conversational context facial expression gaze 2024 2025 2026 | Identify recent surveys and taxonomies | Retrieved Nguyen et al. (2026) |
| P-0003 | Web scholarly discovery | 2026-11-29 | facial behavior planning conversational agents listener responses gaze head nod generation interaction history | Identify conversational contingency and listener behaviour | Retrieved review material and system leads |
| P-0004 | Web scholarly discovery | 2026-11-29 | cross embodiment semantic facial behavior retargeting stylized character facial animation evaluation benchmark | Identify semantic retargeting and stylised transfer | Retrieved Zhu & Joslin (2024) and Choi et al. (2024) |

**Search limitation:** these are natural-language discovery queries, not exact database-native Boolean queries. The formal database searches must be adapted to each database, saved verbatim, and accompanied by exported records and actual result counts.

## 3. Seed-study register

### SEED-0001 — Nguyen et al. (2026)

**Citation:** Nguyen, T. T. et al. (2026). “A survey on generative nonverbal facial behavior for highly realistic embodied agents.” *Intelligent Service Robotics*, 19, Article 27.  
**DOI:** https://doi.org/10.1007/s11370-025-00674-2  
**Publisher:** https://link.springer.com/article/10.1007/s11370-025-00674-2  
**Publication type:** Peer-reviewed review article (publisher classifies it as a review article).  
**Pilot relevance:** Direct / critical prior art.  
**Abstract/publisher-page observations:** Describes a perception–prediction–control architecture for nonverbal facial behaviour; covers facial representation, generative modelling and embodied platforms. Proposes a static/reactive/dynamic adaptiveness taxonomy and distinguishes explicit from implicit prediction approaches. Discusses accumulated interaction data, model-driven internal state and data-driven methods.  
**Implication:** The proposed thesis cannot claim that a decision layer, adaptiveness taxonomy, or dynamic nonverbal behaviour is itself new. The matrix must compare concrete system capabilities, state persistence, planning horizon, temporal constraints, cross-embodiment intent preservation and evaluation.  
**Outstanding:** Retrieve full text and inspect the cited primary systems, taxonomies, compatibility matrix and evaluation tables. Confirm full author list and bibliographic details from the publisher's citation export.

### SEED-0002 — Zhang et al. (2026/2027 issue)

**Citation:** Zhang, J. et al. “A systematic review of emotional nonverbal cues in embodied virtual agents for virtual environments.” *Virtual Reality*, published online 25 August 2026; Volume 31, Article 1 (2027 issue metadata).  
**DOI:** https://doi.org/10.1007/s10055-026-01457-5  
**Publisher:** https://link.springer.com/article/10.1007/s10055-026-01457-5  
**Publication type:** Systematic review.  
**Pilot relevance:** Direct for human-perception evaluation and adjacent for behaviour generation.  
**Publisher-page observations:** Reports searches across Scopus, ACM Digital Library, IEEE Xplore, Web of Science and SpringerLink; 1,066 records and 52 included studies under PRISMA. Focuses on how nonverbal cues in embodied virtual agents influence users' affective perceptions in virtual environments.  
**Implication:** A perception-focused SLR already exists and should be included as related evidence. FAGEN Reborn's review must clearly distinguish its system/architecture focus from this review's outcome focus. Do not duplicate its question or imply no systematic synthesis exists.  
**Outstanding:** Inspect the full review's protocol, date coverage, included-study list, generation-method analysis and limitations. Check online-first versus volume-year citation conventions.

### SEED-0003 — Withanage Don et al. (2026)

**Citation:** Withanage Don, D. S. et al. “Agents Through the Ages: From Early Computational Personas to Generative Social Intelligence.” *KI - Künstliche Intelligenz* (2026).  
**DOI:** https://doi.org/10.1007/s13218-026-00918-y  
**Publisher:** https://link.springer.com/article/10.1007/s13218-026-00918-y  
**Publication type:** Technical contribution / broad review.  
**Pilot relevance:** Direct context for integrated social-agent architectures; not necessarily a primary method study.  
**Publisher-page observations:** Reviews progression from scripted agents to generative multimodal social agents, including verbal and nonverbal behaviour generation, interaction mechanisms and evaluation. Discusses gaze, turn-taking, internal affect/personality models and risks arising from opaque or weakly grounded social simulation. The article names integrated systems and points to listener-motion and backchannel prediction work.  
**Implication:** The evidence review must include integrated social-agent systems, not only facial-animation papers. A behaviour planner must be compared against broader multimodal agent architectures.  
**Outstanding:** Extract relevant cited primary studies (including the cited ReNeLiB and turn-taking/backchannel work); inspect the full evaluation and limitations sections; verify full author list.

### SEED-0004 — Zhu and Joslin (2024)

**Citation:** Zhu, C.-A. & Joslin, C. (2024). “A review of motion retargeting techniques for 3D character facial animation.” *Computers & Graphics*, 123, Article 104037.  
**DOI:** https://doi.org/10.1016/j.cag.2024.104037  
**Publisher:** https://www.sciencedirect.com/science/article/pii/S0097849324001729  
**Publication type:** Survey paper.  
**Pilot relevance:** Direct for cross-character facial motion transfer.  
**Publisher-page observations:** Reviews face parameterisation, motion analysis and retargeting methods. Its abstract identifies limitations in preserving semantic information and motion intensity, particularly for non-human-like or stylised characters, and limitations in generalising target-face parameterisation across proportions.  
**Implication:** Cross-style transfer is already a researched area. FAGEN Reborn must define a stronger distinction between transferring motion and preserving communicative intent selected by an autonomous planner.  
**Outstanding:** Extract the taxonomy, character categories, evaluation methods, and limitations from the full paper.

### SEED-0005 — Choi et al. (2024)

**Citation:** Choi, Y., Lee, I., Cha, S., Kim, S., Jung, S. & Noh, J. (2024). “Deep-Learning-Based Facial Retargeting Using Local Patches.” *Computer Graphics Forum*, 44(1), e15263.  
**DOI:** https://doi.org/10.1111/cgf.15263  
**Publisher:** https://onlinelibrary.wiley.com/doi/10.1111/cgf.15263  
**Publication type:** Peer-reviewed original research article.  
**Pilot relevance:** Direct primary study for stylised-character retargeting.  
**Abstract/publisher-page observations:** Proposes a local-patch method transferring facial expressions from source performance video to a stylised 3D character. Its pipeline includes automatic patch extraction, reenactment and weight estimation. The authors state that the approach preserves semantic expression information while accommodating significant differences in facial-feature proportions.  
**Implication:** This is a concrete counterexample to any broad claim that semantic facial expression transfer to stylised characters is unsolved. The thesis must investigate whether the proposed shared representation concerns *planned conversational intent and coordinated behaviour* beyond framewise performance transfer.  
**Outstanding:** Inspect experimental baselines, target-character range, semantic evaluation and user/perceptual evidence.

### SEED-0006 — Modeling Feedback in Interaction With Conversational Agents (2022)

**Citation:** Axelsson, A. A., Buschmeier, H. & Skantze, G. (2022). “Modeling Feedback in Interaction With Conversational Agents—A Review.” *Frontiers in Computer Science*, 4. https://doi.org/10.3389/fcomp.2022.744574.  
**DOI:** https://doi.org/10.3389/fcomp.2022.744574  
**Publisher:** https://www.frontiersin.org/journals/computer-science/articles/10.3389/fcomp.2022.744574/full  
**Publication type:** Review.  
**Pilot relevance:** Supporting foundation for listener feedback, gaze and head gestures.  
**Full-text observations (29 November 2026):** The review describes Bevacqua’s multimodal feedback lexicon as rules that define core behaviours, permit additional behaviours in other modalities, and take account of which modality is currently available. It explicitly describes avoiding facial feedback when the face modality is occupied by a higher-priority behaviour, selecting a signal that does not rely on facial cues instead. It also notes that signals can be synonymous or polysemous, so communicative meaning cannot be assumed from form alone. BML is discussed as a representation for describing multimodal feedback at different abstraction levels and synchronising signals.  
**Implication:** This directly counters broad novelty claims about choosing another modality when a preferred channel is unavailable or occupied. A narrower question remains: whether explicit per-rig facial-control capability models, quantitative functional-equivalence constraints and cross-embodiment validation have been developed. The review itself highlights ambiguity between signal form and meaning, making perceptual validation essential.  
**Outstanding:** Retrieve Bevacqua (2009) primary source and inspect the exact rule formalism, availability model, modality-conflict handling and evaluation. Verify what was implemented versus proposed; extract primary studies cited in Sections 3.4–3.6.

## 4. Pilot synthesis — what this changes

The pilot already identifies several areas where novelty claims must be constrained:

1. **Nonverbal facial behaviour generation and decision architectures are established research topics.** Nguyen et al. (2026) explicitly survey perception, prediction and control, and classify adaptive behaviour systems.
2. **Systematic reviews already exist in adjacent domains.** Zhang et al. (2026 online publication) review emotional nonverbal cues and user perception in virtual environments. FAGEN Reborn needs a clearly differentiated review question.
3. **Semantic retargeting to stylised characters has concrete prior art.** Choi et al. (2024) is a direct counterexample to a broad claim that semantic expression transfer to stylised characters has not been addressed.
4. **Retargeting surveys identify unresolved generalisation and semantic-preservation problems.** These may motivate a narrower question, but do not by themselves establish the thesis gap.
5. **Conversational feedback and multimodal social-agent architectures are relevant.** The review must include listener feedback, turn-taking and integrated systems, not just face synthesis.

### Revised candidate contribution to test

The candidate contribution should be tested at the intersection of:

- an explicit and inspectable behavioural state that distinguishes persistent agent design parameters from transient interaction state;
- context-sensitive selection and scheduling of coordinated facial, gaze and head behaviours for conversational roles;
- explicit multi-timescale temporal constraints and transitions;
- a semantic action/intent representation that can be adapted to heterogeneous embodiments;
- evaluation that separates planner decision quality from motion/rendering quality and tests cross-embodiment preservation of communicative function.

This is **not yet a confirmed gap or novelty claim**. It is a sharper proposition to test against primary systems discovered through citation chasing and database searches.

## 5. Next retrieval priorities

1. Extract the full Nguyen et al. survey, especially its primary-study tables and cited adaptive/dynamic systems.
2. Retrieve the full Zhang et al. SLR and its included-study references.
3. Follow the primary system references in Withanage Don et al., especially listener motion, ReNeLiB, backchannel and turn-taking prediction.
4. Inspect Choi et al. and Zhu & Joslin for semantic transfer assumptions and evaluation.
5. Retrieve the 2025 speech-driven 3D facial animation benchmark and compare its evaluation dimensions with behavioural appropriateness and temporal coherence.
6. Only after these checks, assign stable study IDs and complete the first full-text extraction batch.

## 6. References and discovery evidence

All references above have publisher or DOI landing pages listed beside the citation. The pilot observations are based on accessible publisher-page metadata and abstracts/snippets, not a completed full-text appraisal. Bibliographic metadata, full author lists and issue details must be verified before final thesis citation.

**Current status:** 6 seed records registered; 0 formally included studies; 0 full-text extractions completed; no PRISMA counts or systematic-review conclusions claimed.

## 7. Second-pass primary-system discovery (29 November 2026)

The next search pass deliberately looked beyond face-animation synthesis for listener-response and turn-taking systems. These are potentially closer competitors to the proposed behaviour-planning layer.

### SEED-0007 — ReNeLiB (ICMI 2023)

**Citation:** Withanage Don, D. S., Müller, P., Nunnari, F., André, E. & Gebhard, P. (2023). “ReNeLiB: Real-time Neural Listening Behavior Generation for Socially Interactive Agents.” *Proceedings of the 25th ACM International Conference on Multimodal Interaction*, 507–516.  
**DOI:** https://doi.org/10.1145/3577190.3614133  
**Sources:** https://daksitha.github.io/ReNeLib/ ; https://www.dfki.de/web/forschung/projekte-publikationen/publikation/14567  
**Publication status:** Peer-reviewed conference paper; an arXiv version is also available.  
**Pilot observations:** Integrates real-time multimodal social-cue extraction, neural listening-behaviour generation and visualisation. Supports FLAME- and ARKit-based interactive agents and includes pretrained models derived from psychotherapy sessions. The toolkit explicitly targets real-time deployment and makes code/data resources available.  
**Importance:** This is a direct competing system for real-time listener behaviour generation, not merely a related facial-animation method. It already spans perception, learned behaviour generation and embodiment interfaces.  
**Potential distinction to test:** Whether it has a persistent, inspectable behavioural identity/state across sessions; whether it explicitly schedules coordinated facial/gaze/head actions over multiple timescales; whether it preserves a semantic communicative-intent representation across heterogeneous photorealistic and stylised characters; and whether it evaluates decision appropriateness separately from animation quality. Do not assume these capabilities are absent until full paper/code inspection.  
**Outstanding:** Retrieve ACM full text and inspect the underlying neural model, feature set, output representation, datasets, latency measurements, embodiment integration and evaluation.

### SEED-0008 — Real-time Generation of Various Types of Nodding (ICMI 2025)

**Citation:** Kato, K., Inoue, K., Lala, D., Ochi, K. & Kawahara, T. (2025). “Real-time Generation of Various Types of Nodding for Avatar Attentive Listening System.” *Proceedings of the 27th ACM International Conference on Multimodal Interaction*, 209–217.  
**DOI:** https://doi.org/10.1145/3716553.3750764  
**Source:** https://doi.org/10.1145/3716553.3750764  
**Publication status:** Peer-reviewed conference paper.  
**Pilot observations:** Extends voice activity projection (VAP) to predict timing and type of nodding continuously in real time, with multi-task learning for verbal backchannel prediction and pretraining on general dialogue data. Integrated into an avatar attentive-listening system. The abstract reports improved naturalness, attentiveness and facilitation ratings over a conventional always-nod-with-verbal-backchannel method.  
**Importance:** Demonstrates that real-time timing and type selection for a specific nonverbal listener behaviour is already a current research topic.  
**Potential distinction to test:** This is focused on nodding; inspect whether it handles a broader coordinated facial/gaze/head action space, persistent identity, multi-session adaptation and cross-style embodiment.  
**Outstanding:** Retrieve full paper; extract dataset, model inputs/outputs, timing metrics, baselines, study design and participant numbers.

### SEED-0009 — Active Listener (2024 preprint)

**Citation:** Ghosh, B., Li, E. & Guha, T. (2024). “Active Listener: Continuous Generation of Listener's Head Motion Response in Dyadic Interactions.” arXiv:2409.20188.  
**URL:** https://arxiv.org/abs/2409.20188  
**Publication status:** Preprint in the retrieved record; check for a later peer-reviewed version before final citation.  
**Pilot observations:** Frames continuous listener head-motion generation as a real-time task. Uses a graph-based cross-modal model to map speaker audio to listener head pose (roll, pitch, yaw), evaluated on dyadic IEMOCAP sessions. The abstract reports 4.5-degree overall error and real-time frame rate.  
**Importance:** Directly relevant to continuous listener response and head-motion generation.  
**Potential distinction to test:** The abstract describes audio-conditioned head pose; inspect whether the method includes interaction history beyond the sequence, facial/gaze coordination, explicit behavioural identity, or cross-embodiment semantic adaptation.  
**Outstanding:** Inspect full paper, exact splits and baselines, metric definitions, latency, code and publication status.

### SEED-0010 — CustomListener (CVPR 2024)

**Citation:** “CustomListener: Text-guided Responsive Interaction for User-friendly Listening Head Generation.” CVPR 2024.  
**Source:** https://openaccess.thecvf.com/content/CVPR2024/papers/Liu_CustomListener_Text-guided_Responsive_Interaction_for_User-friendly_Listening_Head_Generation_CVPR_2024_paper.pdf  
**Publication status:** Peer-reviewed conference paper.  
**Pilot observations:** Text-guided listener-head generation. The retrieved paper material describes additional annotations on ViCo and RealTalk, including emotion labels, activated facial action units and head-motion labels such as nodding/shaking.  
**Importance:** Adds semantic/text conditioning to listener-head generation; a relevant competitor for semantic control and responsive behaviour.  
**Outstanding:** Extract the full method, training and inference inputs, output space, dataset licensing, baselines, user evaluation and limitations. Do not infer persistent memory or embodiment transfer from text conditioning alone.

### SEED-0011 — LLM-driven Multimodal and Multi-Identity Listening Head Generation (CVPR 2025)

**Citation:** Lai et al. (2025). “LLM-driven Multimodal and Multi-Identity Listening Head Generation.” CVPR 2025.  
**Source:** https://openaccess.thecvf.com/content/CVPR2025/papers/Lai_LLM-driven_Multimodal_and_Multi-Identity_Listening_Head_Generation_CVPR_2025_paper.pdf  
**Publication status:** Peer-reviewed conference paper.  
**Pilot observations:** Addresses unimodal speaker input and entanglement between listener identity and response generation. Combines speaker speech content, acoustics and emotion; separates static listener identity from dynamic facial motion to enable generation across multiple listener identities without retraining.  
**Importance:** This is a significant counterexample for any broad claim that multimodal listener generation or identity-separated response synthesis is missing. It also creates a close comparison for identity control.  
**Potential distinction to test:** The paper's “multi-identity” concerns controllable listener identity in generation; this must not be conflated with a persistent behavioural identity profile that governs context-sensitive decisions over extended interaction. Inspect whether it includes history/state, explicit action scheduling, gaze and broader temporal planning, and transfer across rig styles.  
**Outstanding:** Extract the full model, identity representation, data, cross-identity protocol, temporal context, evaluation and code availability.

### SEED-0012 — “From Greta's mind to her face” (2003)

**Citation:** de Rosis, F., Pelachaud, C., Poggi, I., Carofiglio, V. & De Carolis, B. (2003). “From Greta's mind to her face: modelling the dynamics of affective states in a conversational embodied agent.” *International Journal of Human-Computer Studies*, 59(1–2), 81–118.  
**DOI:** https://doi.org/10.1016/S1071-5819(03)00020-X  
**Publication status:** Peer-reviewed journal article.  
**Pilot observations:** Describes a real-time 3D embodied agent whose affective states are dynamically activated/deactivated during dialogue and manifested through coordinated, synchronised verbal and nonverbal signals.  
**Importance:** Foundational counterexample to any assertion that internal state driving facial behaviour in a conversational embodied agent is a new idea. It also provides historical continuity with the user's original 2002-era facial-animation research environment.  
**Potential distinction to test:** Compare its affective-state model and behaviour realisation with contemporary multimodal learned planners, persistent behavioural identity, multi-timescale constraints and cross-embodiment intent preservation.  
**Outstanding:** Retrieve full paper and extract architecture, affective-state transitions, behaviour generation, timing and evaluation.

## 8. Revised interpretation after second pass

The second pass materially changes the risk assessment for novelty:

- **ReNeLiB** already integrates real-time multimodal perception, neural listening-behaviour generation, deployment and multiple face representations.
- **Kato et al. (2025)** already predict the timing and type of nodding in real time and evaluate an avatar system with human ratings.
- **Active Listener** directly generates continuous listener head motion from speaker audio.
- **CustomListener** adds text-guided responsive listener-head generation.
- **Lai et al. (2025)** combine multimodal speaker signals and separate listener identity from dynamic response generation.
- **Greta (2003)** demonstrates that dynamically changing internal affective state can drive coordinated verbal and nonverbal behaviour in a conversational embodied agent.

Consequently, none of the following can be claimed as novel in isolation: context-sensitive listener reactions, real-time neural listening behaviour, nodding prediction, continuous listener head motion, text-conditioned listener generation, multimodal listener generation, identity-conditioned motion generation, or internal affective state driving facial expression.

### More defensible candidate question

The review should now test a narrower systems-level proposition:

> Can a modular, inspectable, multi-timescale behaviour-planning architecture coordinate a broad set of conversational facial, gaze and head actions using both transient interaction context and a persistent, explicitly configurable behavioural profile, while maintaining communicative intent across substantially different avatar embodiments—and can its decision quality be evaluated independently of motion synthesis and rendering?

This remains provisional. It may need to be narrowed further or abandoned if the full-text and code-level comparison finds a system already meeting these criteria.

A useful way to operationalise the distinction is to separate:
- **agent identity configuration:** stable, explicit design parameters (not inferred human personality);
- **interaction state:** transient context, dialogue role, recent events and uncertainty;
- **behavioural policy/planner:** selection, timing, intensity, duration, interruption and transitions;
- **semantic action representation:** communicative function independent of the target rig;
- **embodiment adapter:** mapping semantic actions into the available rig and expressive range;
- **motion realiser:** frame-level synthesis/interpolation and runtime.

These are candidate architectural abstractions, not yet validated original contributions.

## 9. Updated seed-record count

- Seed records registered: 12.
- Formal eligibility decisions: 0.
- Full-text extractions completed: 0.
- Direct competing systems requiring detailed inspection: at least 6 (SEED-0007 to SEED-0011, plus the Greta architecture as foundational prior art).
- Database-complete systematic searches: not yet performed.
- PRISMA screening counts: not yet available.


## 10. First competitor full-text comparison batch (29 November 2026)

A first comparative assessment is published at `docs/FULL_TEXT_COMPETITOR_ANALYSIS_v0.1.md`.

Evidence inspected in this batch:
- **CustomListener (CVPR 2024):** main paper PDF inspected, including user-customised attributes, speaker/audio/text conditioning, Static-to-Dynamic Portrait, Past-Guided Generation, datasets and metrics. It explicitly uses past motion to maintain continuity and customised behavioural habits across segments.
- **Lai et al. (CVPR 2025):** main paper PDF inspected, including multimodal token inputs, speech-history and prior listener-response sequence, identity-disentangled VQ-VAE, datasets, ablations and reported human preference evaluation.
- **Active Listener:** arXiv full text inspected; final ICASSP 2025 publication record also checked. It generates continuous listener head pose from speaker audio and reports real-time operation.
- **Kato et al. (ICMI 2025):** arXiv full text inspected and ACM proceedings record checked. It predicts nodding timing and type using VAP and backchannel-related multi-task learning and integrates the model into an avatar system.
- **ReNeLiB (ICMI 2023):** official project page and DFKI institutional abstract inspected; full ACM paper and code audit remain outstanding.
- **Greta (2003):** publisher abstract and bibliographic record inspected; full-paper extraction remains outstanding.

The comparison identifies substantial prior art for multimodal real-time listening behaviour, text-guided customisation, past-motion continuity, multimodal listener generation, identity disentanglement, nodding timing/type prediction, and internal affective state driving coordinated verbal/nonverbal behaviour.

**Important correction to novelty framing:** "persistent memory", "temporal coherence", "identity control", "multimodal context" and "cross-avatar support" cannot be treated as wholly unexplored based on this pilot. CustomListener already uses past-guided motion for continuity and habits across segments; Lai et al. include speech history and identity disentanglement; ReNeLiB supports FLAME and ARKit. Any remaining distinction must be demonstrated through precise operational definitions and direct comparisons.

**Evidence limitations:** no supplementary/code audit completed; ReNeLiB full paper not yet extracted; Greta full text not yet retrieved. The inspected studies are not all formally screened under the review protocol. No systematic-review inclusion decisions or PRISMA counts are claimed.

**Current status:** 12 seed records registered; 6 competitor studies comparatively assessed; 0 formal eligibility decisions; 0 completed supplementary/code audits; database-complete search still outstanding.


### SEED-0013 — GLARE: Generating Listening Heads with Appropriate Reactions (2026 preprint)

**Citation:** Liao, Z., Suh, Y., Ouyang, Y., Lee, Y.-L., Tsai, Y.-H. & Yin, Z. (2026). "GLARE: Generating Listening Heads with Appropriate Reactions." arXiv:2609.40317.  
**URL:** https://arxiv.org/abs/2609.40317  
**Status:** arXiv preprint posted 30 September 2026; peer-reviewed publication status not established in this assessment.  
**Relevance:** Critical direct competitor for reaction-aware listener-head generation, event-level annotations, temporal reaction evaluation and human evaluation.

**Full-text observations:** Curates 107,149 paired speaker-audio/listener-video samples (~147 hours) from RealTalk and Seamless Interaction, with 64,557 reaction instances in six categories: nodding, head shaking, smiling, laughing, frowning and surprised. Proposes an audio-driven flow-matching transformer with prosody conditioning and temporal reaction loss. Inputs include speaker audio, audio-derived emotion/prosody, listener reference/identity context and previous audio/motion context. Metrics include R-F1, R-tIoU, R-ATD and R-FID. Human evaluation samples 100 generated videos and 165 reaction events, rated by 23 participants for naturalness, contextual appropriateness and timing plausibility.

**Important annotation qualification:** the reaction detector generates dense framewise labels from visual cues, followed by manual verification. These annotations are not equivalent to 64,557 independently hand-labelled judgements of communicative intent. The evaluation also compares predictions to reference events although the authors acknowledge that multiple reactions can be valid.

**Threat to novelty:** very high for claims that event-level reaction labels, reaction timing/type generation, reaction-specific evaluation or human assessment of reaction appropriateness are absent.

**Potential distinction to test:** explicit stable agent configuration vs transient interaction state; long-horizon interaction memory; broader coordination of gaze, blink, facial expression, head pose and turn-management actions; semantic action selection among multiple plausible responses; and intent-preserving transfer across heterogeneous photorealistic/stylised rigs. These are not confirmed gaps.

**Feasibility:** reported training uses 4× NVIDIA L40S GPUs, 650 epochs, 512×512 video, batch size 256. It is an important comparator, not an appropriate wholesale reproduction target for the initial personal-compute prototype.

**Source and full assessment:** https://arxiv.org/abs/2609.40317 ; `docs/GLARE_2026_PRIOR_ART_ASSESSMENT_v0.1.md`. Full arXiv text and appendices inspected; code audit, independent data/licence verification and peer-review status check remain outstanding.


### SEED-0014 — ARIG: Autoregressive Interactive Head Generation for Real-time Conversations (ICCV 2025)

**Citation:** Guo, Y., Liu, X., Zhen, C., Yan, P. & Wei, X. (2025). "ARIG: Autoregressive Interactive Head Generation for Real-time Conversations." ICCV 2025, 12956–12965.  
**Source:** https://openaccess.thecvf.com/content/ICCV2025/papers/Guo_ARIG_Autoregressive_Interactive_Head_Generation_for_Real-time_Conversations_ICCV_2025_paper.pdf  
**Status:** Peer-reviewed conference paper; main paper inspected.

**Demonstrated:** Frame-wise continuous autoregressive interactive head generation; dual-track user/agent and dual-modal audio/visual motion inputs; an Interactive Behaviour Understanding module with short-range summarisation and long-range context cache; a Conversation States Understanding module for speaking/listening, interruptions, feedback, waiting and thinking pauses; progressive motion prediction conditioned on context, state, audio and previous motion. Reports 31 FPS inference and trains on more than 200 hours of data with conversational-state annotations.

**Threat to novelty:** Very high for context-aware, state-aware, real-time conversational head generation and temporal continuity. This is a direct systems-level competitor.

**Potential distinction to test:** Explicit, user-configurable stable behavioural policy separated from transient conversational state; transparent semantic action scheduling; and intent-preserving adaptation across heterogeneous photorealistic/stylised rigs. These are not confirmed omissions.

### SEED-0015 — INFP: Audio-Driven Interactive Head Generation in Dyadic Conversations (CVPR 2025)

**Citation:** Zhu, Y., Zhang, L., Rong, Z., Hu, T., Liang, S. & Ge, Z. (2025). "INFP: Audio-Driven Interactive Head Generation in Dyadic Conversations." CVPR 2025, 10667–10677. DOI: https://doi.org/10.1109/CVPR52734.2025.00997.  
**Source:** https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_INFP_Audio-Driven_Interactive_Head_Generation_in_Dyadic_Conversations_CVPR_2025_paper.pdf  
**Status:** Peer-reviewed conference paper; main paper inspected.

**Demonstrated:** Unified generation of speaking and listening head behaviours without explicit role switching; dual-track audio from agent and partner; appearance-independent motion latent representation; interactive motion guider with learnable memory banks; temporal continuity using the previous 10 motion frames; multi-turn dyadic data and a reported >200-hour DyConv dataset; real-time and person-generic generation.

**Threat to novelty:** Very high for unified speaker/listener generation, learned motion memory and appearance-independent facial/head motion representation.

**Potential distinction to test:** Explicit behavioural policy/state separate from motion memory, and semantic communicative-intent preservation across different rig systems and stylised embodiments. Not a confirmed gap.

### SEED-0016 — Learning to Listen: Modeling Non-Deterministic Dyadic Facial Motion (CVPR 2022)

**Citation:** Ng, E., Joo, H., Hu, L., Li, H., Darrell, T., Kanazawa, A. & Ginosar, S. (2022). "Learning to Listen: Modeling Non-Deterministic Dyadic Facial Motion." CVPR 2022, 20395–20405.  
**Source:** https://openaccess.thecvf.com/content/CVPR2022/papers/Ng_Learning_To_Listen_Modeling_Non-Deterministic_Dyadic_Facial_Motion_CVPR_2022_paper.pdf  
**Status:** Peer-reviewed conference paper; main paper inspected.

**Demonstrated:** Multimodal speaker input (facial motion and audio), motion-audio cross-attention, VQ-VAE listener-motion representation, autoregressive generation of multiple plausible listener motion sequences, long-horizon motion generation with reduced drift, a 72-hour in-the-wild dyadic dataset and human-observer evaluation.

**Threat to novelty:** High for multimodal listener response, non-deterministic motion generation and long-horizon autoregressive listener motion.

**Potential distinction to test:** Explicit communicative action selection under persistent agent policy and semantic cross-embodiment adaptation rather than implicit sampling of a listener-motion distribution.

**Further analysis:** `docs/DYADIC_INTERACTIVE_GENERATION_PRIOR_ART_v0.1.md`.


### SEED-0017 — AgentAvatar: Disentangling Planning, Driving and Rendering for Photorealistic Avatar Agents (2023 preprint)

**Citation:** Wang, D., Dai, B., Deng, Y. & Wang, B. (2023). "Disentangling Planning, Driving and Rendering for Photorealistic Avatar Agents." arXiv:2311.17465.  
**Sources:** https://arxiv.org/abs/2311.17465 ; https://dorniwang.github.io/AgentAvatar_project/  
**Status:** arXiv preprint in the inspected record; peer-reviewed venue not verified. Main text and project page inspected.

**Demonstrated:** Explicit three-stage architecture: LLM planner, task-agnostic driving engine and neural renderer. Planner input is instruction, environment and agent profile/persona; output is detailed facial-motion text. The authors explicitly state conversation history can be appended to the agent profile as memory. The planner is evaluated on multi-turn DailyDialog and environment/persona cases. Removing memory/persona degrades planning scores.

**Threat to novelty:** Very high. Planning/driving/rendering separation, profile/persona, conversational history as memory, and text as an intermediate facial-motion control interface are already prior art.

**Potential distinction:** validated semantic preservation across genuinely heterogeneous photorealistic and stylised 3D rigs, with explicit action semantics and measurable adapter degradation. This is not a confirmed gap.

### SEED-0018 — Social Agent: Mastering Dyadic Nonverbal Behavior Generation via Conversational LLM Agents (SIGGRAPH Asia 2025)

**Citation:** Zhang, Z., Zhou, Y., Yao, H., Ao, T., Zhan, X. & Liu, L. (2025). "Social Agent: Mastering Dyadic Nonverbal Behavior Generation via Conversational LLM Agents." SIGGRAPH Asia 2025. DOI: https://doi.org/10.1145/3757377.3763879.  
**Source:** https://arxiv.org/abs/2510.04637  
**Status:** Peer-reviewed conference paper; main paper inspected.

**Demonstrated:** LLM-based Director with Scene Designer and per-round Dynamic Controller; processes scene context, prior motion, visual pose descriptions and upcoming dialogue; predicts spatial relations, gesture synchrony (imitation/nodding) and gaze with target timing; integrates suggestions and maps them to low-level motion constraints; feedback loop into a dyadic diffusion motion generator; user evaluations of human likeness, beat matching and interaction level.

**Threat to novelty:** Extremely high for LLM-driven dyadic nonverbal planning, multi-scale coordination, gaze/gesture/nodding selection, action timing, decision integration and feedback.

**Potential distinction:** a typed semantic facial-action contract and validated cross-rig adaptation to both photorealistic and stylised facial embodiments, with stable per-agent policy constraints. Not a confirmed gap.

### SEED-0019 — GenECA: A General-Purpose Framework for Real-Time Adaptive Multimodal Embodied Conversational Agents (Interspeech 2025)

**Citation:** Patapati, S., Tatineni, A. & Srinivasan, T. (2025). "GenECA: A General-Purpose Framework for Real-Time Adaptive Multimodal Embodied Conversational Agents." Interspeech 2025.  
**Source:** https://www.isca-archive.org/interspeech_2025/patapati25_interspeech.pdf  
**Status:** Peer-reviewed conference paper; full short paper inspected.

**Demonstrated:** Real-time webcam/microphone sensing; face/gaze/posture tracking; audio/paralinguistic analysis; dialogue history and cues passed to an LLM dialogue manager; LLM gesture selection or Behavior Markup Language; backchannel, facial expression, lip sync, TTS and Unity avatar rendering; modular and developer-configurable components.

**Threat to novelty:** High for modular real-time multimodal ECA architecture, conversation-history conditioning, LLM-based gesture selection and synchronized facial/gesture execution.

**Potential distinction:** explicit, portable semantic action contracts with measurable cross-rig preservation beyond a Unity rig and pre-authored animation library. Not a confirmed gap.

### SEED-0020 — Expressing Personality Through Non-verbal Behaviour in Real-Time Interaction (2021)

**Source:** https://www.frontiersin.org/journals/psychology/articles/10.3389/fpsyg.2021.660895/full  
**Status:** Peer-reviewed journal article; selected sections/abstract inspected.

**Demonstrated:** Personality-related parameters influence emotional expression and behaviour execution. Behaviour controllers generate facial expression, posture/gesture and gaze commands. A behaviour scheduler prioritises and selects among competing requests before sending commands to the animation engine.

**Threat to novelty:** Direct prior art for personality-conditioned nonverbal behaviour and priority-based scheduling across modalities.

**Potential distinction:** modern multimodal, context-aware and cross-embodiment implementation with explicit, validated action semantics. Not a confirmed gap.

**Further analysis:** `docs/LLM_BEHAVIOUR_PLANNING_AND_PERSONALITY_PRIOR_ART_v0.1.md`.


### SEED-0021 — A Facial Motion Retargeting Pipeline for Appearance Agnostic 3D Characters (2024)

**Citation:** Zhu, C. & Joslin, C. (2024). "A Facial Motion Retargeting Pipeline for Appearance Agnostic 3D Characters." *Computer Animation and Virtual Worlds*, 35(6), e70001. DOI: https://doi.org/10.1002/cav.70001.  
**Sources:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11653099/ ; https://onlinelibrary.wiley.com/doi/full/10.1002/cav.70001  
**Status:** Peer-reviewed journal article; full-text indexed content inspected.

**Demonstrated:** FACS/muscle activation interpretation and anatomy-inspired transferable muscle rig for semantic retargeting across human, human-like and nonhuman characters. Reports 35 FPS on consumer-level PC once capture and rig setup are complete.

**Limitations:** shared-topology/template registration; manual patch-specific scalars; highly stylised or animal-like faces can be difficult to normalise; some actions are not captured from marker-based mocap.

**Threat to novelty:** High for appearance-agnostic semantic expression transfer.

### SEED-0022 — Deep-Learning-Based Facial Retargeting Using Local Patches (2025)

**Citation:** Choi, Y., Lee, I., Cha, S., Kim, S., Jung, S. & Noh, J. (2025). "Deep-Learning-Based Facial Retargeting Using Local Patches." *Computer Graphics Forum*, 44(1), e15263. DOI: https://doi.org/10.1111/cgf.15263.  
**Sources:** https://doi.org/10.1111/cgf.15263 ; https://diglib.cgv.tugraz.at/items/c006c775-7b18-4209-acc7-62da0f218af2  
**Status:** Peer-reviewed journal article; abstract and repository metadata inspected.

**Demonstrated:** Semantic local-patch facial retargeting from source performance video to stylised 3D characters with significant facial-proportion differences.

**Threat to novelty:** High for semantic expression transfer to stylised characters.

### SEED-0023 — FreeAvatar / Expression-driven Multi-avatar Animator (SIGGRAPH Asia 2024)

**Source:** https://asia.siggraph.org/2024/presentation/?id=papers_891&sess=sess117  
**Status:** Official conference technical-paper abstract inspected; full paper not yet extracted.

**Demonstrated at abstract level:** Maps expressive semantics to facial controls for 3D avatars, maintains expression consistency with perceptual constraints, and uses dynamic identity injection for shared training across multiple avatars.

**Threat to novelty:** High for multi-avatar semantic expression transfer. Full paper and implementation require inspection.

### SEED-0024 — Improving Facial Rig Semantics for Tracking and Retargeting (2026)

**Citation:** Omens, D., Thurman, A., Yu, J. & Fedkiw, R. (2026). "Improving Facial Rig Semantics for Tracking and Retargeting." *Computer Graphics Forum*, e70417. DOI: https://doi.org/10.1111/cgf.70417.  
**Sources:** https://face-calibration.github.io/ ; https://doi.org/10.1111/cgf.70417  
**Status:** Peer-reviewed journal article; official project page and publisher abstract inspected.

**Demonstrated:** Calibrates facial rigs using expression sequences and regularisers, then fine-tunes tracking to produce semantically meaningful controls across different capture conditions, trackers and rig frameworks.

**Threat to novelty:** High for semantic calibration and retargeting across rig frameworks.

**Further analysis:** `docs/CROSS_EMBODIMENT_FACIAL_SEMANTICS_PRIOR_ART_v0.1.md`.


## 4. Targeted second-pass discovery log (29 November 2026)

These are targeted scholarly web-discovery queries used to identify additional cross-embodiment facial-transfer work. They are not exports from Scopus, Web of Science, ACM DL or IEEE Xplore; no database result counts are inferred.

| Search ID | Source | Date | Executed query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0005 | Scholarly web discovery | 2026-11-29 | ("semantic action" OR "communicative intent") facial animation avatar retargeting rig behaviour planning | Test whether intent-level action semantics are already mapped across avatar rigs | No definitive integrated planner-to-rig match found in this query; several retargeting papers surfaced |
| P-0006 | Scholarly web discovery | 2026-11-29 | "Neural Face Skinning for Mesh-agnostic Facial Expression Cloning" full text method dataset code | Inspect mesh-agnostic expression transfer and reproducibility | Eurographics 2025 paper, supplementary PDF and official GitHub repository found |
| P-0007 | Scholarly web discovery | 2026-11-29 | "A new blendshape-based retargeting for 3D facial expression" authors journal 2025 | Identify recent blendshape-based cross-avatar transfer | Lee et al. (2025) full text and dataset description surfaced |
| P-0008 | Scholarly web discovery | 2026-11-29 | embodied conversational agent behaviour markup language BML facial animation gaze planning scheduler | Search for established behaviour-control languages and scheduling frameworks | Search results insufficient to verify a specific new source in this pass; targeted BML literature search remains open |

### SEED-0025 — Neural Face Skinning for Mesh-agnostic Facial Expression Cloning (Eurographics 2025)

**Citation:** Cha, S., Yoon, S., Seo, K. & Noh, J. (2025). "Neural Face Skinning for Mesh-agnostic Facial Expression Cloning." *Computer Graphics Forum*, 44(2), e70009. DOI: https://doi.org/10.1111/cgf.70009.  
**Sources:** https://chacorp.github.io/nfs-page/ ; https://diglib.eg.org/items/3866255f-fb19-4bd6-9d7b-d0ec2f8926db ; https://github.com/chacorp/NFS  
**Status:** Peer-reviewed Eurographics 2025 paper; official project page, repository and proceedings record inspected.

**Demonstrated:** Direct expression retargeting between face meshes with different shapes and mesh structures. Uses global identity/expression codes, per-vertex skinning weights and local deformation decoding. Demonstrates expression cloning on stylised face meshes and inverse rigging into an ICT/FACS-based expression code.

**Important limitations and reproducibility notes:** The project page reports that editability is tied to ICT blendshapes and does not handle head pose/neck motion; skinning-weight prediction can be inaccurate for shapes far outside the training distribution; temporal jitter is observed and a temporal module is suggested as future work. The official repository exists but its README marks installation/inference/data preparation/evaluation/pretrained weights as incomplete or TODO, and requires substantial external assets. Do not treat repository presence as turnkey reproducibility.

**Threat to novelty:** Very high for mesh-agnostic facial expression cloning and expression transfer to stylised meshes. The reported temporal jitter and lack of head/neck controls may be relevant limitations for a future integrated system, but do not by themselves establish a novel gap.

### SEED-0026 — A new blendshape-based retargeting for 3D facial expression (2025)

**Citation:** Lee, S., Lee, H.-B., Jang, Y.-W., Kim, J.-W. & Seo, Y.-H. (2025). "A new blendshape-based retargeting for 3D facial expression." *International Journal of Computers and Applications*, 47(12), 1007–1020. DOI: https://doi.org/10.1080/1206212X.2025.2571553.  
**Sources:** https://www.tandfonline.com/doi/full/10.1080/1206212X.2025.2571553 ; https://doi.org/10.1080/1206212X.2025.2571553  
**Status:** Peer-reviewed journal article; full article text inspected.

**Demonstrated:** A graph-convolutional variational autoencoder encodes 3D facial deformation features and predicts 51 Apple ARKit blendshape coefficients. The authors report transfer to avatars with compatible blendshapes, and use FLAME in additional experiments. Their custom data includes 10 Korean speakers with 52 blendshapes per person; they also report use of FLAME, COMA, ARKit Face and an AI-Hub speech-based 3D talking-face dataset. Runtime is reported as 66 FPS on an RTX 4090.

**Threat to novelty:** High for avatar-independent expression transfer into standard blendshape interfaces and production-engine compatibility. This method's output is a fixed blendshape coefficient vector, so it does not establish autonomous conversational action selection or arbitrary rig adaptation.

**Verification note:** The publisher page reports online publication on 1 December 2025, despite the article being listed in the 2025 volume. Preserve the publisher's online-first date and issue metadata accurately.

### RESOURCE-0001 — Neural Face Skinning code and reproducibility audit lead

This is a linked implementation record for SEED-0025 rather than a separate scientific study.

**Official repository:** https://github.com/chacorp/NFS  
**License:** GPL-3.0 shown by the repository.  
**Status:** Repository existence and README inspected; implementation not installed or executed.

**Observed availability:** Repository README lists dependencies and Docker/CUDA environment, requires ICT and NFR assets, and lists several items (including evaluation, custom dataloader and pretrained checkpoints) as TODO/not yet uploaded in the inspected repository state. It mentions training on ICT and Multiface data. The paper/project page also provides supplementary material through the Eurographics Digital Library.

**Implication:** Code availability must be coded separately from reproducibility. A public repository may still lack required weights, complete data preparation, evaluation scripts or licensed datasets. FAGEN Reborn should audit these elements individually before selecting NFS as an executable baseline.



## 5. BML / SAIBA / behaviour-realisation discovery (29 November 2026)

Targeted scholarly and standards discovery. Queries were run through general scholarly web discovery, not database exports. Search results were followed by inspection of the BML 1.0 PDF, official SmartBody documentation, the Greta public repository and the cited papers/pages. These records are pilot seeds, not formal included studies.

| Search ID | Date | Executed query | Purpose | Outcome |
|---|---|---|---|---|
| P-0009 | 2026-11-29 | SAIBA framework Behavior Markup Language BML Function Markup Language seminal paper virtual humans facial animation | Identify intent/behaviour/realisation standards | Kopp et al. (2006), SAIBA and BML 1.0 standard identified |
| P-0010 | 2026-11-29 | SmartBody behavior realization system BML virtual humans scheduler facial gaze gesture paper | Inspect established realiser, scheduler and retargeting | SmartBody paper and official platform documentation inspected |
| P-0011 | 2026-11-29 | BEAT behavior expression animation toolkit multimodal behavior generation facial animation | Identify pre-SAIBA contextual behaviour generation | Cassell & Bickmore (2001) and official project overview identified |
| P-0012 | 2026-11-29 | Greta embodied conversational agent BML behavior realization facial expressions gaze scheduler | Inspect an established and actively evolving ECA platform | Greta paper, documentation and public repository inspected |
| P-0013 | 2026-11-29 | Elckerlyc flexible multimodal behaviour plan realizer virtual humans scheduling constraints | Test whether flexible/incremental realisation is already established | Elckerlyc flexible-plan work identified |
| P-0014 | 2026-11-29 | graceful degradation avatar animation behaviour capability rig semantic action alternative realization | Search for capability-aware alternative action realisation | No conclusive integrated solution established; search must continue in ECA, robotics, HCI and animation literature |

### SEED-0027 — Towards a Common Framework for Multimodal Generation: The Behavior Markup Language (2006)

**Citation:** Kopp, S. et al. (2006). “Towards a Common Framework for Multimodal Generation: The Behavior Markup Language.” DOI: https://doi.org/10.1007/11821830_17.  
**Sources:** https://vgl.ict.usc.edu/bibtexbrowser.php?bib=ICT.bib&key=kopp_towards_2006 ; BML 1.0 standard https://repository.cs.ru.is/attachments/download/843/bml-standard-1.pdf  
**Status:** Foundational peer-reviewed framework paper and standards document; BML 1.0 PDF inspected.

**Demonstrated:** SAIBA separates intent planning, behaviour planning and behaviour realisation. FML represents communicative intent independently of physical behaviour; BML represents physical behaviours and synchronisation. The standard defines realiser feedback, unsupported-core-behaviour warnings/exceptions and extension mechanisms. Description extensions may fall back to the core description when unsupported.

**Critical distinction:** BML's extension fallback is not evidence that a realiser chooses a different action to preserve communicative function. BML explicitly leaves communicative intent outside its own concern.

**Threat to novelty:** Very high for modular planning/realisation architecture, synchronisation, feedback and basic fallback. The semantic-substitution question remains open, not proven absent.

### SEED-0028 — BEAT: The Behaviour Expression Animation Toolkit (2001)

**Citation:** Cassell, J. & Bickmore, T. (2001). “BEAT: The behaviour expression animation toolkit.” SIGGRAPH 2001, pp. 477–486.  
**Sources:** https://www.media.mit.edu/projects/beat-the-behavior-expression-animation-toolkit/overview/ ; https://iris.landsbokasafn.is/en/publications/beat-the-behaviour-expression-animation-toolkit/  
**Status:** Peer-reviewed conference work; official project overview and bibliographic record inspected.

**Demonstrated:** Linguistic and contextual analysis of text generates synchronised nonverbal behaviours and speech. The toolkit was designed to integrate with systems assigning personality profiles, motion characteristics, scene constraints and animation styles.

**Threat to novelty:** High for context-driven nonverbal behaviour generation and integration with personality/style configuration. Its architecture and modalities differ from a modern multimodal autonomous agent.

### SEED-0029 — SmartBody: Behavior Realization for Embodied Conversational Agents (2008)

**Citation:** Thiebaux, M. et al. (2008). “SmartBody: Behavior Realization for Embodied Conversational Agents.”  
**Sources:** https://www.khoury.northeastern.edu/home/marsella/publications/pdf/smartbody08.pdf ; official platform https://smartbody.ict.usc.edu/about  
**Status:** Peer-reviewed paper and official platform documentation inspected.

**Demonstrated:** BML realisation, scheduling, synchronisation and mapping to motion controllers. Official platform documentation lists online retargeting, autorigging/autoskinning and runtime behaviour transfer among characters.

**Threat to novelty:** Very high for generic BML realisation, scheduling and character behaviour transfer. The precise semantic assumptions and capability representation of behaviour transfer require code-level inspection.

### SEED-0030 — Greta: an interactive expressive ECA system (2009; platform updated 2025)

**Citation:** Niewiadomski, R., Bevacqua, E., Mancini, M. & Pelachaud, C. (2009). “Greta: an interactive expressive ECA system.” DOI: https://doi.org/10.1145/1558109.1558314.  
**Sources:** https://doi.org/10.1145/1558109.1558314 ; https://github.com/isir/greta ; https://greta-github.readthedocs.io/  
**Status:** Peer-reviewed system paper, current public repository and documentation inspected.

**Demonstrated:** SAIBA-based multimodal ECA with gaze, head/torso movement, facial expression and gesture. The public repository records a 2025 Greta 2.0 release with parallel SAIBA and neural frame-by-frame pipelines, LLM integration, VAP-based turn management, VAD-based backchanneling and MODIFF-8 facial-expression generation. NVBG and incremental realisation are also documented.

**Threat to novelty:** Very high for an integrated ECA combining traditional behaviour planning with modern LLM/neural components. Greta should be a direct system-level competitor and possible implementation reference. Its current main branch is GPL-3.0; the separate historical LGPL branch and all dependencies/assets require license review.

### SEED-0031 — Elckerlyc and flexible multimodal behaviour realisation

**Citation / source:** “Behavior Generation for Interpersonal Coordination with Virtual Humans: On Specifying, Scheduling and Realizing Multimodal Virtual Human Behavior.” University of Twente research record: https://research.utwente.nl/en/publications/behavior-generation-for-interpersonal-coordination-with-virtual-h/  
**Status:** Institutional publication record and abstract-level evidence inspected; full-text implementation audit outstanding.

**Demonstrated:** A flexible multimodal plan representation that can be modified during execution while retaining timing constraints and naturalness constraints, in contrast to rigid plans with fixed timestamps.

**Threat to novelty:** High for incremental replanning, interruptibility and flexible scheduling. It does not, from the evidence inspected, establish communicative-function-preserving substitution for unavailable target-rig controls.

### Linked prior-art assessment

Detailed synthesis: `docs/BML_SAIBA_AND_BEHAVIOUR_REALISATION_PRIOR_ART_v0.1.md`.

**Updated pilot seed count: 31 records.** This count includes papers, standards and platform records in the pilot register; it is not a count of formally included peer-reviewed studies. Eligibility screening and formal included-study count remain zero. No PRISMA counts are available.


## 6. Additional prior-art search: communicative function and adaptive realisation (29 November 2026)

| Search ID | Date | Executed query | Purpose | Outcome |
|---|---|---|---|---|
| P-0015 | 2026-11-29 | "communicative function" alternative nonverbal behavior realization embodied conversational agent avatar | Test whether communicative functions already map to alternative signals | BodyChat (1999) and EVA framework (2014) identified |
| P-0016 | 2026-11-29 | "behavior substitution" embodied conversational agent facial expression gaze gesture | Search for explicit behaviour substitution | No conclusive exact match; broader terminology required |
| P-0017 | 2026-11-29 | capability-aware avatar animation facial rig behavior planning action mapping | Search for rig-capability-conditioned planning | No conclusive integrated match in this pass |
| P-0018 | 2026-11-29 | FACS communicative intent retargeting alternative facial expression rig | Search for function-preserving face-control alternatives | No conclusive exact match; semantic mappings and retargeting prior art surfaced |
| P-0019 | 2026-11-29 | BML realizer unsupported behavior fallback alternative realization communicative intent | Verify failure/fallback semantics | BML failure rules specify drop + warning for unsupported behaviours/constraints; description-extension fallback is separate |

### SEED-0032 — Fully Embodied Conversational Avatars: Making Communicative Behaviors Autonomous (1999)

**Citation:** Cassell, J. & Vilhjálmsson, H. (1999). “Fully Embodied Conversational Avatars: Making Communicative Behaviors Autonomous.” *Autonomous Agents and Multi-Agent Systems*, 2, 45–64.  
**Source:** https://secom.ru.is/publications/AAMASJournal1999.pdf  
**Status:** Full text inspected.

**Demonstrated:** Distinguishes conversational phenomena from communicative behaviours, with a layered mapping from events to conversational phenomena, then to one or more visible signals and animated geometry. Examples include feedback via gaze + nod and giving the floor via gaze + raised eyebrows followed by silence. Evaluates autonomous avatar communicative behaviour.

**Threat to novelty:** Very high for function-level representation and function-to-signal composition. Cross-rig capability-aware alternative selection is not demonstrated by the inspected text, but must be searched elsewhere.

### SEED-0033 — Describing and Animating Complex Communicative Verbal and Nonverbal Behavior Using Eva-Framework (2014)

**Citation:** Mlakar, I., Kačič, Z. & Rojc, M. (2014). “Describing and Animating Complex Communicative Verbal and Nonverbal Behavior Using Eva-Framework.” DOI: https://doi.org/10.1080/08839514.2014.905819.  
**Source:** https://www.tandfonline.com/doi/full/10.1080/08839514.2014.905819  
**Status:** Publisher abstract inspected; full text blocked in this pass.

**Demonstrated in the indexed abstract:** Motion templates can be guidelines rather than fixed motions. Different agents' features can affect expressive dimensions and even the core composition of behaviours. Templates can be adjusted to expressive features/personality, and the shape/dynamics of nod and gaze can be fine-tuned for different communicative functions and affective conditions.

**Threat to novelty:** High to very high for agent-dependent expressive adaptation and function-conditioned changes to behaviour composition. Full-text review is mandatory before drawing conclusions about explicit rig capability and cross-embodiment semantic preservation.

### SEED-0034 — AsapRealizer BML/BMLA implementation documentation

**Source:** https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/BML  
**Status:** Public implementation documentation inspected; not a separate peer-reviewed study.

**Demonstrated:** Extensions to BML synchronisation, physical controllers, procedural animation, transition animations and face bindings that map lexemes to different face units, including MPEG-4 and morph controls. Documentation reports partial BML 1.0 conformance in the inspected snapshot.

**Threat to novelty:** High for the generic concept of mapping abstract facial lexemes to different control systems. Does not, from the documentation inspected, establish the full proposed capability-aware alternative-action selection and evaluation.

### Consequence

The pilot register now contains **34 records** (papers, standards and implementation records). This is not a count of formally included peer-reviewed studies. Formal screening and PRISMA counts remain unavailable. The focused assessment is in `docs/BML_SAIBA_AND_BEHAVIOUR_REALISATION_PRIOR_ART_v0.1.md`.


## Reference register clarification

The reference library is published in `references/`. There are 34 seed IDs but 33 unique DOI/title-level works because SEED-0005 and SEED-0022 identify the same Choi et al. paper (DOI 10.1111/cgf.15263) with conflicting 2024/2025 year metadata. Both discovery records are retained for traceability. The Neural Face Skinning code audit is RESOURCE-0001, not a separate seed publication.


### SEED-0035 — Realizing Multimodal Behavior: Closing the gap between behavior planning and embodied agent presentation (2010)

**Citation:** Kipp, M., Heloir, A., Schröder, M. & Gebhard, P. (2010). “Realizing Multimodal Behavior: Closing the gap between behavior planning and embodied agent presentation.” *Proceedings of the 10th International Conference on Intelligent Virtual Agents (IVA 2010)*, Philadelphia, 57–63. Publisher: https://www.dfki.de/web/forschung/projekte-publikationen/publikation/5213
**Full-text source:** https://www.dfki.de/fileadmin/user_upload/import/5213_kipp_etal2010.pdf
**Publication type:** Peer-reviewed conference paper.
**Pilot relevance:** Direct prior art for abstract behaviour representation, realisation planning, cross-platform semantics and timing constraints.
**Full-text observations (29 November 2026):** The paper distinguishes abstract BML behaviour specifications from executable presentation scripts. It explains that a gaze behaviour can be specified independently of whether it is realised by eye movement, head turn, upper-body movement or whole-body repositioning. It introduces a realization-planning stage between behaviour planning and presentation, a behaviour lexicon, EMBRScript presentation control and formal timing-constraint solving. Reactive behaviours can bypass higher-level planners and directly control presentation.
**Implication:** A generic semantic action layer with embodiment-specific realisation is not novel by itself. A possible remaining distinction would need to concern explicit facial-rig capability descriptors, optimisation over feasible facial realisations, quantified preservation of a specified communicative function, and evaluation across deliberately heterogeneous facial rigs. These are hypotheses requiring further prior-art search, not established gaps.
**Outstanding:** Inspect the behaviour lexicon and realisation planner implementation; determine whether unavailable/unsupported controls are handled explicitly or only manually authored. Compare with BML realisers, Greta, SmartBody, EVA, AsapRealizer and Bevacqua’s feedback lexicon.


### SEED-0036 — Computational model of listener behavior for Embodied Conversational Agents (2009)

**Citation:** Bevacqua, E. (2009). *Computational model of listener behavior for Embodied Conversational Agents*. PhD thesis. The 2022 review cites the thesis as Université Paris; the thesis front matter lists Université Paris 8 and Università degli Studi di Roma "La Sapienza".  
**Full-text source:** https://paris8-omekas.s3.nl-ams.scw.cloud/original/b7bff0431aef136d75aa95904c42c3f65e2a170e.pdf  
**Publication type:** Doctoral dissertation.  
**Pilot relevance:** Critical direct prior art for autonomous listener behaviour, communicative-function planning, agent-specific modality preference, multimodal signal selection, resource conflicts and cross-embodiment adaptation.  
**Full-text observations (29 November 2026):** The thesis defines a backchannel lexicon and a Listener Intent Planner. Its agent baseline encodes per-modality preference (face, head, gaze, gesture, torso) and expressive parameters; a dynamicline combines baseline and current communicative intention. The behaviour planner enumerates signal combinations, rejects combinations that violate mandatory signals or logic rules, ranks the remaining combinations using modality preference, and emits BML. The realiser synchronises behaviours and resolves conflicts among signals using the same modality. The system is SAIBA-compliant and outputs MPEG-4 FAP/BAP animation for Greta. It is also connected to an AIBO robot: the same BML-level signal is mapped to robot mechanics, with an explicit example in which a requested smile is represented by tail wagging, ear movement and lights because AIBO has limited facial expressivity. The thesis describes this AIBO mapping as ad hoc.  
**Implication:** This is a very strong counterexample to broad claims of autonomous communicative behaviour planning, agent-specific modality preferences, multimodal alternative selection, modality conflict resolution, or transfer of communicative signals to a differently embodied platform with limited facial expression. The only potentially defensible remaining distinction is whether FAGEN Reborn can automate and generalise the capability model and mapping process for heterogeneous facial rigs, rather than relying on hand-authored signal rules and ad hoc embodiment mappings, and whether it can empirically validate function preservation across many rigs. This distinction remains unproven.  
**Outstanding:** Inspect the complete backchannel lexicon, selection rules, source code and AIBO mapping; determine whether the ad hoc mapping is exhaustive or extensible; compare the 2009 implementation with current Greta, BML and retargeting systems; inspect the thesis's perception experiments and limitations.  


## 11. Modern interactive-agent prior-art discovery (30 November 2026)

### Search log additions

| Search ID | Source | Date | Executed query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0020 | Scholarly web discovery and primary project pages | 2026-11-30 | 2025 2026 conversational embodied agent nonverbal behavior planning long-term interaction memory temporal coherence facial expression turn-taking Greta 2.0 | Find modern integrated interactive-agent competitors | Identified Greta 2.0/2.1, Social Agent, GenECA, SCORE, MindFlow and Echo as close competitors; several primary full texts inspected. |
| P-0021 | Scholarly web discovery and proceedings | 2026-11-30 | 2024 2025 2026 virtual agent behavioural identity personality consistency nonverbal facial behaviour across repeated interactions avatar user study | Test whether persistent persona and cross-session behavioural consistency are open research gaps | Identified Sonlu et al. (2021), RealAct (2021), joint personality-emotion framework (2025), earlier global-coherence work and a 2026 identity-continuity thesis. |
| P-0022 | Scholarly web discovery and primary papers | 2026-11-30 | uncertainty calibration abstention embodied conversational agent nonverbal behavior generation facial expression planning ambiguous multimodal input | Test uncertainty-aware behaviour as a possible contribution | Identified RUTH (2007), UIST 2024 nonverbal uncertainty generation and additional work on uncertainty communication. This is not a novel direction by itself. |

### SEED-0037 — Greta 2.0: Social Interactive Agent system, optimized for neural network integration

**Citation:** Saga, T., Galland, L., Younsi, N. & Pelachaud, C. (2025). *Proceedings of the 25th ACM International Conference on Intelligent Virtual Agents*. DOI: https://doi.org/10.1145/3717511.3747082.  
**Evidence:** Abstract and current public repository README inspected.  
**Finding:** Greta 2.0 integrates SAIBA and neural frame-by-frame behaviour generation, ASR, LLM, VAP turn management, VAD backchannels and MODIFF-8 facial expression generation. Current repository documentation describes Greta 2.1 with Sam VAP and MODIFF VQ-VAE continuous facial dynamics.  
**Implication:** Hybrid symbolic/neural conversational behaviour, LLM integration, turn-taking and neural facial generation are not novel as a general architecture.  
**Outstanding:** Full paper and current Greta 2.1 runtime audit.

### SEED-0038 — Social Agent: Mastering Dyadic Nonverbal Behavior Generation via Conversational LLM Agents

**Citation:** Zhang, Z. et al. (2025). *SIGGRAPH Asia 2025 Conference Papers*. DOI: https://doi.org/10.1145/3757377.3763879. https://arxiv.org/abs/2510.04637  
**Evidence:** Full arXiv text and project page inspected.  
**Finding:** LLM Director reasons about conversational phases and social intentions, controls a dual-person diffusion generator, and periodically observes interlocutors to infer intentions and update nonverbal behaviour in a feedback loop.  
**Implication:** LLM-guided social behaviour planning and continuous multimodal feedback are established.  
**Outstanding:** Code release status and full reproduction audit.

### SEED-0039 — MindFlow: Harmonizing Cognitive Semantics and Acoustic Dynamics for Facial Animation Generation in Dyadic Conversations

**Citation:** Chen, H. et al. (2026). ECCV 2026; arXiv:2606.27779. https://arxiv.org/abs/2606.27779  
**Evidence:** Full arXiv text inspected; project page identified.  
**Finding:** Chunk-level audio semantics, a streaming Chain-of-State that aggregates historical chunks for temporal consistency, and high-frequency audio-conditioned facial motion with speaking/listening-aware gating.  
**Implication:** Context-aware evolving facial state and temporally coherent streaming facial animation are not safe novelty claims.  
**Outstanding:** Verify final proceedings metadata, code/data and compute.

### SEED-0040 — How Does a Virtual Agent Decide Where to Look? Symbolic Cognitive Reasoning for Embodied Head Rotation

**Citation:** Hwang, J. et al. (2025). *SIGGRAPH Asia 2025 Conference Papers*. DOI: https://doi.org/10.1145/3757377.3763849. https://arxiv.org/abs/2508.08930  
**Evidence:** Full arXiv text inspected.  
**Finding:** SCORE derives cognitive drivers from a VR study, uses VLM/LLM reasoning for time-stamped head-pose plans, retains bounded context memory and validates planned actions online.  
**Implication:** Cognitive context-aware head planning, memory and online validation are established.  
**Outstanding:** Supplementary, code and evaluation audit.

### SEED-0041 — GenECA: A General-Purpose Framework for Real-Time Adaptive Multimodal Embodied Conversational Agents

**Citation:** Patapati, S., Tatineni, A. & Srinivasan, T. (2025). *Interspeech 2025*, pp. 3541–3542. https://www.isca-archive.org/interspeech_2025/patapati25_interspeech.pdf  
**Evidence:** Full paper and ISCA archive page inspected.  
**Finding:** Multimodal audio/video sensing, dialogue history, LLM dialogue management and real-time synchronized speech, gestures and backchannel facial animation.  
**Implication:** A general context-aware real-time multimodal ECA framework is already explicitly proposed.  
**Outstanding:** Implementation, data, baselines and user-study audit.

### SEED-0042 — Echo: Enhancing Conversational Behavior Generation via Hierarchical Semantic Comprehension with Large Language Models

**Citation:** Xue, H., Fan, Y., Wang, X. & Wu, Z. (2025). *SIGGRAPH Asia 2025 Conference Papers*. DOI: https://doi.org/10.1145/3757377.3763998.  
**Evidence:** Bibliographic and venue records inspected; full paper not retrieved.  
**Finding:** Close LLM-based hierarchical semantic conversational behaviour-generation competitor.  
**Implication:** No novelty claim around hierarchical LLM semantic comprehension until full comparison is complete.  
**Outstanding:** Retrieve full text, inspect method, datasets, baselines, evaluation and code.

### SEED-0043 — A Joint Personality-Emotion Framework for Personality-Consistent Conversational Agents

**Citation:** Kovacevic, N., Holz, C., Gross, M. & Wampfler, R. (2025). *Proceedings of the 25th ACM International Conference on Intelligent Virtual Agents*, Article 12, pp. 1–9. DOI: https://doi.org/10.1145/3717511.3747070.  
**Evidence:** Publisher full text inspected.  
**Finding:** P-GEM warps valence-arousal emotion space using personality traits to modulate emotion trajectories over time; reports a measurable personality-consistency/emotion-adherence trade-off.  
**Implication:** Personality-consistent emotional trajectories in conversational agents are already directly addressed.  
**Outstanding:** Inspect supplementary and human-perception validation; determine whether the model drives nonverbal facial behaviour.

### SEED-0044 — Natural Expression of a Machine Learning Model's Uncertainty Through Verbal and Non-Verbal Behavior of Intelligent Virtual Agents

**Citation:** Schmidt, S., Rolff, T., Voigt, H., Offe, M. & Steinicke, F. (2024). *UIST 2024*, Article 130, pp. 1–15. DOI: https://doi.org/10.1145/3654777.3676454.  
**Evidence:** Abstract and bibliographic metadata inspected; full paper not retrieved.  
**Finding:** Collects and annotates verbal/nonverbal uncertainty cues, transfers them to virtual-agent videos, and trains a model to generate uncertainty behaviour.  
**Implication:** Nonverbal uncertainty communication and learned uncertainty expression are not novel.  
**Outstanding:** Full-paper inspection of cues, datasets, model and evaluation.

### SEED-0045 — Understanding RUTH: Creating Believable Behaviors for a Virtual Human under Uncertainty

**Citation:** Oh, I. & Stone, M. (2007). In *Digital Human Modeling*, pp. 443–452. DOI: https://doi.org/10.1007/978-3-540-73321-8_51.  
**Evidence:** Full paper PDF and proceedings metadata located; detailed evaluation extraction pending.  
**Finding:** Implements facial/nonverbal cues for different levels of uncertainty on the RUTH ECA and evaluates human recognition of uncertainty levels.  
**Implication:** Uncertainty expression through facial/nonverbal behaviour predates current LLM systems.  
**Outstanding:** Extract full signal inventory, annotations, experimental design and limitations.

### SEED-0046 — One soul, many forms: the impact of identity continuity on rapport, emotional connectedness, and credibility in virtual agents

**Citation:** Jin, Y. (2026). Master's thesis, University of Canterbury. DOI: https://doi.org/10.26021/16462.  
**Evidence:** Institutional abstract and metadata inspected; full thesis not inspected.  
**Finding:** A between-subjects VR study with 26 participants compares continuity of one agent identity across changing forms with discontinuous identities, reporting higher rapport, emotional connectedness and credibility for identity continuity.  
**Implication:** Cross-embodiment identity continuity is an existing research topic; any new contribution must isolate a genuinely unaddressed nonverbal-behaviour layer.  
**Outstanding:** Read the full thesis and determine whether facial/head behaviour continuity was measured.

### SEED-0047 — A Conversational Agent Framework with Multi-modal Personality Expression

**Citation:** Sonlu, S., Güdükbay, U. & Durupinar, F. (2021). *ACM Transactions on Graphics*, 40(1), Article 7. DOI: https://doi.org/10.1145/3439795.  
**Evidence:** Institutional/publisher abstract inspected.  
**Finding:** Multimodal personality expression using OCEAN traits, including facial expression, body movement and verbal behaviour.  
**Implication:** Personality-conditioned facial/body expression and multimodal personality representation are established.  
**Outstanding:** Full-paper review, control architecture and temporal consistency evaluation.

## 12. Updated pilot accounting and interpretation

The CSV now contains 47 seed IDs (SEED-0001 through SEED-0047, with one duplicated DOI/title record retained for traceability). The deduplicated BibTeX file contains 46 bibliographic works. These remain pilot seed records, not formally screened included studies.

The modern search materially weakens the broad proposal. Context-aware LLM planning, continuous feedback, memory/state, temporal facial generation, adaptive user profiles, personality consistency, uncertainty expression and cross-embodiment identity continuity all have direct prior art.

**Current decision:** Do not claim novelty for the combined integrated framework. Keep the doctoral proposal provisional. A problem-first pivot is required, and the possible longitudinal nonverbal identity-continuity direction remains only a hypothesis pending full-text review and systematic database searches.


### SEED-0042 source-code follow-up — Echo-Motion/Echo (30 November 2026)

**Repository:** https://github.com/Echo-Motion/Echo  
**Files inspected:** README, main_codes/6step_ChappieLLM.py, selected prompt files, Motion Generation Model/sum_diff_echo_end2end.py, Motion Generation Model/sum_DSG_echo_end2end.py and model configuration.

**Implementation observations:**
- Uses TWH-GENEA2023 dialogue/motion data and conversation history.
- The history manager supports All, K-N and Ebbinghaus-style filtering, with persistent pickle caching.
- LLM analysis requests summary, global intention, sentence-level local intention, emotion, topic and sentence motion triggers. The trigger prompt asks for motion intensity (1–10) and a reason; local intention includes active/passive status.
- The motion pipeline integrates DiffSHEG/DSG-style diffusion models and full-body gesture/motion sequences. The public README describes skeleton rendering rather than facial-expression generation.
- The inspected scripts are dataset-driven/batch-oriented and call external LLM services; they do not establish a live autonomous avatar runtime.
- No LICENSE file was visible in the inspected default-branch repository tree. Code reuse rights must be confirmed before adoption.

**Implication:** Echo is a strong source-level competitor for hierarchical semantic dialogue analysis and LLM-guided full-body motion generation, but less direct for facial animation, live turn-taking or an autonomous real-time avatar. It closes the generic hierarchical semantic analysis and context-to-motion claim.

**Outstanding:** Inspect the paper's experiments and supplementary material; check TWH-GENEA2023 dataset licence and availability; determine exact model checkpoints and compute requirements; ask authors about code licensing before reuse. No code was built or executed.


### SEED-0037 source-code follow-up — Greta 2.1 (30 November 2026)

**Repository:** https://github.com/isir/greta  
**Files inspected:** repository README, MODIFFVQ/RealTimePipeVQ.py, model files/configuration and TurnManagementModel.java metadata.

**Implementation observations:**
- Real-time OpenFace client input contains 17 AUs and is forwarded to Python over TCP port 5963.
- A VQ-VAE plus E3 conditional transformer predicts therapist/avatar AUs and sends them back to Greta over TCP port 5561.
- The pipeline uses 18-frame chunks and an eight-chunk context window; optional Wav2Vec2 audio features are supported.
- VQ-VAE and predictor checkpoints are checked into the public repository (about 3.86 MB and 21.5 MB respectively), along with normalization statistics.
- The source header explicitly says dialog acts are currently a zero placeholder and Mistral integration is pending.
- Separate Sam VAP integration handles turn-taking/backchannels; its checkpoints are not stored in Git.
- The README states GPL-3.0 for master and an older LGPL-3.0 master-lgpl branch; setup is Java 8/Windows-oriented and uses external speech/rendering dependencies.

**Implication:** Greta 2.1 already implements real-time interlocutor-conditioned facial response and a separate reactive turn-taking module. The inspected MODIFF facial pipeline does not yet establish semantic dialogue-act-conditioned facial planning because the dialog-act input is a zero placeholder. This limitation is a comparison target, not proof of a new gap.

**Outstanding:** Build/run Greta, inspect model training data and evaluation, verify the actual dialog-act conditioning path and compare with MindFlow/Echo. No reproduction was attempted.


## 13. Full-duplex avatar and benchmark prior-art search (30 November 2026)

### Search log additions

| Search ID | Source | Date | Query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0023 | Scholarly web discovery, arXiv and CVF proceedings | 2026-11-30 | 2026 full duplex avatar nonverbal cues during user speaking listener facial animation real-time 3D avatar | Identify full-duplex avatar generation competitors | Identified Moshi-Face, BASE, EmbodiedHead, FacePlex, Avatar Forcing, EvolvingAvatar and AV-Flow. |
| P-0024 | Benchmark and dataset discovery | 2026-11-30 | benchmark full duplex vision speech capabilities conversational agents nonverbal dynamics facial behavior generation | Identify evaluation resources | Identified VideoFDB, Seamless Interaction, TurnBench and GENEA Challenge evaluation resources. |

### SEED-0048 — VideoFDB: Evaluating Full-Duplex Vision-Speech Capabilities in Conversational Agents

**Citation:** Mazumdar, A. et al. (2026). arXiv:2605.30256. https://arxiv.org/abs/2605.30256  
**Evidence:** NVIDIA project page, arXiv abstract and dataset card inspected.  
**Finding:** 237 expert-annotated dyadic clips, 11 conversational dynamics, separate perception/generation taxonomy, 0–5 rubrics and timing metrics.  
**Implication:** Full-duplex audiovisual conversational evaluation is already benchmarked.  
**Outstanding:** Dataset access is gated; inspect licence, data protocol and evaluation space.

### SEED-0049 — FacePlex: Full-Duplex Joint Speech-Facial Motion Generation for Conversational Avatars

**Citation:** Lim, H. et al. (2026). arXiv:2606.30145. https://arxiv.org/abs/2606.30145  
**Evidence:** Project page and arXiv metadata/abstract inspected.  
**Finding:** Joint streaming speech/facial generation, anticipatory articulation, SemReact dataset aligning dialogue context/reaction semantics/facial motion, and semantic behaviour router for speaking/listening; reports 122 ms latency.  
**Implication:** Semantic nonverbal routing during full-duplex avatar interaction is direct prior art.  
**Outstanding:** Project page lists code/data as TBD; full-text and reproducibility audit.

### SEED-0050 — Integrating Facial Generation into Full-Duplex Spoken Dialogue Systems (Moshi-Face)

**Citation:** Jiang, J., Ohashi, A. & Higashinaka, R. (2026). arXiv:2606.21970. https://arxiv.org/abs/2606.21970  
**Evidence:** arXiv abstract inspected.  
**Finding:** VQ-VAE 3D face codec plus Face Transformer, jointly processing user audio/facial input and generating synchronized speech/facial motion in real time.  
**Implication:** Full-duplex speech-plus-3D-face generation is established.  
**Outstanding:** Full-text, code, dataset and evaluation audit.

### SEED-0051 — Avatar Forcing: Real-Time Interactive Head Avatar Generation for Natural Conversation

**Citation:** Ki, T. et al. (2026). CVPR 2026, pp. 18074–18084. https://openaccess.thecvf.com/content/CVPR2026/html/Ki_Avatar_Forcing_Real-Time_Interactive_Head_Avatar_Generation_for_Natural_Conversation_CVPR_2026_paper.html  
**Evidence:** CVPR paper and official GitHub README inspected.  
**Finding:** Real-time user audio/motion-conditioned head-avatar motion, diffusion forcing, preference optimization, ~500 ms reported latency.  
**Implementation caveat:** Public repo offers minimal inference; its README explicitly excludes live conversation demos. Model weights are external and reported real-time configuration uses H100 14 GB.  
**Implication:** Interactive head-avatar reaction to verbal/nonverbal user cues is established.  
**Outstanding:** Build/run, licence, model and compute audit.

### SEED-0052 — EvolvingAvatar: Interactive 3D Head Generation That Adapts as Conversations Unfold

**Citation:** Chen, J. et al. (2026). arXiv:2609.35616. https://arxiv.org/abs/2609.35616  
**Evidence:** Project page and arXiv abstract inspected.  
**Finding:** Causal test-time adaptation from user face video and dyadic audio, persistent fast weights, transient jaw adaptation, and 455.95-hour InterHead-Bench.  
**Implication:** Within-conversation adaptation and speaking/listening motion are established.  
**Outstanding:** Code/data release not confirmed; full paper and benchmark protocol review.

### SEED-0053 — BASE: A Backend-Agnostic Streaming Embodiment Layer for Full-Duplex Conversational Avatars

**Citation:** Yang, C., Jiang, J. & Liao, S. (2026). arXiv:2611.30388. https://arxiv.org/abs/2611.30388  
**Evidence:** arXiv abstract inspected; paper posted 23 November 2026.  
**Finding:** Backend-agnostic audio-driven embodiment layer for speaking/listening/idling/barge-in/proactive turns; streaming body gesture inference via sliding windows and drift-aware history perturbation.  
**Scope limitation:** Body motion only; user semantic content is not read.  
**Implication:** Generic streaming embodiment and conversation-state management are established.  
**Outstanding:** Full-text review, user-study details and implementation reproducibility.

### SEED-0054 — AV-Flow: Transforming Text to Audio-Visual Human-like Interactions

**Citation:** Chatziagapi, A. et al. (2025). ICCV 2025, pp. 14270–14282. DOI: https://doi.org/10.1109/ICCV51701.2025.01324  
**Evidence:** Full CVF paper inspected.  
**Finding:** Text-driven 4D avatar generation jointly produces speech, facial motion and head pose; dyadic mode creates an always-on avatar that actively listens and reacts to user audio-visual input.  
**Implication:** Always-on dyadic avatar listening and expressive facial reaction predate 2026 systems.  
**Outstanding:** Implementation and dataset audit.

### SEED-0055 — Seamless Interaction: Dyadic Audiovisual Motion Modeling and Large-Scale Dataset

**Citation:** Agrawal, V. et al. (2025). arXiv:2506.22554. https://arxiv.org/abs/2506.22554  
**Evidence:** Meta project page, GitHub README and Hugging Face dataset card inspected.  
**Finding:** 4,000+ hours, 4,000+ participants, 65,000+ interactions, 5,000+ annotations, 1,300+ prompts; models generate dyadic body motion and facial expressions from speech and interlocutor visual behaviour, with 2D/3D integrations.  
**Resource/licence:** CC-BY-NC 4.0; full corpus ~27 TB. A single example is ~100 MB and a sample set ~1 GB.  
**Implication:** Large-scale dyadic facial/body motion datasets and generation models exist. A budget-conscious prototype should use a small sample, not the full corpus.  
**Outstanding:** Inspect paper's model details, split definitions, data rights and feature coverage.

### SEED-0056 — TurnBench: A Multi-Domain Benchmark for Turn-Taking Dynamics in Spoken Dialogue

**Citation:** Jiang, F. et al. (2026). arXiv:2608.25218; accepted to IEEE SLT 2026. https://arxiv.org/abs/2608.25218  
**Evidence:** arXiv paper, project README and leaderboard inspected.  
**Finding:** 30-hour triple-annotated dyadic speech corpus, 154 dialogues, six conversation types, 104-hour training set and 14 turn-taking systems.  
**Scope limitation:** Audio turn-taking benchmark, not facial animation. Code MIT; dataset has separate non-commercial terms prohibiting voice cloning.  
**Implication:** Turn-taking timing and interruption detection have standardized benchmark resources.  
**Outstanding:** Inspect dataset card and exact train/dev/test access terms.

### SEED-0057 — Evaluating Gesture Generation in a Large-scale Open Challenge: The GENEA Challenge 2022

**Citation:** Kucherenko, T. et al. (2024). *ACM Transactions on Graphics*, 43(3), Article 32. DOI: https://doi.org/10.1145/3656374.  
**Evidence:** Full paper and evaluation sections inspected.  
**Finding:** Large-scale crowdsourced evaluation compares gesture-generation systems using common motion data, embodiment and evaluation methodology; objective metrics correlate poorly with human-likeness except FGD, and synthetic gestures remain less appropriate to speech than motion capture.  
**Implication:** Human evaluation and metric validity are central research issues; a new study needs to distinguish semantic appropriateness from motion similarity.  
**Outstanding:** Review data availability and challenge protocol for reuse.

### SEED-0058 — Exploring the Effectiveness of Evaluation Practices for Computer-Generated Nonverbal Behaviour

**Citation:** Wolfert, P., Henter, G. E. & Belpaeme, T. (2024). *Applied Sciences*, 14(4), 1460. DOI: https://doi.org/10.3390/app14041460.  
**Evidence:** Full open-access paper/abstract inspected.  
**Finding:** Six user studies compare direct ratings and questionnaires for gesture and subtle listening behaviour; direct ratings are preferred for human-likeness/appropriateness, while subtle listening cues remain difficult to judge.  
**Implication:** Evaluation of subtle listener behaviour requires carefully designed human studies; simple questionnaires may be insufficient.  
**Outstanding:** Extract exact scales, protocols and limitations for a future study.

## 14. Updated pilot accounting and decision

The CSV now contains 67 seed IDs (SEED-0001 through SEED-0067, with one duplicate DOI/title record retained for traceability). The deduplicated BibTeX contains 66 bibliographic works. These are pilot seed records, not formally screened included studies. No PRISMA count is available.

The full-duplex audit closes generic novelty claims around full-duplex avatar generation, speaking/listening facial motion, semantic reaction routing, online conversational adaptation and generic evaluation benchmarks.

The remaining hypothesis is cross-embodiment functional equivalence for full-duplex nonverbal behaviour across heterogeneous photorealistic and stylised facial rigs. This remains unproven and needs systematic searches for semantic retargeting, perceptual equivalence and behavioural identity/style preservation.


## 15. Cross-embodiment facial and communicative-fidelity prior art (30 November 2026)

### Search log addition

| Search ID | Source | Date | Query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0025 | Scholarly web discovery, ACM/IEEE papers and arXiv | 2026-11-30 | cross-embodiment facial motion latent space, semantic facial retargeting, avatar retargeting and conversational communication | Test the last candidate gap around cross-embodiment function preservation | Identified ROSE (2026), Pose-Based Facial Animation Retargeting (2026), Facial Retargeting with Automatic Range of Motion Alignment (2017) and The Impact of Avatar Retargeting on Pointing and Conversational Communication (2025). |

### SEED-0059 — ROSE: A Shared Cross-Embodiment Facial-Motion Latent Space for Humanoid Robot Expression

**Citation:** Fu, Y. et al. (2026). arXiv:2611.20950. https://arxiv.org/abs/2611.20950  
**Evidence:** arXiv abstract inspected.  
**Finding:** ROSE-VAE learns an identity-independent shared facial-motion latent from human, digital-human and robot observations; ROSE-Flow maps text/audio to motion; ROSE-ACT maps motion to constrained robot actuators.  
**Implication:** A shared cross-embodiment facial-motion representation is already proposed.  
**Outstanding:** Full-text, source code, datasets, evaluation and whether communicative functions are explicitly labelled/validated.

### SEED-0060 — The Impact of Avatar Retargeting on Pointing and Conversational Communication

**Citation:** Nyatsanga, S., Roble, D. & Neff, M. (2025). *IEEE Transactions on Visualization and Computer Graphics*, 31(5), 3108–3118. DOI: https://doi.org/10.1109/TVCG.2025.3549171.  
**Evidence:** Full paper PDF and abstract inspected.  
**Finding:** Three studies measure how retargeting between different avatar proportions affects pointing, object-size gesture communication and social signals/personality perception in speech. Semantic IK preserves pointing accuracy but changes pose; retargeting choice changes perceived personality in one task.  
**Implication:** Functional/social consequences of avatar retargeting and human evaluation are established, although the work focuses on body/hand communication rather than facial signals.  
**Outstanding:** Extract study protocols, measures and limitations for comparison.

### SEED-0061 — Facial Retargeting with Automatic Range of Motion Alignment

**Citation:** Blanco i Ribera, R., Zell, E., Lewis, J. P., Noh, J. & Botsch, M. (2017). *ACM Transactions on Graphics*, 36(4), Article 154. DOI: https://doi.org/10.1145/3072959.3073674.  
**Evidence:** Full paper PDF and publisher record inspected.  
**Finding:** Automatically retargets facial animation from an actor to stylized characters by aligning actor/target blendshape motion spaces using manifold alignment and sparse correspondences, preserving semantic meaning.  
**Implication:** Semantic facial-expression transfer to stylized characters is established foundational prior art.  
**Outstanding:** Compare exact rig assumptions, source/target training data and limitations against modern FACS methods.

### SEED-0062 — Pose-Based Facial Animation Retargeting

**Citation:** Anadon Leon, H. & Bütepage, J. (2026). *Proceedings of the ACM on Computer Graphics and Interactive Techniques*, 9(1), 1–18. DOI: https://doi.org/10.1145/3804499.  
**Evidence:** Publisher/proceedings abstract inspected.  
**Finding:** Learns FACS weights from source animation only and applies weighted FACS poses to target rigs after refinement, avoiding paired target data and complex correspondence mapping.  
**Implication:** Generic FACS-based cross-rig facial retargeting is not a novel claim.  
**Outstanding:** Full-paper review, code, target-rig assumptions and evaluation.

## 16. Updated novelty assessment

The remaining hypothesis is now restricted to full-duplex conversational facial behaviours transferred between heterogeneous photorealistic and stylized rigs while preserving communicative function, timing and perceived agent identity. This is not a proven gap: FacePlex/Moshi-Face/EvolvingAvatar address full-duplex facial generation; ROSE addresses shared cross-embodiment facial motion; Pose-Based and 2017 range-of-motion methods address cross-rig facial transfer; Avatar Retargeting studies functional/social effects of retargeting.

A combination of these components is not automatically a PhD contribution. The next review must find or exclude direct work at this intersection before a research question is frozen.


### SEED-0063 — INFP: Audio-Driven Interactive Head Generation in Dyadic Conversations

**Citation:** Zhu, Y., Zhang, L., Rong, Z., Hu, T., Liang, S. & Ge, Z. (2025). *CVPR 2025*, pp. 10667–10677. DOI: https://doi.org/10.1109/CVPR52734.2025.00997.  
**Evidence:** Full CVF paper and project page inspected.  
**Finding:** Takes dual-track dyadic audio and a portrait image; dynamically generates speaking and listening head behaviour without manual role switching. Learns a low-dimensional facial communicative-motion space and maps dyadic audio to motion. Introduces the DyConv dataset; project reports over 40 FPS on Tesla A10.  
**Implication:** Full-duplex speaker/listener head generation is already established in 2025. The model does not use partner visual behaviour and is not a general heterogeneous-rig adapter or LLM semantic planner.  
**Outstanding:** Inspect dataset licence, code, training compute and human evaluation details.


### SEED-0052 evidence boundary — EvolvingAvatar (30 November 2026)

The full-text mirror and project page clarify an important distinction: EvolvingAvatar's fast-weight updates are performed using recorded audiovisual context from a conversation. The experiments evaluate how generated motion statistics change over conversation intervals, but do not demonstrate a live user-facing feedback loop in which a human reacts to the generated avatar and the model learns from that reaction. The paper identifies live interaction as future work. Do not describe this as a fully validated autonomous social feedback loop.


## Additional targeted search log — cross-temporal state and interruption recovery (30 November 2026)

| Search ID | Source | Date | Executed query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0005 | Web scholarly discovery | 2026-11-30 | cross temporal emotional modeling long-term behavioural history virtual agent expression 2026 | Find longitudinal history-to-expression systems | Retrieved CTEM / Auri, CHI 2026 |
| P-0006 | Web scholarly discovery | 2026-11-30 | facial animation interruption conversational behavior semantic continuity avatar BML | Find direct facial and multimodal interruption prior art | Retrieved Cafaro et al. and earlier ECA work |
| P-0007 | Web scholarly discovery | 2026-11-30 | communicative function preservation after interruption nonverbal behavior generation embodied conversational agents | Find function-level interruption handling | Retrieved Cafaro et al., Reidsma et al. and Crook et al. |
| P-0008 | Web scholarly discovery | 2026-11-30 | avatar facial expression behaviour interruption recovery gesture phase retraction | Find animation-level interruption/recovery systems | Retrieved Kim et al. (SIGGRAPH Asia 2024) |
| P-0009 | Web scholarly discovery | 2026-11-30 | cross-embodiment facial motion latent space communicative intent avatar retargeting | Test remaining cross-embodiment hypothesis | Reconfirmed ROSE (already SEED-0059) and facial retargeting/communication studies |

These are targeted discovery queries, not database-native Boolean searches. They do not establish search completeness or absence of other work.

### SEED-0070 — Toward Natural and Companionable Virtual Agents via Cross-Temporal Emotional Modeling

**Citation:** Qin, F., Li, X., Zheng, Y., Huang, H., Wang, H., Wang, X., Lu, Y. & Zhang, Y. (2026). “Toward Natural and Companionable Virtual Agents via Cross-Temporal Emotional Modeling.” *Proceedings of the 2026 CHI Conference on Human Factors in Computing Systems*. DOI: https://doi.org/10.1145/3772318.3790917. [arXiv](https://arxiv.org/abs/2605.15812).  
**Evidence:** Official publication page/abstract and arXiv metadata inspected; full evaluation protocol not yet extracted.  
**Finding:** CTEM links long-term behavioural history to evolving agent state and moment-to-moment expression; user feedback updates memory and state. Auri was evaluated in a 21-day in-the-wild study.  
**Implication:** Longitudinal history-to-expression coherence is not a novel standalone claim. The implementation is an instant-messaging companion, not a 3D facial rig or cross-rig controller.  
**Outstanding:** Inspect full paper, author-order metadata, measures, sample, ablations and whether nonverbal actions are explicitly modelled.

### SEED-0071 — Exploiting Evolutionary Algorithms to Model Nonverbal Reactions to Conversational Interruptions in User-Agent Interactions

**Citation:** Cafaro, A., Ravenet, B. & Pelachaud, C. (2022; online first 2019). “Exploiting Evolutionary Algorithms to Model Nonverbal Reactions to Conversational Interruptions in User-Agent Interactions.” *IEEE Transactions on Affective Computing*, 13(1), 485–495. DOI: https://doi.org/10.1109/TAFFC.2019.2947054.  
**Evidence:** Full paper PDF inspected; publication metadata cross-checked against DBLP.  
**Finding:** Models cooperative/disruptive interruption and friendly/hostile nonverbal reactions; includes facial smile/eyebrow controls, gaze, head and upper-body signals, FML/BML and VIB/Greta rendering. Interactive evolutionary user study: 180 recruited, 60 completed.  
**Implication:** Facial/nonverbal interruption reaction modelling and human evaluation are established prior art. Scope is constrained to halt reactions and friendly/hostile attitude; no cross-rig semantic equivalence is demonstrated.  
**Outstanding:** Verify exact publication year treatment against IEEE metadata; extract complete study methods.

### SEED-0072 — Body Gesture Generation for Multimodal Conversational Agents

**Citation:** Kim, S., Chang, M., Kim, Y. & Lee, J. (2024). “Body Gesture Generation for Multimodal Conversational Agents.” *Proceedings of SIGGRAPH Asia 2024 Conference Papers*, Article 88, 1–11. DOI: https://doi.org/10.1145/3680528.3687648.  
**Evidence:** Publisher full text and official conference record inspected.  
**Finding:** Combines LLM-generated directives, audio/beat-conditioned motion generation, gesture phases (rest/stroke/hold/retraction), motion matching and inertialization. Uses retraction-phase motion for sudden user interruption; phases are manually annotated.  
**Implication:** LLM-directed conversational body motion and phase-aware interruption recovery are established. It focuses on body gestures rather than facial communicative-function equivalence across rigs.  
**Outstanding:** Audit supplementary video, code availability, exact live-system constraints and evaluation limitations.

### SEED-0073 — Continuous Interaction with a Virtual Human

**Citation:** Reidsma, D., de Kok, I., Neiberg, D., Pammi, S. C., van Straalen, B., Truong, K. & van Welbergen, H. (2011). “Continuous Interaction with a Virtual Human.” *Journal on Multimodal User Interfaces*, 4(2), 97–118. DOI: https://doi.org/10.1007/s12193-011-0060-x.  
**Evidence:** Full-text PDF and publisher abstract inspected.  
**Finding:** Virtual human observes the interaction partner while speaking and modifies communicative behaviour on the fly; covers multimodal scheduling/interruption, listener-response classification, response-eliciting behaviour and two user studies.  
**Implication:** Continuous on-the-fly multimodal adaptation and interruption-aware scheduling are established well before modern LLM agents.  
**Outstanding:** Extract exact response classes, scheduling/interrupt implementation and study outcomes.

### SEED-0068 — Handling User Interruptions in an Embodied Conversational Agent

**Citation:** Crook, N., Smith, C., Cavazza, M., Pulman, S., Moore, R. & Boye, J. (2010). “Handling User Interruptions in an Embodied Conversational Agent.” Proceedings of the AAMAS International Workshop on Interacting with ECAs as Virtual Characters, 27–33.  
**Evidence:** Full paper PDF and University of Oxford publication record inspected.  
**Finding:** Combines acoustic interruption detection, audiovisual attention cues, dialogue acts, sentiment and emotional appraisal to manage user barge-in during long ECA utterances.  
**Implication:** Affect-aware interruption management in social ECAs is established prior art; barge-in detection is not a new contribution.  
**Outstanding:** Verify exact workshop proceedings metadata and relation to the Companions demonstrator.

## Updated interpretation — interruption evidence

The direct interruption evidence now includes:
- facial and multimodal interruption reactions (Cafaro et al., SEED-0071);
- LLM-driven body-gesture recovery using gesture phases (Kim et al., SEED-0072);
- continuous on-the-fly multimodal adaptation while speaking (Reidsma et al., SEED-0073);
- affect-aware social-dialogue barge-in (Crook et al., SEED-0068).

Together with ROSE (SEED-0059), these sources further narrow the possible intersection to function-level conversational evaluation across heterogeneous facial embodiments after interruption/replacement. This remains a hypothesis and may not support a sufficiently broad PhD contribution. Formal screening and systematic database searching remain outstanding.


## 17. Additional dyadic listener and identity-aware retargeting prior art (30 November 2026)

### Search log addition

| Search ID | Source | Date | Query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0026 | CVF, ECCV proceedings, PMLR and project/code pages | 2026-11-30 | dyadic interaction modeling listener facial motion diffusion high fidelity listener video generation semantic dyadic head avatar controls identity-aware facial retargeting | Identify closest listener-generation and avatar-bridge competitors | Identified DIM (ECCV 2024), DiTaiListener (ICCV 2025), MagicPose (ICML 2024) and STEER (2026). |

### SEED-0070 — DIM: Dyadic Interaction Modeling for Social Behavior Generation

**Citation:** Tran, M., Chang, D., Siniukov, M. & Soleymani, M. (2024). *ECCV 2024*, LNCS 15095, pp. 484–503. DOI: https://doi.org/10.1007/978-3-031-72913-3_27.  
**Evidence:** Full ECCV paper and project page inspected.  
**Finding:** Masked/contrastive pretraining jointly models speaker and listener motion, learns dyadic context, and uses VQ-VAE latents to generate 3D listener facial motions, expressions, blinks and head gestures.  
**Implication:** Dyadic context representation and 3D listener facial generation are established.  
**Outstanding:** Inspect code, dataset licence, training compute and user evaluation.

### SEED-0071 — DiTaiListener: Controllable High Fidelity Listener Video Generation with Diffusion

**Citation:** Siniukov, M. et al. (2025). *ICCV 2025*, pp. 11991–12001. DOI: https://doi.org/10.1109/ICCV51701.2025.01115.  
**Evidence:** Full CVF paper, supplementary and project page inspected.  
**Finding:** Causal temporal multimodal adapter generates listener response segments conditioned on speaker audio/facial motion; a second video-diffusion stage refines transitions for long-form temporal continuity. Human studies favour its feedback, diversity and smoothness.  
**Implication:** High-fidelity partner-conditioned listener behaviour and long-form continuity are established.  
**Outstanding:** Inspect code/checkpoint release, compute and user-study instruments.

### SEED-0072 — MagicPose: Realistic Human Poses and Facial Expressions Retargeting with Identity-aware Diffusion

**Citation:** Chang, D. et al. (2024). *Proceedings of the 41st International Conference on Machine Learning*, PMLR 235, pp. 6263–6285.  
**Evidence:** Full PMLR paper/abstract inspected; code link available from publisher.  
**Finding:** Identity-aware diffusion retargets 2D human poses and facial expressions while preserving appearance and generalizing to unseen identities without per-identity fine-tuning.  
**Implication:** Identity-preserving facial-expression retargeting is established, although the work is 2D and not a 3D rig capability model.  
**Outstanding:** Inspect code, data, evaluation and limitations for 3D transfer.

### SEED-0073 — STEER: Steerable Dyadic Head Avatars

**Citation:** Teotia, K., Rhodin, H., Kim, H., Habermann, M. & Theobalt, C. (2026). arXiv:2607.23840. https://arxiv.org/abs/2607.23840  
**Evidence:** Full paper PDF, project page and official GitHub README inspected.  
**Finding:** Partner audio/motion and target audio condition a causal flow-matching generator with explicit gaze, head-rhythm and emotion controls. It outputs 61-D FLAME motion and maps it through a learned translator into a Universal Gaussian Head-Avatar Prior. The project reports 25 fps live deployment and 10,555 filtered clips (9,790 train, 765 held-out).  
**Implementation/resource:** Inference code and annotations are CC BY-NC 4.0. FLAME 2020 is separately licensed; the STEER prior checkpoint is 639 MB and motion AE 6 MB; GPU required.  
**Implication:** Full-duplex partner-aware facial behaviour, semantic gaze/head/emotion controls, causal generation and an avatar bridge are already combined. The demonstrated bridge is to a photorealistic Gaussian head prior, not arbitrary heterogeneous/stylized rigs.  
**Outstanding:** Reproduce inference, inspect full evaluation and test whether the avatar bridge generalizes beyond the supplied FLAME/Gaussian pipeline.

## 18. Updated novelty decision

STEER is the closest current competitor to the narrowed FAGEN Reborn concept. The general combination of full-duplex facial behaviour, semantic controls, causal generation and avatar rendering is not novel. The only possible remaining research question is whether communicative function, timing and perceived identity can be preserved when such behaviours are transferred to genuinely heterogeneous facial rigs and stylized/photorealistic styles. This remains an unproven hypothesis and must be compared directly with STEER, Pose-Based Facial Animation Retargeting, ROSE, FacePlex and prior semantic retargeting.


## 19. Proactive dual-system embodied-agent search — 30 November 2026

| Search ID | Source | Date | Executed query | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0010 | Web scholarly discovery and official project/code pages | 2026-11-30 | ProAct streaming motion generation agentic reasoning real-time embodied social interaction dual system memory proactive behavior planner | Identify direct competitors to the proposed dual-timescale autonomous-agent architecture | Retrieved ProAct, SIGGRAPH Asia 2026 Journal Track; inspected official project page and public repository README |

### SEED-0069 — ProAct: Harnessing Streaming Motion Generation and Agentic Reasoning for Real-Time Embodied Social Interaction

**Citation:** Zhang, Z., Kang, Z., Zhao, R., Feng, Y., Jiang, B., Ji, H. & Liu, L. (2026). “ProAct: Harnessing Streaming Motion Generation and Agentic Reasoning for Real-Time Embodied Social Interaction.” *ACM Transactions on Graphics*, 45(6), Article 241; SIGGRAPH Asia 2026 Journal Track. DOI: https://doi.org/10.1145/3842576. [Project page](https://proactrobot.github.io/) · [arXiv](https://arxiv.org/abs/2602.14048) · [official code](https://github.com/ProActRobot/ProAct-Official).

**Evidence:** Official project page, public code README and arXiv metadata inspected; no code executed.  
**Finding:** Combines low-latency streaming verbal/nonverbal behaviour with a slower cognitive system, bounded history memory, long-horizon social reasoning, proactive behaviour planning and intention-conditioned continuous flow-matching motion generation. Deployed on Unitree G1; ProActBench evaluates proactive intervention/restraint.  
**Implication:** Dual-timescale cognitive/behavioural architecture, persistent context, proactive planning and continuous nonverbal motion are established. The inspected implementation focuses on humanoid body motion rather than facial-rig semantics.  
**Outstanding:** Inspect full paper, benchmark protocol, exact model/data licences, hardware/compute requirements and code reproducibility. Do not assume model/data terms match the MIT source-code licence.

## 20. Updated interpretation after ProAct

ProAct is a direct competitor to the broad autonomous digital-human architecture: it combines memory, long-horizon social reasoning, proactive planning and continuous nonverbal generation in a physical embodiment. It does not establish facial-rig semantics in the inspected implementation, but the thesis cannot claim the overall dual-timescale agent architecture as novel. The remaining facial-specific question is still unproven and may be too narrow. Formal database searches remain outstanding.


## 21. Full-text competitor audit and revised Q23–Q27 — 30 November 2026

| Search ID | Source | Date | Executed query / action | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0011 | STEER full paper PDF and project page | 2026-11-30 | Full-text audit of STEER method, experiments, deployment, limitations | Identify exactly what its semantic controls, avatar bridge and real-time system already solve | Confirmed explicit gaze/head-rhythm/emotion controls, partner-aware causal generation, FLAME-to-Gaussian avatar translation, 25 fps RTX 5090 deployment; external controls, discrete categories, high-end GPU, single-corpus bias and no higher-level planner are explicit limitations |
| P-0012 | ROSE arXiv HTML | 2026-11-30 | Full-text audit of ROSE architecture, data and evaluation | Test cross-embodiment facial latent-space novelty | Confirmed shared identity-independent human/digital-human/robot latent, text/audio generation and direct robot actuator mapping; 32,021 clips and 129,431 robot image/actuator frames reported |
| P-0013 | Zhu & Joslin full text (PMC) | 2026-11-30 | Inspect method, contributions and limitations | Test whether nonhuman/stylized semantic facial retargeting is absent | Confirmed FACS-to-muscle transfer and anatomy-inspired transferable rig; manual patch scalars, topology normalization, limited marker-derived actions and stylized/animal limitations explicitly reported |
| P-0014 | Omens et al. publisher abstract and project page | 2026-11-30 | Inspect calibration method and scope | Test whether facial rig semantic calibration is novel | Confirmed Simon-Says expression calibration, regularization and tracker fine-tuning to improve semantic controls across rig frameworks; same rig framework used for tracking and animation |
| P-0015 | Targeted research synthesis | 2026-11-30 | Compare Bevacqua, SAIBA/BML, ProAct, DIM, DiTaiListener, STEER, ROSE, Zhu & Joslin, Omens and MagicPose | Reassess thesis contribution and formulate narrower review question | Broad architecture and most obvious facial behaviour/retargeting claims rejected; topology-agnostic capability inference and function-preserving constrained realisation retained only as unproven hypotheses |

### New full-text findings

- STEER is the strongest conversational head-avatar competitor in the current pilot. It exposes explicit gaze, head rhythm and emotion controls; its authors state that a higher-level planner, broader data coverage and online personalization are future work. Do not mistake author-stated future work for an automatic PhD gap.
- ROSE establishes a shared human/digital-human/robot facial-motion latent and direct actuator execution. It is a recent preprint; reproducibility and semantic function labels remain to be checked.
- Zhu & Joslin establish semantic retargeting to nonhuman characters. Their manual patch scalars and difficulty with highly stylized/animal-like topology offer a concrete limitation to investigate, not a gap to claim.
- Omens et al. establish rig semantic calibration. Their use of the same rig framework for tracking and animation is a scope boundary worth testing against topology-agnostic cross-rig transfer.

### Revised review focus

The review question is narrowed to methods that infer/calibrate heterogeneous facial-rig capabilities, realise semantic facial actions under constraints and validate communicative/perceptual function across target embodiments. Q23–Q27 are specified in protocol amendment v0.6. These searches remain **not yet executed as formal database searches**.

**No formal inclusion decision, PRISMA count or novelty conclusion follows from these targeted web/full-text audits.**


## 22. Topology-agnostic rigging, stylized retargeting and constrained expression transfer — 30 November 2026

| Search ID | Source | Date | Executed query / action | Purpose | Outcome |
|---|---|---|---|---|---|
| P-0016 | arXiv full text and TopoRig project page | 2026-11-30 | TopoRig topology-agnostic facial rigging FACS-conditioned deformations | Determine whether topology-agnostic rigging remains an open gap | Direct counterexample found; full text and limitations inspected |
| P-0017 | Wiley full text | 2026-11-30 | Deep-learning-based facial retargeting using local patches stylized 3D characters range of motion | Test stylized semantic retargeting and target ROM | Direct counterexample found; full article and limitations inspected |
| P-0018 | Frontiers full text | 2026-11-30 | Automated capture and transfer human facial expressions humanoid robot limited actuators human evaluation | Test automated constrained facial transfer and perceptual validation | Direct counterexample found; full article inspected, including 40-participant study and actuator mapping |
| P-0019 | Targeted scholarly search | 2026-11-30 | facial expression capability constrained robot actuator mapping alternative signals function preservation | Find prior art for online function-preserving fallback | Axelsson et al. review and Bevacqua already establish modality alternatives/conflict handling; no absence established |

### New findings

- TopoRig (arXiv:2609.15746) directly predicts FACS-conditioned deformations on unseen mesh topologies while preserving original mesh connectivity. It reports 3,496 generated identities and 45 non-gaze controls. It evaluates individual AUs; compound expressions are not systematically evaluated, and its transferred targets are not independent artist-authored ground truth. Stylized examples are qualitative only.
- Choi et al. (2024/2025 issue) use local-patch transfer for semantic expression retargeting to stylized characters and exploit target range of motion. Their limitations include unique nonhuman anatomy, required target ROM coverage, target rig constraints, incomplete eye closure and head-pose handling.
- Blanco i Ribera et al. (2017) already align source/target blendshape motion spaces automatically for semantic transfer to stylized characters.
- Schwarz et al. (2026) map MediaPipe blendshape values to 13 Ameca actuators with simulation-in-the-loop optimization and validate emotion recognition with 40 participants across human, avatar and robot conditions. Dynamic speech improves recognition; subtle emotions are poorly recognized on the limited-actuation robot.
- The 2022 Axelsson et al. feedback review explicitly describes selecting a non-facial signal when the face modality is occupied by a higher-priority behaviour. Bevacqua (2009) is the primary underlying system.

### Decision update

Reject topology-agnostic rigging, generic stylized retargeting, target range-of-motion alignment and generic constrained actuator mapping as standalone novelty claims. The only remaining candidate is dialogue-level communicative-function preservation with online facial feasibility, arbitration and context-appropriate cross-modal fallback during live interaction. This candidate is under severe prior-art pressure from Bevacqua and the Axelsson review; it is not a confirmed gap.
