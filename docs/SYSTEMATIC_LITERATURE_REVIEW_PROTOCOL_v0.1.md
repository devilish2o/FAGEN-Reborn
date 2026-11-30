# FAGEN Reborn — Systematic Literature Review Protocol and Evidence Matrix

**Protocol version:** 0.2 (amendment to v0.1)  
**Date initiated:** 29 November 2026  \n**Amendment date:** 29 November 2026  
**Status:** Protocol and pilot extraction template; searches and screening are not yet complete  
**Review type:** Systematic mapping review with a focused evidence synthesis

## 1. Purpose

This review will establish what is already known about autonomous and adaptive nonverbal behaviour in embodied conversational agents, and identify whether the proposed FAGEN Reborn contribution is genuinely distinct and experimentally tractable.

The review is centred on this question:

> How do computational systems select, schedule, adapt and render context-appropriate, temporally coherent nonverbal facial behaviour during interaction, and how is behavioural intent represented and evaluated across different 3D embodiments?

The review will not assume that the proposed research gap is real. It will actively search for systems that may already combine the relevant capabilities and revise the thesis scope if the evidence requires it.

## 2. Review questions

- **SRQ1 — Behavioural autonomy:** How do systems decide which facial, gaze and head behaviours to produce, rather than merely synthesising motion from a supplied signal?
- **SRQ2 — Context and memory:** What conversational, multimodal, social and historical context is represented, and is any state persistent across turns or sessions?
- **SRQ3 — Temporal organisation:** How are timing, duration, transitions, co-articulation, turn-taking and longer-term behavioural consistency handled?
- **SRQ4 — Embodiment:** How are behaviours mapped to different faces, rigs, morphologies and expressive ranges? Is intent represented independently of a particular rig?
- **SRQ5 — Evaluation:** Which objective and human-centred methods assess appropriateness, coherence, synchronisation, identity consistency, transfer and runtime?
- **SRQ6 — Reproducibility:** Are implementations, models, datasets, annotations, protocols and licences available for independent verification?

## 3. Scope and eligibility criteria

### Include

A record is eligible if it is a peer-reviewed research article, full conference paper, scholarly survey/review, or a clearly identified influential technical report/preprint, and it addresses at least one of:

1. Autonomous, adaptive, generative or context-aware nonverbal behaviour for embodied agents, virtual humans, conversational agents or digital humans.
2. Facial expression, gaze, head motion or coordinated nonverbal behaviour in interactive or conversational settings.
3. Behaviour planning, social signal generation, turn-taking, listener responses or multimodal interaction relevant to facial behaviour.
4. Speech-driven or performance-driven 3D facial animation when it contributes to a supporting subsystem, temporal model or evaluation baseline.
5. Facial motion retargeting, semantic/action-unit representations or cross-character transfer, especially across human-like and stylised embodiments.
6. Evaluation methods, datasets or benchmarks relevant to the above.

### Exclude

- Purely static face recognition, identity recognition or biometric classification with no relevant behaviour-generation or evaluation contribution.
- Clinical diagnosis, emotion recognition or personality inference without a clear connection to the system's observable behaviour-generation problem.
- General LLM/agent papers with no meaningful embodied, multimodal or nonverbal behaviour component.
- Pure rendering, mesh reconstruction or rigging work with no relevant behavioural or retargeting contribution.
- Posters, abstracts, slides or marketing pages without enough methodological detail to extract evidence (may be retained as leads, not included studies).
- Duplicate versions of the same study; retain the most complete version and record linked versions.
- Non-English papers where a reliable full-text translation cannot be assessed, while recording the exclusion transparently.

### Date and language

Search from database inception to **29 November 2026**. English-language full text is the initial practical scope. Older foundational work is eligible; no arbitrary start year will be imposed.

### Study types

Keep empirical studies, datasets, benchmarks, methods papers and surveys distinguishable. A survey is useful for discovery and field mapping, but its cited primary studies must be retrieved and assessed separately wherever possible.

## 4. Information sources

Search the following sources where access permits:

- Scopus and Web of Science Core Collection (institutional access, if available).
- IEEE Xplore.
- ACM Digital Library.
- SpringerLink.
- ScienceDirect / Elsevier.
- Wiley Online Library.
- Google Scholar (supplementary discovery and citation chasing; not treated as a reproducible database export).
- Semantic Scholar and OpenAlex (supplementary metadata/discovery).
- Crossref (bibliographic metadata and DOI verification).
- arXiv (preprints, clearly labelled as non-peer-reviewed unless subsequently published).
- Relevant proceedings and project pages (for code, datasets and supplementary materials).

