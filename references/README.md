# FAGEN Reborn — Reference Catalogue

**Snapshot:** 29 November 2026  
**Purpose:** Working bibliography for the exploratory literature review.  
**Status:** Transcribed from the pilot register; not yet a verified thesis bibliography.

## Files

- [BibTeX bibliography](fagen_reborn_references.bib) — 33 unique bibliographic works, with source links and research notes.
- [CSV reference register](fagen_reborn_references.csv) — all 34 seed IDs, including the duplicated Choi et al. record so its metadata discrepancy remains visible.
- [Pilot search log and annotated seed register](../docs/PILOT_SEARCH_LOG_AND_SEED_STUDIES_v0.1.md) — fuller provenance, observations, implications and outstanding checks.

## Reference accounting

- **34 seed IDs** are transcribed in the pilot register.
- **33 unique DOI/title-level works** are represented in the deduplicated BibTeX bibliography.
- SEED-0005 and SEED-0022 point to the same DOI (10.1111/cgf.15263) and title, but list 2024 and 2025 respectively. They are retained as two CSV rows for traceability and combined into one BibTeX entry pending publisher-metadata verification.
- RESOURCE-0001 is an implementation/reproducibility audit for Neural Face Skinning, not a separate scientific publication; it remains documented in the pilot Markdown register but is not counted as a bibliography entry.

## Evidence and quality warning

This is a **pilot reference collection**, not the output of a completed systematic literature review. It includes peer-reviewed papers, preprints, reviews, standards and software/documentation records. The source register records different evidence depths (full text, abstract, publisher page, repository or documentation). Do not treat every record as a formally included study.

Some entries have incomplete author lists, venue details, publication years or publication status. The BibTeX entries preserve the available citation transcription in their notes rather than invent missing metadata. Verify every entry against the publisher/proceedings record before using it in a submitted thesis or proposal.

## Citation workflow

1. Import `fagen_reborn_references.bib` into Zotero, JabRef or another BibTeX-compatible manager.
2. Verify author names, title, venue, volume, issue, pages/article number, year and DOI against the authoritative publisher or proceedings page.
3. Resolve the Choi et al. 2024/2025 discrepancy before citing it.
4. Record later peer-reviewed versions of preprints without deleting their original discovery history.
5. Keep formal screening decisions and exclusion reasons in a separate review log.
