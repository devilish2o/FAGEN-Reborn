# FAGEN Reborn

**Autonomous digital humans: a multimodal AI framework for adaptive, context-aware and temporally coherent facial behaviour across photorealistic and stylised avatars.**

FAGEN Reborn is a proposed doctoral research programme building on the author's 2002 DEA work at MIRALab, University of Geneva. The project moves from designer-operated facial-animation tools towards digital humans that autonomously select, schedule and adapt observable facial and head behaviour during interaction.

## Historical foundation

The original 2002 mémoire, *MPEG-4 Facial Animation Generator — Programming Extension in VC++*, is already publicly available:

- Original mémoire: the user confirms that a public copy already exists. Its exact URL/path has not yet been independently identified, so it is not linked here pending verification.

It documents a programming extension to the existing FAGen software. It does **not** claim invention of MPEG-4 facial animation, FAPs, PCA, FAGen, or the underlying animation engine. The historical work and its collaborators/institutional context must be credited accurately.

## Research direction

The proposed system combines:
1. Multimodal perception (audio, text and interaction events).
2. Conversational and interaction-state understanding.
3. Persistent behavioural identity, memory and goals.
4. A behaviour planner that selects action, timing, intensity and duration.
5. A shared behavioural representation independent of visual style.
6. Adapters for photorealistic and stylised 3D avatars.
7. Runtime monitoring, temporal constraints and adaptation.

Autonomy is defined operationally: selecting, scheduling and adapting observable behaviour without a human animator prescribing every movement. It does not imply consciousness, sentience or genuine emotion.

## Current status

- Research proposal: preliminary v0.1.
- Implementation: not started.
- Experiments/results: none claimed.
- Dataset selection, licenses and ethics: to be verified.
- Novelty: provisional and to be tested through a structured literature review.
- Doctoral programme/supervisor: not yet selected.

## Repository map

- `docs/doctoral-proposal-v0.1.md` — research proposal and methodology.
- `docs/CONTEXT_TRANSFER.md` — project state and decisions for continuity.
- `docs/LITERATURE_REVIEW_AND_GAP_ANALYSIS_v0.1.md` — preliminary literature synthesis and candidate research gap.\n- `docs/SYSTEMATIC_LITERATURE_REVIEW_PROTOCOL_v0.1.md` — review protocol; screening and search execution remain in progress.\n- `docs/PILOT_SEARCH_LOG_AND_SEED_STUDIES_v0.1.md` — 26 seed records and pilot search history; not a completed systematic review.\n- `docs/FULL_TEXT_COMPETITOR_ANALYSIS_v0.1.md` — comparative analysis of direct systems.\n- `docs/GLARE_2026_PRIOR_ART_ASSESSMENT_v0.1.md` — focused assessment of GLARE.\n- `docs/DYADIC_INTERACTIVE_GENERATION_PRIOR_ART_v0.1.md` — ARIG, INFP and Learning to Listen.\n- `docs/LLM_BEHAVIOUR_PLANNING_AND_PERSONALITY_PRIOR_ART_v0.1.md` — AgentAvatar, Social Agent, GenECA and personality-conditioned scheduling.\n- `docs/CROSS_EMBODIMENT_FACIAL_SEMANTICS_PRIOR_ART_v0.1.md` — semantic facial retargeting and rig calibration.\n- `docs/SYSTEMATIC_LITERATURE_REVIEW_PROTOCOL_v0.1.md` — amended v0.2 search coverage and extraction fields.
- `CHANGELOG.md` — dated project history.
- `research/` — future literature review, datasets and experiments.
- `src/` — future implementation.
- `tests/` — future tests.
- `results/` — reproducible, non-sensitive results only.

## Research principles

- Preserve historical attribution and distinguish the 2002 engineering work from the proposed new research.
- Treat hypotheses as hypotheses, never as results.
- Verify dataset/model/asset licenses before use.
- Obtain institutional ethics approval before collecting human-participant data.
- Do not publish private participant data, restricted datasets, credentials, secrets or unlicensed assets/weights.
- Separate behavioural decision quality from visual realism in evaluation.
- Prefer reproducible baselines, ablations and documented experiments.

## Initial technical direction

Python 3, NumPy, SciPy, PyTorch, audio tooling, OpenCV and Blender. Begin with small models and lightweight assets on personal hardware; use cloud GPUs only when justified and affordable. Use C++/GPU optimisation only when profiling demonstrates a need.

## Preliminary literature

The literature work has progressed from an exploratory synthesis to a pilot competitor analysis with 34 pilot records and several focused prior-art assessments. The systematic search, eligibility screening, full-text extraction and formal synthesis are still in progress. No final research gap or novelty claim has been established.

## Contributions

Contributions, issues and research discussion are welcome. Please distinguish verified findings from proposals and hypotheses.


## Additional prior-art assessment

- `docs/BML_SAIBA_AND_BEHAVIOUR_REALISATION_PRIOR_ART_v0.1.md` — foundational BEAT, SAIBA/FML/BML, SmartBody, Greta and Elckerlyc comparison. It narrows the provisional question to capability-aware alternative realisation that preserves communicative function across rigs. This is not yet a confirmed research gap.