Record the actual access date, exact query, filters, result count and export limitations for every source. Database coverage and access may vary; never describe an inaccessible database as searched.

## 5. Search strategy

Use concept blocks and adapt syntax to each database. Preserve the exact executed query in the search log.

### Block A — embodied agents and digital humans

`("virtual human" OR "digital human" OR avatar OR "embodied conversational agent" OR "conversational agent" OR "social agent")`

### Block B — nonverbal facial behaviour

`("nonverbal behavior" OR "non-verbal behaviour" OR "facial behavior" OR "facial behaviour" OR "facial expression" OR gaze OR "eye gaze" OR "head movement" OR "listener response" OR backchannel)`

### Block C — autonomy, adaptation and planning

`(autonomous OR adaptive OR generative OR context-aware OR context-sensitive OR interactive OR planning OR "behaviour generation" OR "behavior generation")`

### Block D — speech and facial motion synthesis

`("speech-driven facial animation" OR "audio-driven facial animation" OR "talking face" OR "3D facial animation" OR "facial motion synthesis" OR "co-speech gesture")`

### Block E — retargeting and embodiment transfer

`("facial retargeting" OR "motion retargeting" OR "cross-character" OR "cross-embodiment" OR "style transfer" OR "stylized character" OR "stylised character" OR "semantic representation" OR "action units")`

### Block F — evaluation

`(evaluation OR benchmark OR metric OR perceptual OR "human evaluation" OR "user study" OR "temporal coherence" OR appropriateness)`

### Initial combined searches

Run several focused searches rather than one excessively restrictive query:

1. A AND B AND C — autonomous/adaptive nonverbal behaviour.
2. A AND B AND (interaction OR conversational OR social) — interaction behaviour.
3. D AND (B OR C) — speech/facial synthesis with behaviour or context.
4. E AND (facial OR behaviour OR character) — retargeting and embodiment.
5. A AND (B OR D) AND F — evaluation.
6. (gaze OR backchannel OR "listener response") AND (generation OR planning) AND (agent OR conversational) — narrower social signals.

Search syntax must be adapted per platform; retain the exact version used. Do not require every concept block in every query, because that can hide relevant work using different terminology.

## 6. Screening procedure

1. Export or record all retrieved records with source, query and search date.
2. Deduplicate using DOI, title, authors and year; manually inspect near-duplicates.
3. Screen title and abstract against the eligibility criteria.
4. Retrieve full text for potentially eligible studies.
5. Screen full text and record one primary exclusion reason for each excluded full-text study.
6. Use backward reference-list checking and forward citation searching on key surveys, benchmarks and highly relevant studies.
7. Add discovered records to the log with their discovery route; do not silently mix citation-chased records with database results.
8. Maintain counts at each stage so a PRISMA-style flow diagram can be produced. Do not report PRISMA compliance unless the procedure and records support it.

For reliability, a second reviewer should independently screen a sample (ideally all full-text records and a meaningful sample of titles/abstracts) when a supervisor or collaborator is available. If this is not possible, the thesis must state that screening was conducted by one reviewer and describe safeguards such as explicit criteria, recorded decisions and an audit trail.

## 7. Evidence extraction fields

Each included study receives one row in the evidence matrix. Extract only what the paper supports; use **NR** (not reported), **Unclear**, or **Not applicable** rather than guessing.

