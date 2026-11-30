# FAGEN Reborn — Capability-Constrained Facial Realisation: Prior-Art Assessment v0.1

**Date:** 29 November 2026  
**Status:** Targeted full-text assessment; exploratory, not a completed systematic review.  
**Purpose:** Reassess the candidate novelty around alternative realisation when an embodiment cannot express a preferred behaviour.

## 1. Executive finding

The broad proposition that an embodied agent should select an alternative signal when a modality is unavailable or occupied is **not novel**.

Two important prior-art findings directly constrain the proposal:

1. Axelsson, Buschmeier and Skantze (2022) review a multimodal feedback lexicon in which rules specify core behaviours, allow additional behaviours in other modalities, and account for which modality is available. They explicitly describe avoiding facial feedback when the face modality is occupied by a higher-priority behaviour, selecting a signal that does not rely on facial cues instead.
2. Kipp et al. (2010) describe abstract BML behaviours and a realisation-planning layer that maps them to executable presentation. Their example of gaze is explicitly independent of whether it is realised by eye movement, head turn, upper-body movement or whole-body repositioning.

Therefore, FAGEN Reborn must not claim novelty for selecting another modality when a channel is unavailable or occupied; representing communicative behaviour abstractly and realising it on a concrete embodiment; mapping a gaze intent to different physical channels; or multimodal feedback lexicons and behaviour scheduling in general.

## 2. Evidence inspected

### 2.1 Axelsson, Buschmeier & Skantze (2022)

**Citation:** Axelsson, A. A., Buschmeier, H. & Skantze, G. (2022). “Modeling Feedback in Interaction With Conversational Agents—A Review.” Frontiers in Computer Science, 4. DOI: https://doi.org/10.3389/fcomp.2022.744574

**Evidence:** Full publisher text inspected, particularly Sections 3.4–3.6.

The review describes Bevacqua's multimodal feedback lexicon: a rule captures core behaviours for a feedback function; additional behaviours on other modalities may be added; the model accounts for which modality is currently available; and if the face modality is already occupied by a higher-priority behaviour, the system should choose feedback that does not rely on facial cues.

The review also reports that signals can be synonymous or polysemous: multiple signal forms may express a similar function, while one form may be interpreted in different ways. Replacing one signal with another therefore cannot be assumed to preserve communicative meaning without evidence.

The authors identify the choice of feedback function and form as less understood than timing, and call for stronger integration with language understanding, dialogue state and dialogue management.

**Interpretation:** Direct counterexample to broad modality-availability and alternative-feedback novelty claims. The inspected sections do not establish a general per-rig facial capability model or a quantitative optimisation method for choosing among facial-control configurations.

### 2.2 Kipp et al. (2010)

**Citation:** Kipp, M., Heloir, A., Schröder, M. & Gebhard, P. (2010). “Realizing Multimodal Behavior: Closing the gap between behavior planning and embodied agent presentation.” Proceedings of IVA 2010, 57–63.

**Evidence:** Full paper PDF inspected.

The paper distinguishes abstract BML behaviour specifications from executable presentation scripts. It describes a realisation-planning stage, behaviour lexicons, timing-constraint solving and a concrete presentation layer. Its gaze example explicitly permits different physical realisations: eyes, head, upper body or whole-body repositioning.

**Interpretation:** Direct counterexample to claims that abstract behaviour representations and embodiment-specific alternative realisation are new. Further code-level inspection is needed to determine whether the implementation models control capabilities and constraints declaratively or relies on manually authored mappings.

### 2.3 Capability-based planning in robotics

Buehler and Pagnucco (AAAI 2014), “A Framework for Task Planning in Heterogeneous Multi Robot Systems based on Robot Capabilities,” provides an adjacent methodological precedent for platform-independent capability models used in planning across heterogeneous robots.

This is not direct facial-animation prior art. It demonstrates that capability-aware planning is an established general AI/robotics concept, so a thesis cannot claim capability-aware planning in the abstract as new. The contribution, if any, must be specific to facial behaviour, communicative semantics, constraints and validated realisation.

## 3. Revised candidate research question

> Can a facial behaviour realiser select feasible, embodiment-specific alternatives for a specified communicative function across heterogeneous facial rigs, while maintaining measurable communicative-function fidelity and temporal coherence?

This is a **question to investigate**, not a novelty claim.