The pilot register includes papers, standards and implementation records. Its 34-record count is exploratory only; formal eligibility screening and the included-study count remain zero. The review protocol has been amended through v0.3 to include communicative-function mapping, agent-adaptive expressive realisation and capability-aware alternative realisation.


## Reference library

- `references/README.md` — reference catalogue, citation workflow and evidence caveats.
- `references/fagen_reborn_references.bib` — importable working BibTeX bibliography (33 unique works).
- `references/fagen_reborn_references.csv` — structured register preserving all 34 seed IDs and source/evidence notes.

The pilot register contains 34 seed IDs but 33 unique works after identifying the same Choi et al. DOI under SEED-0005 and SEED-0022 (year discrepancy 2024/2025). Verify publisher metadata before formal citation. RESOURCE-0001 is an implementation audit, not a publication.


### Latest literature-review development (29 November 2026)

The pilot register now contains 35 seed IDs (34 unique bibliographic works; SEED-0005/0022 remain duplicate records for one DOI). SEED-0035 adds Kipp et al. (2010), whose full text describes abstract BML behaviours with alternative embodiment-specific realisations (e.g. gaze through eyes, head, upper body or whole-body movement). Full-text assessment of Axelsson et al. (2022) also confirms prior art for selecting feedback signals according to modality availability and avoiding an occupied facial channel. Consequently, modality substitution and generic semantic-to-embodiment mapping are not defensible novelty claims. The candidate question is narrowed to capability-constrained facial realisation on heterogeneous rigs and empirically validated preservation of communicative function. This remains unconfirmed; see [the focused prior-art assessment](docs/CAPABILITY_CONSTRAINED_FACIAL_REALISATION_PRIOR_ART_v0.1.md).


### Critical prior-art discovery — Bevacqua (2009)

The full doctoral thesis is now in the pilot reference catalogue as SEED-0036. It already implements communicative-function-driven multimodal behaviour selection, per-agent modality preferences, signal-combination filtering/ranking, same-modality conflict resolution, BML, MPEG-4 FAP/BAP output and an ad hoc mapping to AIBO to accommodate limited facial expressivity. This is a major competitor. Generic autonomous behaviour planning, modality substitution and cross-embodiment mapping are not defensible novelty claims. The remaining candidate is limited to automated/generalised capability modelling and validated facial-function preservation across heterogeneous rigs; this is unproven. See [the focused prior-art assessment](docs/CAPABILITY_CONSTRAINED_FACIAL_REALISATION_PRIOR_ART_v0.1.md).


## Latest research audit

- [Competitor implementation audit v0.1](docs/COMPETITOR_IMPLEMENTATION_AUDIT_v0.1.md)
- [Capability-constrained facial realisation prior-art assessment](docs/CAPABILITY_CONSTRAINED_FACIAL_REALISATION_PRIOR_ART_v0.1.md)


- [Modern interactive-agent prior-art audit v0.1](docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md)


- [Full-duplex avatar prior-art audit v0.1](docs/FULL_DUPLEX_AVATAR_PRIOR_ART_v0.1.md)

- [Cross-embodiment functional equivalence audit v0.1](docs/CROSS_EMBODIMENT_FUNCTIONAL_EQUIVALENCE_AUDIT_v0.1.md)


## Current research audit (30 November 2026)

The central autonomous-agent architecture is not being treated as novel. The latest competitor audit includes STEER, ROSE, Zhu & Joslin, Omens et al., ProAct, DIM, DiTaiListener and Bevacqua.

- [Direct Competitor Matrix](docs/DIRECT_COMPETITOR_MATRIX_v0.1.md)
- [Modern Interactive-Agent Prior-Art Audit](docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md)
- [Systematic Literature Review Protocol](docs/SYSTEMATIC_LITERATURE_REVIEW_PROTOCOL_v0.1.md) — content amended to v0.6; formal database searches remain outstanding.
- [Pilot Search Log and Seed Studies](docs/PILOT_SEARCH_LOG_AND_SEED_STUDIES_v0.1.md)

Current candidate research direction: robust semantic facial control across heterogeneous rigs, with topology-agnostic capability inference and function-preserving constrained realisation. This is a hypothesis only, not a confirmed gap or novelty claim.


### Additional audit update — TopoRig and constrained robot transfer (30 November 2026)

- TopoRig establishes topology-agnostic FACS-conditioned facial deformation on unseen mesh topologies; Choi et al. and Blanco i Ribera et al. establish stylized semantic retargeting and range-of-motion alignment.
- Schwarz et al. (2026) demonstrate blendshape-to-actuator mapping, simulation-in-the-loop constraints and human evaluation across human, avatar and robot expressions.
- These findings further narrow the only remaining candidate to online dialogue-level communicative-function preservation, arbitration and cross-modal fallback under facial capability and temporal constraints. Bevacqua and the Axelsson review already provide strong prior art for alternative signal selection and modality conflicts.
- Added SEED-0074 (TopoRig) and SEED-0075 (Schwarz et al.). The pilot CSV now has 75 unique seed IDs; the deduplicated BibTeX has 74 entries.
- Protocol content amended to v0.8; Q28–Q34 are proposed search families, not completed database searches.
