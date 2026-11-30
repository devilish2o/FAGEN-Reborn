# FAGEN Reborn — Reference Catalogue

**Snapshot:** 30 November 2026  
**Purpose:** Working bibliography for the exploratory literature review.  
**Status:** Transcribed from the pilot register; not yet a verified thesis bibliography.

## Files

- [BibTeX bibliography](fagen_reborn_references.bib) — 72 unique bibliographic works, with source links and research notes.
- [CSV reference register](fagen_reborn_references.csv) — all 73 seed IDs, preserving the duplicated Choi et al. record so its metadata discrepancy remains visible.
- [Pilot search log and annotated seed register](../docs/PILOT_SEARCH_LOG_AND_SEED_STUDIES_v0.1.md) — full provenance, observations, implications and outstanding checks.

## Reference accounting

- **73 seed IDs** are transcribed in the pilot register.
- **72 unique DOI/title-level works** are represented in the deduplicated BibTeX bibliography.
- SEED-0005 and SEED-0022 point to the same DOI (10.1111/cgf.15263) and title, but list 2024 and 2025 respectively. Both rows are retained in the CSV for traceability and combined into one BibTeX entry pending publisher-metadata verification.
- RESOURCE-0001 is the Neural Face Skinning implementation/reproducibility audit, not a separate scientific publication; it is documented in the pilot Markdown register but not counted as a bibliography entry.

## Evidence and quality warning

This is a **pilot reference collection**, not the output of a completed systematic literature review. It includes peer-reviewed papers, preprints, reviews, standards and software/documentation records. The source register records different evidence depths (full text, abstract, publisher page, repository or documentation). Do not treat every record as a formally included study.

Some entries have incomplete author lists, venue details, publication years or publication status. BibTeX notes preserve the available citation transcription rather than invent missing metadata. Verify every entry against the publisher/proceedings record before using it in a submitted thesis or proposal.

## Citation workflow

1. Import `fagen_reborn_references.bib` into Zotero, JabRef or another BibTeX-compatible manager.
2. Verify author names, title, venue, volume, issue, pages/article number, year and DOI against the authoritative publisher or proceedings page.
3. Resolve the Choi et al. 2024/2025 discrepancy before citing it.
4. Record later peer-reviewed versions of preprints without deleting their original discovery history.
5. Keep formal screening decisions and exclusion reasons in a separate review log.


## Latest prior-art assessment

See [Capability-Constrained Facial Realisation: Prior-Art Assessment](../docs/CAPABILITY_CONSTRAINED_FACIAL_REALISATION_PRIOR_ART_v0.1.md). The broad ideas of modality substitution and generic abstract-to-embodiment mapping are established prior art; the narrower facial-rig capability and functional-fidelity question remains unconfirmed.


## Critical competitor added

SEED-0036 records Bevacqua's 2009 doctoral thesis. It is a major direct competitor: communicative-function planning, per-agent modality preferences, alternative signal-combination selection, modality conflict resolution, BML/FAP/BAP realisation and Greta/AIBO cross-embodiment mapping are all described. Its AIBO mapping is ad hoc, which leaves only a narrow, unconfirmed question around automated/generalised capability modelling and empirical facial-function preservation across heterogeneous rigs.


## Modern interactive-agent references added — 30 November 2026

SEED-0037 through SEED-0046 add Greta 2.0, Social Agent, MindFlow, SCORE, GenECA, Echo, the joint personality-emotion framework, UIST uncertainty expression, RUTH and a 2026 identity-continuity thesis. The register records evidence depth and outstanding checks individually. Several entries are abstract- or metadata-level only and are not treated as completed full-text reviews.

- SEED-0047 adds Sonlu, Güdükbay & Durupinar (2021), a multimodal personality-expression framework.


## Modern interactive-agent prior-art audit

See [Modern Interactive-Agent Prior-Art Audit](../docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md) for Greta 2.0/2.1, Social Agent, MindFlow, SCORE, GenECA, Echo, personality-consistency and uncertainty-expression competitors.


## Full-duplex avatar and benchmark references — 30 November 2026

SEED-0048 through SEED-0058 add VideoFDB, FacePlex, Moshi-Face, Avatar Forcing, EvolvingAvatar, BASE, AV-Flow, Seamless Interaction, TurnBench, GENEA Challenge 2022 and Wolfert et al. (2024). See [Full-Duplex Avatar Prior-Art Audit](../docs/FULL_DUPLEX_AVATAR_PRIOR_ART_v0.1.md).


## Cross-embodiment facial references — 30 November 2026

SEED-0059 through SEED-0062 add ROSE, avatar retargeting effects on conversational communication, automatic range-of-motion facial retargeting and pose-based FACS facial retargeting. See [Full-Duplex Avatar Prior-Art Audit](../docs/FULL_DUPLEX_AVATAR_PRIOR_ART_v0.1.md).

- SEED-0063 adds INFP (CVPR 2025), an audio-driven dyadic speaking/listening head-generation system.


## Cross-temporal and interruption references — 30 November 2026

SEED-0068 adds Crook et al. on affect-aware barge-in; SEED-0070 through SEED-0073 add CTEM (CHI 2026), Cafaro et al. on facial/nonverbal interruption reactions, Kim et al. on gesture-phase interruption recovery, and Reidsma et al. on continuous virtual-human interaction. See [Modern Interactive-Agent Prior-Art Audit](../docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md).


## Dyadic listener and controllable avatar references — 30 November 2026

SEED-0064 through SEED-0067 add DIM, DiTaiListener, MagicPose and STEER. STEER is the closest current competitor to the remaining cross-rig hypothesis.


## Proactive embodied-agent reference — 30 November 2026

SEED-0069 adds ProAct (SIGGRAPH Asia 2026), a dual-system proactive embodied agent combining long-horizon social reasoning, bounded memory, proactive behaviour planning and continuous streaming body motion. The public source code is MIT-licensed; model/data terms are separate. See [Modern Interactive-Agent Prior-Art Audit](../docs/MODERN_INTERACTIVE_AGENT_PRIOR_ART_v0.1.md).