| Field | What to record |
|---|---|
| Study ID | Stable identifier, e.g. FR-0001 |
| Full citation | Authors, year, exact title, venue, volume/pages/article number |
| DOI / canonical URL | Verified DOI or stable publisher/project URL |
| Publication status | Peer-reviewed, preprint, technical report, thesis, other |
| Study type | Method, dataset, benchmark, user study, survey, system |
| Research objective | Authors' stated problem |
| Embodiment | 2D/3D, human-like/stylised/nonhuman, single/multiple |
| Behaviour channels | Face, eyes/gaze, head, speech, gesture, other |
| Input modalities | Audio, text, video, sensors, interaction events, state |
| Behaviour decision | Scripted, rule-based, reactive, context-aware, learned planner, hybrid |
| Context | Turn-taking, dialogue act, task, social role, affect labels, environment, etc. |
| Memory/state | None, within-sequence, across turns, persistent sessions; details |
| Temporal model | Frame/sequence/turn/session; timing, duration, transition constraints |
| Representation | FAP, blendshape, AU, landmarks, mesh, latent, semantic controls, other |
| Embodiment mapping | Rig-specific, retargeted, shared semantic layer, multiple rigs |
| Dataset | Name, size/splits if reported, licence/access, participant/annotation details |
| Baselines | Exact compared methods |
| Evaluation | Objective metrics, human study, protocol, sample size |
| Main findings | Findings actually reported, with relevant table/figure/section pointers |
| Limitations | Authors' stated limitations and reviewer-noted limitations separately |
| Code/model availability | Exact URL and access status checked |
| Reproducibility | Data/code/configuration availability and missing details |
| Relevance to FAGEN | Direct, supporting, peripheral; explain why |
| Evidence strength | High, medium, low with explicit rationale |
| Notes / verification | Metadata checks, uncertainty, follow-up needed |

## 8. Evidence appraisal

Do not reduce study quality to a single score. Appraise dimensions separately:

- **Methodological clarity:** Is the task, input, output and method clearly specified?
- **Evaluation validity:** Do the measures actually test the authors' claims?
- **Baseline adequacy:** Are comparisons fair and reasonably current?
- **Data suitability:** Are dataset provenance, splits, annotations and limitations described?
- **Reproducibility:** Are code, models, data, settings and protocols accessible?
- **Generalisability:** Are multiple contexts, identities, characters or embodiments tested?
- **Human evidence:** If subjective claims are made, is the participant sample and procedure adequate and reported?

Use High / Medium / Low / Unclear per dimension, with a short justification. A technically strong method paper may still have limited ecological validity; a user study may have strong perception evidence but limited reproducibility.

## 9. Specific comparison framework for integrated systems

For each highly relevant system, explicitly code whether it supports:

- multimodal conversational context;
- turn-taking and speaker/listener roles;
- facial expression, gaze and head behaviour jointly;
- behaviour selection/planning rather than only motion synthesis;
- persistent or interaction-history state;
- stable, configurable behavioural identity;
- temporal constraints and transition management;
- shared semantic representation independent of a target rig;
- transfer across photorealistic and stylised embodiments;
- separate evaluation of decision quality and animation fidelity;
- real-time operation;
- open code, models and reproducible evaluation.

Use Yes / Partial / No / Unclear and cite the exact paper section, figure, table or supplementary source. This comparison is central to testing the candidate research gap.

## 10. Synthesis plan

1. Descriptive mapping: publication year, venue, study type, behaviour channels, modalities, embodiments and datasets.
2. Method synthesis: rules, state machines, probabilistic models, neural sequence models, generative models and hybrid planners.
3. Context/memory synthesis: what information is used, how long it persists and how it changes decisions.
4. Temporal synthesis: planning horizons, timing, transition handling and coherence measures.
5. Embodiment synthesis: representations, retargeting assumptions and evidence of intent preservation.
6. Evaluation synthesis: objective/perceptual measures, human-study design and reproducibility.
7. Gap analysis: identify combinations that are genuinely underexplored, supported by the included evidence and counterexamples.
8. Research-design implications: revise RQs, hypotheses, baselines and scope based on the evidence.

Do not conduct a meta-analysis unless studies report sufficiently comparable outcomes and methods. Narrative synthesis and evidence mapping are expected to be more appropriate initially.

## 11. Search log template

| Search ID | Source/database | Date | Exact query | Filters | Results | Exported | Notes |
|---|---|---|---|---|---:|---|---|
| S-0001 | Pending | Pending | Pending | None recorded | NR | No | Pilot search not yet executed |

## 12. Screening log template

| Record ID | Citation / title | Discovery source | DOI | Title/abstract decision | Full-text decision | Exclusion reason | Reviewer | Notes |
|---|---|---|---|---|---|---|---|---|
| R-0001 | Pending | Pending | Pending | Pending | Pending | — | Pending | Template row |

## 13. Evidence matrix status

No study should be marked as fully extracted until the full text has been inspected. The exploratory review in `LITERATURE_REVIEW_AND_GAP_ANALYSIS_v0.1.md` is a discovery map, not a substitute for this process.