Potential technical elements to test:
1. A per-rig capability descriptor covering available controls, semantic meaning, ranges, dependencies, conflicts, update rate and known limitations.
2. A repertoire of candidate facial realisations linked to a communicative function, not merely to an emotion label or animation clip.
3. A feasibility evaluator that checks whether a candidate can be expressed on a target rig.
4. A selection method that balances functional fidelity, perceptual clarity, naturalness, identity/style constraints and temporal cost.
5. A monitor that detects unavailable controls, saturation, conflicts and failed realisation.
6. A validation protocol that tests whether observers infer the intended communicative function across rigs with deliberately different capabilities.

Do not assume these elements are novel individually. Their combination and evaluation must be compared against prior systems and primary implementations.

## 4. Distinctions that must be maintained

| Concept | Established prior art | Potential remaining question |
|---|---|---|
| Modality availability | Bevacqua feedback lexicon, as described by Axelsson et al. (2022) | Does availability include detailed per-rig facial control capability and dependencies? |
| Channel conflict | Review describes face channel occupied by higher-priority behaviour | Are facial-control conflicts and range saturation modelled beyond modality-level arbitration? |
| Abstract behaviour to embodiment | BML/SAIBA and Kipp et al. (2010) | Is there a general declarative facial capability model and automated selection among feasible alternatives? |
| Alternative physical realisation | Gaze through eyes, head, upper body or whole body in Kipp et al. | What is distinctive about facial-specific alternatives across rigs with different expressive affordances? |
| Semantic preservation | Communicative function and signal meaning are studied; signal forms may be ambiguous | Can functional equivalence be operationalised and measured across heterogeneous facial embodiments? |
| Capability-based planning | Established in robotics | Does the facial domain require a new representation, objective or evaluation method? |

## 5. What would constitute a meaningful contribution?

A credible contribution would need to go beyond a lookup table that maps an unavailable control to a substitute.

A stronger hypothesis is a capability-constrained facial realisation model with:
- a machine-readable representation of rig capabilities and constraints;
- candidate realisations semantically linked to communicative functions;
- automatic feasibility checking and selection;
- explicit handling of partial capability, saturation, conflicts and missing controls;
- a measurable functional-fidelity objective;
- temporal and identity/style constraints;
- comparative evaluation against fixed mappings, simple fallback rules and rig-specific authored baselines.

The key empirical test is not whether the animation can be rendered. It is whether people interpret the alternative realisation as communicating the intended function, and whether that interpretation remains stable across substantially different rigs.

## 6. Required experiments if the gap survives

1. **Capability-profile construction:** Create several target rigs with controlled differences in available controls, range, coupling and expressive resolution. Document descriptors and calibration.
2. **Function/repertoire definition:** Select a small, defensible set of conversational functions (e.g. acknowledgement, uncertainty, turn-yielding, clarification initiation). Avoid claiming universal emotional ground truth.
3. **Baseline comparison:** Compare direct mapping, clamp/drop behaviour, hand-authored fallback, and capability-aware selection.
4. **Feasibility metrics:** Measure unsupported-control requests, constraint violations, saturation, fallback frequency, latency and runtime cost.
5. **Temporal metrics:** Measure transition discontinuity, jitter, overlap/conflict and completion within timing constraints.
6. **Human evaluation:** Test intended-function recognition, ambiguity, appropriateness and naturalness across rigs. Use a preregistered protocol and appropriate ethics review.
7. **Cross-embodiment analysis:** Hold the communicative function constant while varying rig capabilities, then test whether function recognition remains stable.
8. **Ablations:** Remove capability descriptors, functional-fidelity scoring, conflict handling and temporal constraints one at a time.

The experimental design must separate planner correctness from animation fidelity and rendering quality.

## 7. Limitations and open questions

- Bevacqua's 2009 doctoral thesis has now been retrieved and inspected in full-text form. The code and complete lexicon have not yet been audited.
- Kipp et al. (2010) has been inspected at full-text level, but its code and behaviour lexicon implementation have not been audited.
- EVA, Greta, SmartBody, AsapRealizer and newer semantic retargeting systems still require targeted implementation-level comparison.
- Robotics capability-planning literature is adjacent and cannot establish a gap in facial animation.
- No systematic database search has yet been completed for the new Q15–Q18 query families.
- No formal included-study count, PRISMA flow or final novelty conclusion is available.

## 8. Immediate next work

