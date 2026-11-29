# Cross-Embodiment Facial Semantics and Retargeting — Prior-Art Assessment v0.1

**Date:** 29 November 2026  
**Purpose:** Test whether semantic facial-action transfer across human, stylised, nonhuman and multiple avatar rigs is a viable novelty area.  
**Status:** Targeted prior-art assessment; selected primary papers and official conference/project sources inspected. No systematic screening decisions made.

## 1. Executive finding

Cross-embodiment semantic facial animation is already an active, technically developed research area. Several studies explicitly aim to preserve the meaning/intensity of facial expression when transferring motion to stylised or nonhuman characters, or to calibrate different facial rigs so that controls have more consistent semantics.

The candidate thesis cannot claim that semantic facial transfer to stylised characters, appearance-agnostic facial motion, or rig semantic calibration is missing.

The more difficult and potentially interesting problem is the **joint validation of autonomous communicative behaviour planning and semantic realisation**: whether an action chosen for a communicative purpose by an autonomous agent can be preserved when executed on different rigs with different expressive capacities, while also remaining appropriate in context and temporally coordinated. This combined claim remains unverified; the component technologies already exist.

## 2. Zhu & Joslin (2024) — A Facial Motion Retargeting Pipeline for Appearance Agnostic 3D Characters

**Citation:** Zhu, C. & Joslin, C. (2024). "A Facial Motion Retargeting Pipeline for Appearance Agnostic 3D Characters." *Computer Animation and Virtual Worlds*, 35(6), e70001. DOI: https://doi.org/10.1002/cav.70001.  
**Sources:** https://pmc.ncbi.nlm.nih.gov/articles/PMC11653099/ ; https://onlinelibrary.wiley.com/doi/full/10.1002/cav.70001

### Demonstrated capabilities

- Interprets marker-based motion capture into FACS action-unit-related parameters and intensities.
- Builds a target face parameterisation using anatomy-inspired facial-muscle patches.
- Transfers active and passive muscle activation intensities between parameterised faces.
- Reports transfer to human, human-like and nonhuman characters, with semantic meaning/intensity preservation.
- Uses a target rig with shared topology and automatically extracted muscle patches; no whole-face blendshape set is required.
- Reports approximately 35 FPS retargeting on a consumer-level PC once motion capture and rig setup are available.

### Important limitations reported by the authors

- The target mesh must be registered to a common topology/template.
- Patch-specific scalars are manually specified in the current system.
- Highly stylised or animal-like faces may be difficult to normalise and parameterise.
- Some actions (e.g. cheek puff and lip suck) are not yet captured due to limits of the marker-based source data.
- The system is primarily a motion-capture retargeting pipeline, not an autonomous conversational behaviour planner.

### Threat to FAGEN Reborn

High for semantic, appearance-agnostic facial retargeting. It is particularly relevant because it was conducted at Carleton University in Ottawa, and it provides a concrete, locally relevant technical baseline. It does not itself establish autonomous action selection from dialogue or persistent agent policy.

## 3. Choi et al. (2025) — Deep-Learning-Based Facial Retargeting Using Local Patches

**Citation:** Choi, Y., Lee, I., Cha, S., Kim, S., Jung, S. & Noh, J. (2025). "Deep-Learning-Based Facial Retargeting Using Local Patches." *Computer Graphics Forum*, 44(1), e15263. DOI: https://doi.org/10.1111/cgf.15263.  
**Sources:** https://doi.org/10.1111/cgf.15263 ; https://diglib.cgv.tugraz.at/items/c006c775-7b18-4209-acc7-62da0f218af2

### Demonstrated capabilities

- Transfers source performance video to stylised 3D characters, including characters with substantially different facial-feature proportions.
- Uses FACS-inspired local facial patches to represent semantically corresponding source and target regions.
- Includes automatic patch extraction, reenactment and weight estimation modules.
- Reports semantic preservation of source facial expressions on stylised target characters.

### Threat to FAGEN Reborn

High for claims that facial expression semantics cannot be preserved across human-to-stylised-character transfer. It addresses a different technical layer from conversational action selection.

## 4. FreeAvatar — Expression-driven Multi-avatar Animator (SIGGRAPH Asia 2024)

**Source:** SIGGRAPH Asia 2024 technical-paper programme: https://asia.siggraph.org/2024/presentation/?id=papers_891&sess=sess117  
**Evidence level:** Official conference presentation abstract inspected; full paper not yet extracted.