The first pilot batch should validate the search terms and extraction fields across:
- recent surveys of generative nonverbal facial behaviour;
- integrated embodied conversational-agent systems;
- speech-driven 3D facial animation benchmarks;
- semantic and cross-character facial retargeting;
- datasets combining facial expression, gaze and head movement.

After the pilot, revise the protocol transparently, record the version change and then conduct the main search. The final thesis should report the actual databases searched, dates, exact queries, record counts, screening decisions, limitations and deviations from this protocol.

## 14. Research integrity and interpretation safeguards

- A paper's use of the word *autonomous* does not establish autonomy under FAGEN Reborn's operational definition. Inspect what decisions the system actually makes.
- Speech-to-face synthesis is not automatically conversational behaviour planning.
- Emotion or personality labels are annotations or observer perceptions, not ground truth about an individual's internal state.
- Do not infer user traits or sensitive attributes from facial behaviour.
- Distinguish authors' claims, measured results and this reviewer's interpretation.
- Verify bibliographic metadata against publisher or DOI records before citing in the thesis.
- Respect dataset licences, consent restrictions, institutional ethics requirements and participant privacy.
- Never present search counts, included-study counts, effect sizes or experimental outcomes until they have been recorded and verified.

## 15. Immediate next actions

1. Run and log a small pilot search across accessible scholarly sources.
2. Retrieve and screen the key primary studies identified by the exploratory review.
3. Extract the first 10–15 full-text studies to test the matrix.
4. Refine the categories and protocol based on observed literature.
5. Only then expand to the full evidence set and assess the candidate research gap.

**Current conclusion:** the protocol is prepared; the systematic search, screening and evidence extraction remain outstanding.


## 16. Protocol amendment v0.2 — additional terminology and search coverage

The pilot identified an under-covered terminology area: established behaviour description/markup and animation scheduling systems. Future searches must include **Behavior Markup Language (BML)**, **SmartBody**, **SAIBA**, **FML (Function Markup Language)**, **realizer**, **behaviour scheduler**, **facial action units**, **blendshape semantics**, **rig mapping**, **semantic retargeting**, **mesh-agnostic facial animation**, and **cross-character expression transfer**. These terms are added to the strategy to reduce the risk of missing older ECA/animation work that does not use modern "LLM planner" terminology.

### Additional query families (execute and log separately)

- **Q7 — Behaviour representation and scheduling:** ("Behavior Markup Language" OR BML OR SAIBA OR "Function Markup Language" OR FML OR SmartBody) AND (facial OR gaze OR gesture OR scheduler OR realizer OR "nonverbal behavior").
- **Q8 — Semantic action-to-rig mapping:** ("facial action unit" OR FACS OR blendshape OR "facial control") AND (semantic OR mapping OR retargeting OR calibration) AND (avatar OR character OR rig).
- **Q9 — Mesh-agnostic and stylised retargeting:** ("mesh-agnostic" OR "appearance agnostic" OR "stylized character" OR "stylised character" OR "nonhuman character") AND ("facial expression" OR "facial motion") AND (retargeting OR cloning OR transfer).
- **Q10 — Integrated agent-to-animation pipeline:** (conversational OR social OR embodied OR digital human) AND (planner OR planning OR policy OR "action selection") AND (facial OR gaze OR head) AND (avatar OR character OR animation).

Do not combine all four query families into one query. Run each against each accessible database, adapt field syntax, record filters and result counts, and export records. Search-engine discovery results remain supplementary.

### New extraction fields (add to matrix)

- **Action ontology:** named action vocabulary and whether actions are communicative/functional or purely kinematic.
- **Action-to-control mapping:** explicit mapping from action semantics to rig parameters, rules, learned mapping or manual authoring.
- **Rig capability model:** whether missing controls, range limits, incompatible controls and action substitutions are represented.
- **Graceful degradation:** whether the system preserves intent when a target rig cannot express the full action.
- **Behaviour description standard:** BML/FML/other formal language or proprietary representation.
- **Temporal jitter and stability:** whether jitter, latency, transitions and long-horizon drift are measured separately.

### Amendment rationale

The additional seed papers show that mesh-agnostic expression cloning and avatar-independent blendshape prediction are established. The review must therefore inspect not just whether a representation is semantic or portable, but whether it encodes *communicative function*, how that function is realised on rigs with unequal expressive capabilities, and how degradation is detected and evaluated.