1. Audit Bevacqua's complete backchannel lexicon, source code and AIBO mapping.
2. Inspect EVA's full text and implementation for agent-conditioned composition and alternative realisation.
3. Audit Greta, SmartBody and AsapRealizer for unsupported controls, occupied channels and embodiment limitations.
4. Search Q15–Q22 across scholarly databases and record exact queries and result counts.
5. Expand the competitor matrix to distinguish modality availability, channel occupancy, rig capability, control feasibility and functional-fidelity evaluation.
6. Only after this work, decide whether the narrowed candidate is doctoral-level novelty or an engineering integration.

## References

- Axelsson, A. A., Buschmeier, H. & Skantze, G. (2022). “Modeling Feedback in Interaction With Conversational Agents—A Review.” Frontiers in Computer Science, 4. https://doi.org/10.3389/fcomp.2022.744574
- Kipp, M., Heloir, A., Schröder, M. & Gebhard, P. (2010). “Realizing Multimodal Behavior: Closing the gap between behavior planning and embodied agent presentation.” Proceedings of IVA 2010, 57–63. https://www.dfki.de/fileadmin/user_upload/import/5213_kipp_etal2010.pdf
- Buehler, J. & Pagnucco, M. (2014). “A Framework for Task Planning in Heterogeneous Multi Robot Systems based on Robot Capabilities.” Proceedings of AAAI 2014. https://cdn.aaai.org/ojs/9056/9056-13-12584-1-2-20201228.pdf

## 9. Critical competitor: Bevacqua (2009) doctoral thesis

**Citation:** Bevacqua, E. (2009). *Computational model of listener behavior for Embodied Conversational Agents*. PhD thesis. The 2022 review cites Université Paris; the thesis front matter lists Université Paris 8 and Università degli Studi di Roma "La Sapienza". Full text: https://paris8-omekas.s3.nl-ams.scw.cloud/original/b7bff0431aef136d75aa95904c42c3f65e2a170e.pdf

This is a substantially stronger competitor than the review's summary alone suggests. The full thesis describes:

- **Communicative functions:** a Listener Intent Planner and backchannel lexicon represent functions such as agreement, disagreement, understanding, non-understanding, interest and related listener intentions.
- **Agent-specific behaviour:** a baseline encodes preferences across face, head, gaze, gesture and torso, plus expressive parameters. A dynamicline combines this baseline with the current intention/state.
- **Alternative selection:** the behaviour planner enumerates possible combinations from a behaviour set, filters combinations against mandatory signals and logical rules, then prioritises remaining combinations according to modality preferences.
- **Temporal and resource coordination:** BML carries behaviour timing; the realiser synchronises modalities and resolves conflicts between signals using the same modality.
- **Cross-embodiment operation:** the same listener system is connected to Greta and an AIBO robot using BML as the abstract control language.
- **Limited expressivity:** AIBO has limited facial expressivity. The thesis says its mapping is ad hoc; a requested smile is mapped to tail wagging, ear movement and lights.

This establishes prior art for much more than simple modality availability. It includes communicative-intention-driven signal selection, agent-specific modality preferences, multimodal combinations, channel-conflict handling, MPEG-4 facial/body output and a cross-embodiment mapping that compensates for limited facial expressivity.

### Consequence for the candidate gap

The candidate must not claim:
- autonomous communicative-function-to-signal planning in general;
- selection of multimodal alternatives according to agent modality preferences;
- resolving same-modality conflicts;
- abstract BML signal descriptions independent of a particular animation engine;
- mapping a facial signal to another embodiment's available physical output;
- adapting an agent's behaviour style to stable agent-specific preferences.

A much narrower possible distinction remains: **automated, generalisable capability modelling and realisation selection for heterogeneous facial rigs**, as opposed to manually authored signal combinations and ad hoc mappings between a small number of embodiments. It would need to model facial controls, ranges, dependencies, saturation and incompatibilities, then show experimentally that a selected facial alternative preserves a specified communicative function across rigs.

Even this is only a hypothesis. Bevacqua's system already enumerates signal combinations, filters them with logic rules, ranks them by modality preferences and demonstrates Greta/AIBO mapping. The thesis's code, full lexicon and exact AIBO implementation must be inspected before asserting that capability-aware selection is absent.

### Revised next checks

