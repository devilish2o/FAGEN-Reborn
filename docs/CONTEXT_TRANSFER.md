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
The user's 2002 DEA mémoire, *MPEG-4 Facial Animation Generator — Programming Extension in VC++*, University of Geneva, MIRALab, is publicly available and linked from the repository README. It documents a programming extension to existing FAGen software, including PCA-related integration; FAP editing/manipulation, weighting, blending, extraction and interpolation; waveform/audio tools; eyebrow controls; synchronised playback/threading; and keyframe improvements.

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