**Status after amendment:** This is a protocol amendment, not a completed database search. Search execution, exports, deduplication and formal screening are still outstanding.


## Additional query families and extraction refinements (protocol amendment v0.3; 29 November 2026)

These additions respond to prior-art evidence from BodyChat, EVA and AsapRealizer. They are protocol refinements, not completed systematic searches.

### Additional search families

**Q11 — Communicative function to behaviour mapping**
`("communicative function" OR "conversational phenomenon" OR "social signal" OR "interaction function") AND (gaze OR facial OR gesture OR nonverbal) AND (avatar OR "embodied agent" OR character)`

**Q12 — Agent-adaptive expressive realisation**
`("expressive behavior" OR "expressive behaviour" OR "behavior realization" OR "behaviour realisation") AND (personality OR "agent features" OR "communicative function" OR affect) AND (avatar OR "embodied conversational agent")`

**Q13 — Capability-aware alternative realisation**
`("alternative realization" OR "alternative realisation" OR "behavior substitution" OR "behaviour substitution" OR "functional equivalence" OR "graceful degradation") AND (avatar OR rig OR "facial animation" OR "embodied agent")`

**Q14 — Semantic face lexicon and control binding**
`("face lexicon" OR "facial lexeme" OR "face binding" OR "action unit mapping" OR "semantic facial control") AND (MPEG-4 OR blendshape OR morph OR rig OR avatar)`

### Additional extraction fields

- Function-to-signal mapping: whether communicative functions map to one or multiple signals/modalities.
- Alternative realisation repertoire: whether the system stores multiple realisations for one communicative function.
- Agent-conditioned composition: whether expressive style, personality or agent features change the composition of a behaviour.
- Embodiment capability awareness: whether the system explicitly represents available controls, ranges, dependencies and unsupported actions.
- Substitution policy: whether unavailable actions are dropped, clamped, replaced by a predefined alternative, or selected through an optimisation/learning process.
- Functional equivalence evidence: whether intended communicative function is measured by human interpretation or another validated method after substitution.
- Cross-embodiment validation: whether the same intended function is tested on rigs with deliberately different capabilities.

Protocol version 0.3 remains a living protocol. Record every later amendment and preserve the original search dates and exact queries.


## Protocol amendment v0.4 — modality availability, resource conflicts and alternative realisation (29 November 2026)

The full text of Axelsson, Buschmeier & Skantze (2022) adds an important prior-art constraint. Their review describes a multimodal feedback lexicon whose rules combine core behaviours with optional behaviours in other modalities and account for which modality is available. It further describes selecting a feedback signal that does not rely on facial cues when the face channel is occupied by a higher-priority behaviour. Kipp et al. (2010) describe abstract gaze behaviour that may be realised through eyes, head, upper body or whole-body movement. These are direct counterexamples to broad claims about modality substitution or abstract behaviour-to-embodiment mapping.

### Additional search families

- **Q15 — Modality availability and resource conflicts:** ("modality available" OR "modality availability" OR "modality conflict" OR "channel conflict" OR "resource conflict") AND (feedback OR "behavior generation" OR "behaviour generation" OR "embodied agent").
- **Q16 — Alternative signal / behaviour realisation:** ("alternative signal" OR "alternative behavior" OR "alternative behaviour" OR "signal substitution" OR "behavior lexicon" OR "behaviour lexicon") AND (communicative OR feedback OR avatar OR agent).
- **Q17 — Realisation under embodiment constraints:** ("behavior realization" OR "behaviour realisation" OR "behavior realizer" OR "behaviour realiser") AND (capability OR constraint OR unavailable OR unsupported OR rig OR embodiment).
- **Q18 — Facial control feasibility and functional preservation:** ("facial rig" OR blendshape OR "facial action unit" OR "facial control") AND (capability OR feasibility OR constraint OR "functional equivalence" OR communicative OR semantics).

### Additional extraction fields

- **Channel availability:** Are modalities represented as available/unavailable, busy/occupied, degraded, or merely assumed present?
- **Resource contention:** Can concurrent actions compete for the same channel/control? Is priority or arbitration defined?
- **Alternative signal selection:** Are alternatives manually specified, rule-selected, optimised or learned?
- **Embodiment-specific capability:** Are actual controls and ranges represented per rig, including dependencies and unsupported controls?
- **Semantic fidelity:** Is communicative function preserved by alternative realisation, and how is that tested?
- **Failure behaviour:** Does the system drop, clamp, delay, replace or re-plan an infeasible action?
- **Evidence level:** Is the mechanism a conceptual proposal, implemented system, or experimentally validated method?