1. Audit the thesis's complete backchannel lexicon and selection rules (Sections 5.4, 6.4 and 7.6).
2. Inspect the source code and repository resources referenced by the thesis, if publicly available.
3. Determine exactly how AIBO mappings are specified, whether they are manually authored and whether any capability description is encoded.
4. Compare against modern Greta, SmartBody, AsapRealizer, EVA and facial retargeting implementations.
5. Search for automatic rig capability inference, facial-control calibration and functional-equivalence optimisation.
6. Treat any resulting thesis claim as a comparison with Bevacqua (2009), not as a generic new architecture.



## 10. Revised position after inspecting Bevacqua (2009)

The full doctoral thesis materially changes the prior-art assessment. It already implements:
- communicative-intention-based listener behaviour planning;
- agent-specific modality preferences and expressivity baselines;
- generation and filtering of alternative multimodal signal combinations;
- ranking of combinations according to the agent's modality preferences;
- conflict resolution for signals using the same modality;
- BML output and MPEG-4 FAP/BAP animation;
- a shared listener system connected to Greta and AIBO;
- an ad hoc mapping from a requested smile to AIBO tail wagging, ear movement and lights because AIBO has limited facial expressivity.

This means the thesis already demonstrates a system-level pattern close to the broad FAGEN Reborn proposal. It is not sufficient to describe the intended research as a new autonomous multimodal planner, an agent with modality preferences, or a cross-embodiment signal adapter.

The narrowed candidate must now be stated as a possible advance over Bevacqua's manually specified signal sets and ad hoc AIBO mapping: automatic/generalised modelling of heterogeneous facial-rig capabilities and selection among facial-specific realisations, with empirical validation of communicative-function preservation. The existence of such a gap is not established. Search Q19–Q22, code-level competitor audits and systematic database searches are required.

The review protocol has been amended to v0.5 accordingly.


## 11. Expanded competitor audit — 30 November 2026

### 11.1 Bevacqua (2009): primary thesis and public implementation evidence