The conference abstract describes an Expression-driven Multi-avatar Animator that maps expressive semantics to facial control parameters for 3D avatars and uses perceptual constraints to maintain expression consistency. It also describes dynamic identity injection for joint training across multiple avatars within one network, rather than separate decoders per avatar.

**Threat to FAGEN Reborn:** High for multi-avatar semantic expression transfer and shared models across multiple avatar identities. Full paper and implementation need inspection before detailed comparison.

## 5. Omens et al. (2026) — Improving Facial Rig Semantics for Tracking and Retargeting

**Citation:** Omens, D., Thurman, A., Yu, J. & Fedkiw, R. (2026). "Improving Facial Rig Semantics for Tracking and Retargeting." *Computer Graphics Forum*, e70417. DOI: https://doi.org/10.1111/cgf.70417.  
**Project:** https://face-calibration.github.io/

### Demonstrated capabilities

- Uses a shared rig framework for tracking and animation to reduce semantic mismatch between control systems.
- Calibrates each rig using a carefully designed set of "Simon-Says" expressions and regularisers.
- Fine-tunes the tracking rig so that tracking outputs more semantically meaningful animation controls.
- Evaluates calibration across capture conditions, trackers and rig frameworks.

### Threat to FAGEN Reborn

High for claims that semantic calibration between different facial rigs is unaddressed. It directly targets the problem of making rig controls semantically meaningful and retargetable.

## 6. Further related prior art

- **Chandran et al. (2022/2023):** "Facial Animation with Disentangled Identity and Motion using Transformers", *Computer Graphics Forum* 41(8), 267–277. DOI: https://doi.org/10.1111/cgf.14641. Separates identity and time-varying performance into distinct latent subspaces and allows identity-agnostic performance to be decoded with a new identity code.
- **AnaConDaR (2024):** anatomically constrained, data-adaptive facial retargeting with physics-based plausibility and user studies. DOI: https://doi.org/10.1016/j.cag.2024.103988. Full text should be inspected.
- **Facial rig semantics (2026):** Omens et al. provides a recent, direct comparator and should be included in any state-of-the-art rig-transfer evaluation.

## 7. Revised research implications

Do not claim novelty for:
- semantic transfer of expressions to stylised characters;
- appearance-agnostic facial motion representations;
- transfer to human, human-like and nonhuman characters;
- multi-avatar shared expression models;
- calibration of rig controls for semantic correctness;
- identity-motion disentanglement.

A possible research contribution must move beyond retargeting alone. Candidate questions:
1. Can a high-level communicative action representation (e.g. acknowledge, yield turn, show uncertainty, maintain attention) be mapped to facial/gaze/head controls while preserving the communicative function across multiple different rigs?
2. How should the planner adapt when a target rig lacks a required control or has a different expressive range?
3. Can semantic preservation be evaluated at both the action-intent level and the rendered-perception level?
4. Does explicit adaptation improve human judgements of communicative appropriateness and consistency compared with direct FACS/blendshape transfer or motion retargeting?
5. Can the same policy be tested on at least one photorealistic and one genuinely stylised rig, with controlled action stimuli and matched realisers?

These are research hypotheses, not a confirmed gap. The next step is to search for integrated systems combining LLM/agent planning with semantic multi-rig retargeting, including industry systems and animation research.

## 8. Feasibility implications

The first prototype should avoid attempting to solve generic mesh retargeting from scratch. A more feasible design is:
- choose a common semantic control vocabulary (FACS/AU-like plus gaze/head actions);
- define a rig-capability manifest for each avatar;
- build simple, explicit adapters for two deliberately different rigs;
- represent unsupported actions and expressive limits explicitly;
- measure semantic-action preservation, timing, range saturation and human perception;
- use existing retargeting methods as baselines or integration points.

The Zhu & Joslin pipeline is a particularly relevant local baseline, but access to code/data and its setup requirements must be checked. Choi et al. and Omens et al. provide additional baselines for stylised transfer and rig calibration.

## 9. Status

- Zhu & Joslin full text: inspected via PMC/Wiley indexed text.
- Choi et al. full-text abstract and official repository metadata: inspected; complete method extraction outstanding.
- FreeAvatar official SIGGRAPH programme abstract: inspected; full paper outstanding.
- Omens et al. official project page and publisher abstract: inspected; full paper/code audit outstanding.
- Chandran et al. publisher abstract: inspected.
- AnaConDaR full text: not inspected.
- Formal systematic-review eligibility decisions: not made.
- Cross-embodiment novelty: not confirmed.