### Updated interpretation

Do not frame the candidate gap as "choosing another modality when one is unavailable." That mechanism is established prior art. The review should now test a narrower technical problem: **capability-constrained selection among facial realisations on heterogeneous rigs, with explicit modelling of control availability/range/dependencies and empirical measurement of whether the intended communicative function survives.**

Even this narrower problem is not yet confirmed as novel. Search results from robotics on capability-based planning are methodological analogues, not evidence of a facial-animation contribution. Formal novelty assessment requires primary-source and implementation-level inspection.

**Status:** Protocol amendment only. Q15–Q18 have been added but not yet executed as systematic database searches.


## Protocol amendment v0.5 — Bevacqua thesis and explicit cross-embodiment mapping (29 November 2026)

The full text of Bevacqua (2009) has now been inspected. It already combines communicative-function planning, per-agent modality preferences, alternative signal-combination selection, same-modality conflict resolution, BML, MPEG-4 FAP/BAP output and an explicit Greta/AIBO embodiment comparison. The AIBO has limited facial expressivity; an ad hoc mapping maps a requested smile to tail wagging, ear movement and lights.

This evidence invalidates broad novelty claims around autonomous listener planning, modality preference, multimodal alternatives, channel conflict resolution and cross-embodiment mapping. Future searches must distinguish manually authored/ad hoc mappings from automatically inferred or generalised facial-rig capability models.

### Additional search families

- **Q19 — Automatic facial rig capability modelling:** ("facial rig" OR blendshape OR morph target OR "facial action unit") AND (capability model OR calibration OR "control range" OR dependency OR incompatibility OR "rig analysis").
- **Q20 — Automatic semantic mapping across heterogeneous facial rigs:** ("facial retargeting" OR "expression retargeting" OR "facial motion transfer") AND (automatic OR optimisation OR constraint OR semantic OR "communicative function") AND (heterogeneous OR cross-character OR multi-rig).
- **Q21 — Functional equivalence after facial realisation:** ("communicative function" OR "social signal" OR "facial feedback") AND ("functional equivalence" OR perceptual validation OR "human evaluation") AND (avatar OR rig OR retargeting).
- **Q22 — Ad hoc versus generalised embodiment adapters:** (BML OR "behavior realizer" OR "behavior realiser" OR "embodiment mapping") AND (AIBO OR robot OR avatar OR "facial rig") AND (mapping OR capability OR adaptation).

### Extraction additions

For every cross-embodiment system, record:
- whether the same semantic signal is passed unchanged to every target or rewritten per target;
- whether mapping rules are hand-authored, learned, inferred from rig metadata or optimised;
- whether the target's expressive capabilities are described declaratively;
- whether the system can detect a missing/unsupported facial control;
- whether it selects an alternative facial action or substitutes another body modality;
- whether the same communicative function is perceptually validated on each target;
- whether the implementation is demonstrated on multiple facial rigs, a facial avatar plus a robot, or only multiple renderers for one rig.

**Status:** Q19–Q22 are proposed search families only. They have not yet been run as systematic database searches.


## Protocol amendment v0.6 — topology-agnostic rig semantics and function-preserving realisation

**Amendment date:** 30 November 2026  
**Reason:** Full-text review of STEER, ROSE, Zhu & Joslin (2024) and Omens et al. (2026) shows that several proposed gaps—dyadic facial generation, semantic controls, shared cross-embodiment motion, nonhuman retargeting and rig semantic calibration—already have direct prior art.

### Revised review question

> What methods automatically infer, calibrate, represent and use the semantic capabilities and constraints of heterogeneous facial rigs, and how do they validate preservation of communicative or perceptual function when facial actions are transferred or adapted across characters with different topology, control spaces and expressive limits?

The broad autonomous-agent architecture is now treated as context and application domain, not the presumed research contribution.

### Q23–Q27 — targeted search families