**Primary source:** Bevacqua, E. (2009), *Computational model of listener behavior for Embodied Conversational Agents*, doctoral thesis, Université Paris 8 / Università degli Studi di Roma "La Sapienza". [Full thesis PDF](https://paris8-omekas.s3.nl-ams.scw.cloud/original/b7bff0431aef136d75aa95904c42c3f65e2a170e.pdf).

The original institutional-hosted PDF was inspected, including Sections 5.4, 6.4, 7.6, 9.4.2 and 10.3.

**Directly established by the thesis:**
- A backchannel lexicon associates communicative intentions with sets of multimodal signals. Each behaviour set contains a name, candidate signals, a mandatory core and logical implications/constraints.
- Alternative facial signals are explicitly represented. The thesis example for refusal permits frown, lip tension, or their combination, with probabilities.
- Signal selection enumerates candidate combinations, rejects combinations that fail mandatory/core and logical constraints, and ranks remaining candidates using the agent's modality preferences.
- Agent baselines specify modality preferences across face, head, gaze, gesture and torso, plus expressivity parameters including frequency, speed, spatial volume, energy, fluidity and repetitivity.
- A dynamicline combines baseline tendencies with the current communicative intention/state.
- The realiser synchronises modalities, resolves same-modality conflicts and generates MPEG-4 animation for Greta.
- The system was connected to Greta and AIBO. The same BML-level head-nod/smile request was translated to FAPs for Greta and mechanical movements for AIBO. The thesis explicitly calls the AIBO mapping ad hoc; a requested smile triggered tail wagging, ear movement and lights.
- The thesis's Section 10.3 identifies improving the backchannel-selection algorithm as future work, evidence that the reported selection method was an initial approach rather than a complete general solution.

**Public code discovery:** the public [Greta repository](https://github.com/isir/greta) contains source files attributed to Bevacqua and related planner components:
- [BackchannelTrigger.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/ListenerIntentPlanner/src/greta/core/intentplanner/listener/BackchannelTrigger.java) — configurable listener backchannel trigger rules.
- [SignalSelector.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/BehaviorPlanner/src/greta/core/behaviorplanner/SignalSelector.java) — selector interface taking intention, behaviour set, dynamic line and existing signals.
- [MultimodalSignalSelector.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/BehaviorPlanner/src/greta/core/behaviorplanner/MultimodalSignalSelector.java) — candidate generation and selection using modality activation and time available in each modality.
- [BehaviorSet.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/BehaviorPlanner/src/greta/core/behaviorplanner/lexicon/BehaviorSet.java) — stores signal sets, combinations and logical constraints.
- [DynamicLine.java](https://github.com/isir/greta/blob/5737df1452e0be1c300f67aa512c0f685e91b3c9/core/BehaviorPlanner/src/greta/core/behaviorplanner/baseline/DynamicLine.java) — stores modality-specific expressivity parameters.

**Implementation-audit boundary:** these files confirm substantial implementation of the planner/selector concepts. The AIBO-specific mechanical adapter was not located in the public Greta repository during this audit. Therefore, the thesis is primary evidence for the AIBO demonstration, while the current public repository is evidence for the Greta-side planner implementation. This is not a complete build/run/reproduction audit of Greta.

### 11.2 EVA Framework (Mlakar, Kačić & Rojc, 2014)

**Citation:** “Describing and Animating Complex Communicative Verbal and Nonverbal Behavior Using Eva-Framework.” DOI: https://doi.org/10.1080/08839514.2014.905819.

The publisher-accessible text establishes:
- EVA-Script is an intermediate representation between high-level descriptions such as BML and the animation engine.
- Behaviour events are hierarchically composed from independent motion segments, templates and low-level control keys.
- Segments expose temporal, spatial, structural and expressive parameters.
- Behaviour templates can be adapted to agent expressive features, personality and communicative function.
- Motion can be adjusted online, interrupted, overridden and recovered.
- The framework describes real-time conversion from EVA-Script XML into ordered frame-based poses.

**Implication:** generic expressive templates, personality-conditioned motion, hierarchical control-key composition and online modification are not safe novelty claims. Full source-code availability and exact facial-rig capability handling remain unverified.

### 11.3 AsapRealizer: source-level confirmation of face binding

The public [AsapRealizer FaceBinding.java](https://github.com/ArticulatedSocialAgentsPlatform/AsapRealizer/blob/3fe04c64f4487ff5895c21031ad49c171f7ad8cd/Engines/AsapFaceEngine/src/asap/faceengine/facebinding/FaceBinding.java) states that BML is mapped to face units and that different avatars have different face bindings because some support morphs while others FAPs. Its implementation checks BML behaviour type/namespace and binding constraints, instantiates the configured face unit and maps parameters.

This is a concrete source-level example of embodiment-specific face-unit bindings. It does not, from the inspected code, establish automatic discovery or inference of the target avatar's capabilities.

### 11.4 SmartBody: source-level evidence

The public SmartBody BML face parser ([bml_face.cpp](https://github.com/worldforge/smartbody/blob/2b0e1dd7e1e1a5c9d7546fd5be2e85f01ef56776/libs/smartbody/SmartBody-bml/src/bml/bml_face.cpp)) parses FACS face requests, AU identifiers, weights and optional side information. The parser returns no face request when the type is not FACS or the AU is invalid. This demonstrates a concrete face-control interface and rejection of unsupported/invalid request forms, but not a general semantic capability discovery system.

The official SmartBody site advertises online retargeting, autorigging/autoskinning and runtime behaviour transfer. These are project capability statements, not a complete independent evaluation.

### 11.5 Modern automatic rigging makes the original candidate narrower still

**TopoRig (Fleet et al., 2026).** [Paper](https://arxiv.org/abs/2609.15746) · [Project/code](https://andrewjmfleet.github.io/TopoRig/) · [GitHub](https://github.com/TaatiTeam/TopoRig). It predicts FACS-conditioned deformations directly on vertices of unseen mesh topologies, preserves mesh connectivity, and reports evaluation on held-out identities. Its reported geometric error measures agreement with reference expressions, not communicative-function recognition.

**OmniFaceRig (Wang et al., 2026).** [Paper](https://arxiv.org/abs/2606.08043) · [Project page](https://omnifacerig.github.io/) · [Code and dataset](https://github.com/facebookresearch/omnifacerig). The project reports automatic FACS rig generation across humans, humanoids and animals, up to 155 blendshapes, and an open benchmark release. The repository reports 1,345 assets in its v1 release. The research materials are distributed under a FAIR Noncommercial Research License, so usage restrictions must be reviewed before adoption.

These systems address rig construction and expression deformation, not the complete problem of conversational intent planning, persistent interaction state or human-validated communicative-function preservation. However, they make “automatic rig capability modelling” or “topology-agnostic facial rigging” alone indefensible as a new thesis contribution.

## 12. Revised competitor matrix

| System/work | Behaviour planning / intent | Agent adaptation | Temporal / conflict handling | Embodiment / rig adaptation | Public implementation evidence | Remaining distinction |
|---|---|---|---|---|---|---|
| Bevacqua (2009) | Communicative functions, backchannel selection | Modality preferences and expressivity baseline | BML timing; same-modality conflicts; initial selection method | Greta FAPs; ad hoc AIBO mechanical mapping | Greta listener/planner source found; AIBO adapter not located | No demonstrated automatic facial-rig capability inference or modern cross-rig function-preservation benchmark in inspected evidence |
| EVA (2014) | Communicative-function-conditioned motion templates | Personality/expressivity parameters | Hierarchical temporal structure, interruption, override/recovery | Control-key and motion-template abstraction | Publisher text inspected; code audit not done | Specific automatic rig inference and function-preservation evaluation unverified |
| Kipp et al. (2010) | BML realisation planning | Behaviour lexicons | Timing constraints and executable presentation planning | Abstract behaviour to presentation layer | Full paper inspected; implementation audit incomplete | No evidence yet of automatic facial-rig capability inference |
| AsapRealizer | BML behaviour to face units | Per-avatar binding | BML synchronisation | Explicit face bindings for morphs/FAPs and constraints | FaceBinding source inspected | Binding configuration is not automatic capability discovery |
| SmartBody | BML-to-animation realiser | Character-specific runtime | BML scheduling and real-time controllers | Face AU/FACS parser; project claims runtime retargeting/autorigging | BML face parser source inspected | General communicative-function fidelity across automatically profiled rigs unverified |
| Zhu & Joslin (2024) | Not a conversational planner | Not central | Motion retargeting | Anatomy-inspired semantic retargeting across human-like/nonhuman faces | Full paper inspected | Not a conversational intent planner |
| TopoRig (2026) | FACS-conditioned deformation, not dialogue planning | Identity/topology generalisation | Per-expression inference | Topology-preserving FACS deformation | Paper, project and public code/dataset located | Communicative intent selection and human semantic-function validation not the focus |
| OmniFaceRig (2026) | FACS rig construction, not dialogue planning | Character/topology category handling | Not an interaction planner | Automatic FACS rigs and inner-mouth construction | Paper, project and public dataset/code located | Behaviour planning and communicative-function preservation not the focus |

This matrix is a targeted audit, not an exhaustive systematic-review result. “Not verified” means no evidence was established in the inspected materials; it does not prove the capability is absent.

## 13. Current novelty verdict

The following claims are **closed as novelty claims**:
- autonomous communicative-function-to-signal planning in general;
- multimodal signal alternatives and modality preference;
- abstract behaviour representation separated from animation controls;
- expressive, personality-conditioned motion templates;
- interruption and recovery as general capabilities;
- BML-to-FAP or BML-to-morph binding;
- generic cross-embodiment mapping;
- automatic FACS rigging or topology-agnostic facial deformation as standalone contributions.

The following is a **possible research direction, not yet an established gap**:

> A conversationally grounded, persistent and temporally coherent nonverbal behaviour controller that is evaluated for communicative appropriateness and behavioural consistency across modern heterogeneous avatar rigs, with explicit separation between (a) intent/behaviour decisions, (b) rig-specific facial motion realisation and (c) perceptual interpretation by human observers.

Even this needs a systematic review of modern interactive agents and an exact comparison with Greta 2.0, EVA, SmartBody, Elckerlyc, and recent generative conversational agents. The research may need to narrow to one measurable problem, such as long-horizon consistency under interruption or context-sensitive facial behaviour selection under uncertain conversational state.

## 14. Audit limitations and next research decisions

- The Bevacqua thesis was inspected at primary-source level. Public Greta planner source was inspected selectively, not compiled or executed. The AIBO mechanical adapter was not located.
- EVA was inspected through publisher-accessible text, not through its source code.
- AsapRealizer and SmartBody were inspected selectively at source level, not built or benchmarked.
- TopoRig and OmniFaceRig were identified with public repositories/datasets; their full installation, licensing and reproducibility audits remain outstanding.
- No Scopus, Web of Science, ACM Digital Library or IEEE Xplore export has been screened. No PRISMA counts or final systematic-review inclusion count may be claimed.

Next priority: stop treating automatic rigging as the candidate gap. Complete the modern interactive-agent comparison, then test whether a tightly bounded question around long-horizon conversational coherence, interruption recovery, or uncertainty-aware nonverbal behaviour planning remains both novel and experimentally feasible.