- **Q23 — Topology-agnostic facial rig calibration:** ("facial rig" OR "face rig" OR blendshape OR morph target OR "muscle-based rig") AND (calibration OR auto-calibration OR "automatic rigging" OR parameterization OR parameterisation) AND (topology OR topology-agnostic OR stylized OR stylised OR nonhuman).
- **Q24 — Facial control capability inference:** ("facial animation" OR "facial rig") AND (capability OR affordance OR "control space" OR "action space" OR "control discovery" OR "rig semantics") AND (inference OR learning OR optimization OR optimisation OR automatic).
- **Q25 — Semantic facial action transfer under constraints:** ("facial expression retargeting" OR "facial motion transfer" OR "action unit retargeting") AND (semantic OR FACS OR "communicative function" OR "social signal") AND (constraint OR incompatible OR missing OR limited OR adaptation).
- **Q26 — Functional/perceptual equivalence across embodiments:** ("facial expression" OR "social signal" OR "communicative function") AND ("cross-embodiment" OR cross-character OR heterogeneous OR robot OR avatar) AND ("human evaluation" OR perception OR recognition OR equivalence).
- **Q27 — Nonhuman and highly stylized facial animation:** (nonhuman OR stylized OR stylised OR creature OR cartoon OR animal) AND ("facial rig" OR facial animation OR expression retargeting) AND (semantic OR automatic OR calibration OR generalization OR generalisation).

### Updated extraction fields

In addition to the earlier extraction fields, record:
- target representation: mesh topology, skeletal controls, blendshapes, FACS/AUs, muscle activations, latent coefficients, actuators or rendered pixels;
- whether source and target must share topology, model family, parameterization or control vocabulary;
- whether calibration is manual, supervised, self-supervised, optimization-based or learned;
- number and type of calibration probes/expressions and required capture hardware;
- whether capability ranges, dependencies, saturation, antagonistic controls and temporal limits are represented;
- how unsupported actions are handled (drop, clip, approximate, substitute, or report infeasible);
- whether preservation is evaluated geometrically, through parameter error, semantic labels, human recognition, naturalness or task success;
- whether identity, style and character-specific expressivity are evaluated separately;
- generalization across unseen rigs and out-of-distribution stylization;
- runtime, GPU/CPU requirements, authoring time and reproducibility.

### Search and screening discipline

Searches already performed in web discovery are exploratory only. They do not count as formal database searches. The formal review must:
1. Execute each search family in each selected scholarly database and record the exact database, interface, date, query, filters and hit count.
2. Export records in RIS/BibTeX/CSV and deduplicate using DOI, title and author/year.
3. Screen titles/abstracts, then full text, using two independent reviewers where feasible; if a solo review is unavoidable, document the limitation and use a second reviewer for a sample.
4. Record inclusion/exclusion decisions and reasons.
5. Perform backward and forward citation chasing on all included studies and the closest competitor papers.
6. Publish PRISMA-style flow counts only after the database exports and screening are complete.
7. Keep exploratory seed records separate from formally included studies.

**Current status:** amendment approved as protocol guidance; Q23–Q27 have not yet been executed as formal database searches. No PRISMA counts or included-study totals are claimed.


## Protocol amendment v0.7 — online constrained conversational facial realisation

**Amendment date:** 30 November 2026  
**Reason:** TopoRig establishes topology-agnostic FACS-conditioned deformation; Choi et al. establish semantic local-patch retargeting to stylized characters with target range-of-motion exploitation; Blanco i Ribera et al. establish automatic range-of-motion alignment. The previous candidate of topology-agnostic rigging or generic stylized semantic retargeting is therefore rejected.

### Revised review question

> In live embodied interaction, how do systems detect when a requested facial action is unavailable, incompatible, saturated or temporally unsafe on the current embodiment, select or construct an alternative that preserves the intended communicative function, and validate that preservation over time?

### Q28–Q31 — online feasibility, fallback and function preservation

- **Q28 — Facial action feasibility and control constraints:** ("facial animation" OR "facial rig" OR blendshape OR FACS OR "action unit") AND (feasibility OR constraint OR saturation OR incompatibility OR "range of motion" OR "control limit").
- **Q29 — Online facial behaviour fallback and substitution:** ("facial expression" OR "facial behavior" OR "facial behaviour" OR "nonverbal behavior" OR "nonverbal behaviour") AND (fallback OR substitution OR alternative OR adaptation OR "graceful degradation" OR unavailable OR conflict) AND (avatar OR robot OR agent OR rig).
- **Q30 — Communicative-function preservation under embodiment constraints:** ("communicative function" OR "social signal" OR backchannel OR feedback OR "listener response") AND (facial OR gaze OR expression) AND (capability OR constraint OR unavailable OR embodiment OR modality) AND (perception OR recognition OR human evaluation).
- **Q31 — Temporal safety and interruption in facial realisation:** (facial OR gaze OR expression OR "head movement") AND (interruption OR overlap OR conflict OR scheduling OR "temporal constraint" OR incremental) AND (realizer OR realiser OR animation OR avatar OR robot).

### Scope and construct definitions

The review must distinguish:
- **geometric feasibility:** the target mesh can be deformed without unacceptable artifacts;
- **control feasibility:** the requested rig parameters exist and can be driven within their legal ranges;
- **temporal feasibility:** the action can be executed without violating latency, continuity, synchronisation or safety constraints;
- **semantic feasibility:** the resulting movement can plausibly convey the intended communicative function;
- **perceptual preservation:** observers actually recognise the intended function in context.

A method that predicts plausible geometry does not automatically solve semantic feasibility. A method that maps an AU does not automatically preserve a conversational function. A system that substitutes a different body modality is relevant prior art but must be distinguished from facial-only alternatives.

### New extraction requirements

Record:
- whether the system detects unavailable or saturated controls at runtime;
- whether it models dependencies, antagonistic controls, control priorities or temporal locks;
- whether it has explicit alternative candidates for the same communicative function;
- whether it selects alternatives before execution or repairs motion after failure;
- whether fallback changes facial action, gaze, head movement, gesture, speech or another modality;
- whether a fallback is context-dependent and partner-aware;
- whether function preservation is tested by human recognition in interaction context;
- whether the system evaluates transition continuity, latency and recovery from interrupted actions.

**Status:** Q28–Q31 are proposed search families only. No formal scholarly database search has yet been executed. TopoRig has been added as SEED-0074; Choi et al. and Blanco i Ribera et al. were already represented in the seed register.


## Protocol amendment v0.8 — cross-modal fallback and constrained expression recognition

**Amendment date:** 30 November 2026  
**Reason:** Schwarz et al. (2026) demonstrate automated blendshape-to-actuator transfer, simulation-in-the-loop constraint handling and human emotion-recognition evaluation on a robot and avatar. Axelsson et al. (2022) explicitly describe replacing facial feedback with a non-facial signal when the face modality is occupied by a higher-priority behaviour; Bevacqua (2009) implements related multimodal signal selection. The remaining candidate must therefore be framed more precisely than generic fallback.

### Q32–Q34 — function-aware multimodal alternatives

- **Q32 — Function-to-signal alternatives under modality conflict:** ("communicative function" OR backchannel OR feedback OR "social signal") AND (alternative OR substitution OR "signal selection" OR "modality preference") AND (conflict OR occupied OR unavailable OR priority) AND (face OR gaze OR gesture OR vocal).
- **Q33 — Function preservation across alternative signals:** ("communicative function" OR "listener feedback" OR "social signal") AND (facial OR gaze OR gesture OR vocal OR multimodal) AND (recognition OR perception OR appropriateness OR "human evaluation").
- **Q34 — Capability-aware online multimodal arbitration:** (multimodal OR "embodied conversational agent" OR "social robot") AND (capability OR constraint OR actuator OR embodiment) AND (arbitration OR planner OR selection OR fallback OR substitution) AND (online OR incremental OR real-time).

### Critical comparator requirement

The review must compare any proposed method against Bevacqua (2009) and the Axelsson et al. (2022) review at the level of:
- whether a communicative function is selected before the concrete signal;
- whether candidate signals are enumerated for the same function;
- how mandatory and optional signals are filtered;
- whether modality preferences, current modality occupancy and conflicts are modelled;
- whether an alternative signal is selected when face cues are unavailable;
- whether function preservation is empirically evaluated with human observers;
- whether the process is incremental and revisable during ongoing interaction;
- whether constraints are generic modality constraints or facial-rig-specific control feasibility and temporal constraints.

A contribution cannot be claimed merely because an existing system's mapping is hand-authored. It must demonstrate a measurable improvement over its actual signal-selection and conflict-resolution behaviour.

**Status:** Q32–Q34 are proposed search families only. No formal database search has yet been executed.
