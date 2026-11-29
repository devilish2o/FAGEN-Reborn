# BML, SAIBA and Behaviour Realisation: Prior-Art Assessment v0.1

**Date:** 29 November 2026  
**Status:** Focused pilot assessment; not a systematic review and not a novelty determination.

## 1. Purpose

This assessment examines established embodied conversational agent (ECA) architectures and behaviour realisers to test whether FAGEN Reborn's candidate contribution—preserving communicative action intent across avatar rigs with different expressive capabilities—has already been addressed.

The central distinction is between:

1. **Intent selection:** deciding what communicative function the agent should express.
2. **Behaviour planning:** selecting one or more behaviours and coordinating their timing.
3. **Realisation:** translating a behaviour description into the controls available on a particular embodiment.
4. **Capability-aware substitution:** if the requested realisation is unavailable or unsuitable, selecting a different realisation that preserves the intended communicative function, and verifying that preservation.

The fourth item is the narrow candidate under investigation. The first three are established.

## 2. Established foundations

### 2.1 BEAT (Cassell & Bickmore, 2001)

Cassell, J. & Bickmore, T. (2001). “BEAT: The behaviour expression animation toolkit.” SIGGRAPH 2001, pp. 477–486.

- Project overview: https://www.media.mit.edu/projects/beat-the-behavior-expression-animation-toolkit/overview/
- Publication record: https://iris.landsbokasafn.is/en/publications/beat-the-behaviour-expression-animation-toolkit/

BEAT accepts text to be spoken by an animated human and generates synchronised nonverbal behaviour and speech. It uses linguistic and contextual analysis and rules derived from conversational behaviour. Its design anticipates integration with personality profiles, motion characteristics, scene constraints and animator-specific styles.

**Implication:** context-sensitive nonverbal behaviour generation and the use of personality/style configuration are not new. BEAT is an important historical baseline, although its input/output and animation assumptions differ from a modern autonomous multimodal agent.

### 2.2 SAIBA, FML and BML (Kopp et al., 2006; BML 1.0)

Kopp, S. et al. (2006). “Towards a Common Framework for Multimodal Generation: The Behavior Markup Language.” Intelligent Virtual Agents / Intelligent Virtual Humans proceedings. DOI: https://doi.org/10.1007/11821830_17.

- Institutional bibliography and abstract: https://vgl.ict.usc.edu/bibtexbrowser.php?bib=ICT.bib&key=kopp_towards_2006
- BML 1.0 standard: https://repository.cs.ru.is/attachments/download/843/bml-standard-1.pdf
- BML initiative: https://projects.cs.ru.is/projects/behavior-markup-language/wiki/Wiki

SAIBA separates:
- Intent Planner.
- Behaviour Planner.
- Behaviour Realiser.

FML describes communicative intent without prescribing physical behaviour. BML describes desired physical behaviours and their synchronisation. The BML standard explicitly says it is not concerned with the communicative intent underlying requested behaviours.

The BML 1.0 standard also establishes important compatibility semantics:
- A compliant realiser implements the complete core; a partial realiser should provide warning/exception feedback for unsupported core behaviours.
- Extensions can add behaviours or details to existing behaviours.
- A description extension can provide a fallback to the core specification when the realiser does not support that extension.
- Realisers send feedback about progress and results, supporting monitoring and possible error recovery.

**Implication:** modular intent/behaviour/realisation architecture, synchronisation, unsupported-behaviour feedback, extension handling and some fallback semantics are established. The standard's fallback is not evidence of an intent-preserving alternative-action planner: it concerns fallback from an unsupported extension to the core description. This distinction must be preserved.

### 2.3 SmartBody (Thiebaux et al., 2008 and subsequent platform)

- Paper: https://www.khoury.northeastern.edu/home/marsella/publications/pdf/smartbody08.pdf
- Official platform: https://smartbody.ict.usc.edu/about

SmartBody is a BML realisation engine. Its behaviour and schedule manager maps BML requests and timing references to motion controllers, schedules multimodal behaviour and synchronises speech, gaze, head motion, facial action units and visemes.

The official platform description lists real-time online retargeting, autorigging/autoskinning and behaviour transfer among characters. It states that complex behaviours can be transferred to new characters at runtime.

The original paper also discusses scheduling, transitions, strokes and controller composition, as well as limitations in conflict handling and adaptation.

**Implication:** neither BML-to-animation mapping, scheduling nor generic claims of character-to-character behaviour transfer can be claimed as new. The remaining question is whether transfer is conditioned on an explicit semantic capability model and whether it preserves the intended communicative function when a target lacks the source action's controls.

### 2.4 Greta

- Public source repository: https://github.com/isir/greta
- Technical documentation: https://greta-github.readthedocs.io/
- System paper: Niewiadomski et al., “Greta: an interactive expressive ECA system” (2009), https://doi.org/10.1145/1558109.1558314

Greta follows SAIBA and supports verbal and nonverbal modalities including gaze, head/torso movement, facial expression and gesture. Its public repository records a 2025 Greta 2.0 release with parallel SAIBA-based and neural frame-by-frame pipelines, an LLM module, VAP-based turn management, VAD-based backchanneling and MODIFF-8 facial-expression generation. The repository also includes NVBG and incremental realisation components.

**Implication:** modern systems already integrate classical ECA architecture with neural generation, LLM-related components and real-time interaction. A proposal that merely combines an LLM planner with facial animation would be weak. Greta should be treated as a major executable competitor and inspected directly.

### 2.5 Elckerlyc / flexible behaviour realisation

- Overview and dissertation lead: https://research.utwente.nl/en/publications/behavior-generation-for-interpersonal-coordination-with-virtual-h/

Elckerlyc addresses the limitations of rigid precomputed multimodal plans by allowing the ongoing plan to be modified during execution while retaining timing and naturalness constraints.

**Implication:** dynamic replanning and flexible scheduling are not new. FAGEN Reborn would need a distinct semantic or capability-related contribution, not simply interruptible or adaptive timing.

### 2.6 Recent holistic animation planning patent (2023 publication)

- WO2023067531A1, “Virtual avatar animation”: https://patents.google.com/patent/WO2023067531A1/en
- Priority date shown: 22 October 2021; publication date: 27 April 2023.

This patent describes high-level symbolic/hierarchical behaviour commands translated into time-sequenced animation-channel parameters and composed through blend-tree logic. It explicitly contrasts its approach with BML-based systems and argues for holistic, modifiable and interruptible behaviour composition.

**Evidence status:** patent disclosure, not peer-reviewed experimental validation. It is relevant prior art and must be reviewed for claim scope and technical detail, but should not be treated as proof of scientific effectiveness or legal freedom to operate.

## 3. What the evidence does and does not establish

| Capability | Prior-art status from this pilot | Consequence for FAGEN Reborn |
|---|---|---|
| Separate intent, behaviour planning and realisation | Established (SAIBA) | Not a novelty claim |
| Contextual nonverbal behaviour generation | Established (BEAT, Greta and others) | Not a novelty claim |
| Timing, synchronisation and behaviour scheduling | Established (BML, SmartBody, Elckerlyc) | Not a novelty claim |
| Unsupported behaviour feedback | Explicitly covered by BML | Not a novelty claim |
| Extension fallback | Explicitly covered by BML for unsupported descriptions/extensions | Do not conflate with semantic substitution |
| Online retargeting and behaviour transfer | Claimed as platform capabilities by SmartBody | Generic transfer is not a novelty claim |
| Flexible/incremental plan adaptation | Established in Elckerlyc and later systems | Not a novelty claim |
| LLM/neural components integrated with ECA pipelines | Present in Greta 2.0 and other recent systems | Not a novelty claim |
| Explicit rig capability manifests linked to communicative action semantics | Not established by the sources inspected here | Open question; requires targeted full-text/code review |
| Alternative action selection that preserves communicative function when target controls are absent or limited | Not established by this pilot | Candidate hypothesis only |
| Quantitative evaluation of intent preservation across deliberately heterogeneous rigs | Not established by this pilot | Candidate experimental question only |

“Not established by this pilot” means the inspected sources did not demonstrate it. It does **not** mean that no such system exists.

## 4. Refined candidate research question

> Can an autonomous embodied conversational agent preserve the communicative function of a selected nonverbal action when realising it on avatars with different facial-control capabilities and expressive ranges, by using an explicit capability model and selecting validated alternative realisations?

This is narrower than general cross-avatar retargeting. It is about the relationship between a communicative action's meaning/function and the set of physically realisable alternatives on a particular embodiment.

Potential contribution components, subject to further prior-art validation:

1. **Communicative action contract:** a typed description of intended function, target, interaction context, temporal role, urgency and acceptable variation.
2. **Rig capability manifest:** available controls, ranges, asymmetries, dependencies, controllability and known limitations.
3. **Candidate realisation set:** multiple realisations associated with an action, each with preconditions, control requirements and expected perceptual function.
4. **Capability-aware selection:** select the best feasible realisation for the target rig, or report that no acceptable realisation exists.
5. **Temporal and conflict constraints:** preserve timing, transitions and compatibility with ongoing behaviours.
6. **Verification:** evaluate whether observers perceive the intended communicative function, not merely whether the output mesh resembles a reference motion.

Avoid assuming that a single facial expression or FACS action unit has a universal communicative meaning. The action contract must specify context and intended function; human evaluation must test interpretation.

## 5. Proposed falsifiable experiment (design candidate, not yet approved)

### Research setup

Create two or more licensed avatar rigs with deliberately different control sets:
- Rig A: richer facial controls and broader expressive range.
- Rig B: reduced or differently organised controls, with selected controls absent or constrained.

Use a small, carefully defined set of communicative functions, for example:
- acknowledgement / backchannel;
- uncertainty or hesitation;
- conversational turn-yielding;
- attention reorientation.

These are functional labels for the agent's intended communication, not claims about an individual's genuine emotional state.

### Conditions

- **C0 — Direct mapping:** map the selected action to the target rig using the most direct available control mapping; unsupported controls are omitted or clamped.
- **C1 — Generic retargeting:** apply a conventional semantic/kinematic retargeting baseline where applicable.
- **C2 — Capability-aware alternative:** consult the rig manifest and choose a feasible alternative realisation linked to the same communicative action contract.
- **C3 — Human-authored best effort:** manually author the best available target-rig realisation, as an upper-bound/reference condition where feasible.

### Measures

Primary:
- Correct recognition of intended communicative function by independent evaluators.
- Difference in perceived communicative function between source-rig and target-rig realisations.

Secondary:
- Naturalness and appropriateness in conversational context.
- Temporal continuity and transition quality.
- Frequency of unsupported-control requests and failed realisations.
- Runtime selection latency and real-time feasibility.
- Inter-rater agreement and uncertainty.

Do not use geometric similarity as the sole success metric. Two motions can look different yet communicate the same function; two geometrically similar motions can be interpreted differently.

### Controls and safeguards

- Keep speech, scenario, timing constraints and interaction context controlled across conditions.
- Counterbalance presentation order and avoid revealing the method used.
- Include neutral/no-action trials where useful.
- Pre-register hypotheses, exclusions and analysis before the human study.
- Obtain institutional ethics approval before recruiting participants.
- Use licensed, synthetic or otherwise authorised avatar assets; do not assume research availability grants redistribution rights.

### Feasibility gate

Before committing to this experiment:
1. Find at least two rigs whose control capabilities can be documented and manipulated reproducibly.
2. Verify that baseline retargeting methods can run on the selected representations.
3. Demonstrate a small hand-authored proof of concept for one action and one missing-control case.
4. Confirm that the alternative realisation is not simply a manually authored lookup table disguised as a general method.
5. Test whether human raters can reliably distinguish intended function in the selected scenarios.

If these conditions fail, revise the question rather than inflate the claim.

## 6. Remaining prior-art searches

The following must be investigated before the gap can be defended:

- Full-text BML 1.0 and extensions, including the exact semantics of fallback, feedback and realiser conformance.
- FML/SAIBA implementations and mappings from communicative functions to BML behaviours.
- SmartBody behaviour transfer implementation, supported character metadata and retargeting assumptions.
- Greta behaviour lexicons, face gestuary, character configuration and realiser mappings.
- Elckerlyc, AsapRealizer, EMBR and other realisers' handling of unsupported actions, constraints and substitutions.
- FACS/AU-to-rig mapping, semantic rig calibration and capability/range estimation.
- Social signal ontologies, communicative function taxonomies and alternative realisations.
- Game-engine blend trees, animation graphs and production systems for capability-aware fallback.
- Research on graceful degradation and functional equivalence in robotics, multimodal interfaces and nonverbal communication.

Search across older ECA literature as well as recent AI papers. Search terms should include “alternative realisation”, “functional equivalence”, “behaviour substitution”, “capability-aware animation”, “action feasibility”, “missing action units”, “rig capability”, “BML feedback”, “description extension fallback”, “behaviour lexicon” and “communicative function”.

## 7. Reproducibility and software implications

Greta and SmartBody are valuable candidate reference implementations, but neither should be assumed to be a drop-in dependency:
- Greta's current public repository is GPL-3.0 on its main branch; the historical LGPL branch is separate. Review dependencies, assets and model licences before reuse.
- Greta's repository describes Java 8 and external speech/rendering dependencies; modern neural components have their own environment/checkpoint requirements.
- SmartBody's official site describes C++ integration and LGPLv3 licensing; verify current build status, supported platforms, assets and API before selecting it.
- A research prototype can implement a small BML-inspired internal schema without claiming full BML compliance. If BML is used, document exactly which version, core elements and extensions are supported.

## 8. Preliminary conclusion

The broad FAGEN Reborn thesis—autonomous behaviour planning, context-aware nonverbal behaviour, scheduling and cross-avatar facial animation—is already occupied by substantial prior art. The SAIBA/BML lineage is foundational, SmartBody includes online retargeting and behaviour transfer, Elckerlyc addresses flexible real-time planning, and Greta 2.0 demonstrates a modern hybrid ECA pipeline.

A potentially defensible direction remains the explicit preservation of communicative function under target-embodiment capability constraints. This assessment has not established that the direction is novel. The next step is a targeted full-text and implementation-level review of existing realisers and behaviour lexicons, followed by a feasibility prototype and a controlled experiment.

## References

1. Cassell, J. & Bickmore, T. (2001). BEAT: The behaviour expression animation toolkit. SIGGRAPH 2001, 477–486. https://www.media.mit.edu/projects/beat-the-behavior-expression-animation-toolkit/overview/
2. Kopp, S. et al. (2006). Towards a Common Framework for Multimodal Generation: The Behavior Markup Language. https://doi.org/10.1007/11821830_17
3. BML Initiative. Behavior Markup Language Standard 1.0. https://repository.cs.ru.is/attachments/download/843/bml-standard-1.pdf
4. Thiebaux, M. et al. (2008). SmartBody: Behavior realization for embodied conversational agents. https://www.khoury.northeastern.edu/home/marsella/publications/pdf/smartbody08.pdf
5. Niewiadomski, R. et al. (2009). Greta: an interactive expressive ECA system. https://doi.org/10.1145/1558109.1558314
6. Behavior Generation for Interpersonal Coordination with Virtual Humans: On Specifying, Scheduling and Realizing Multimodal Virtual Human Behavior. https://research.utwente.nl/en/publications/behavior-generation-for-interpersonal-coordination-with-virtual-h/
7. Soul Machines Ltd. WO2023067531A1, Virtual avatar animation. https://patents.google.com/patent/WO2023067531A1/en


## 9. Earlier communicative-function mappings and expressive adaptation

### 9.1 BodyChat — Fully Embodied Conversational Avatars: Making Communicative Behaviors Autonomous (1999)

Cassell, J. & Vilhjálmsson, H. (1999). “Fully Embodied Conversational Avatars: Making Communicative Behaviors Autonomous.” *Autonomous Agents and Multi-Agent Systems*, 2, 45–64.  
Full text: https://secom.ru.is/publications/AAMASJournal1999.pdf

The paper distinguishes conversational phenomena from communicative behaviours and maps a phenomenon to one or more visible behaviours and then to animated geometry. Its examples include:
- Give feedback → looking + head nod.
- Give floor → looking + raised eyebrows followed by silence.
- Farewell → looking + head nod + wave.
- Salutation → looking, head movement, eyebrows, wave and smile.

It presents autonomous avatar behaviours driven by conversational events and reports an evaluation of perceived naturalness/expressiveness.

**Threat to novelty:** Very high for the idea of representing communicative function separately from its observable nonverbal signals, and for mapping a function to a combination of behaviours. The work predates modern heterogeneous 3D facial rigs and does not, from the inspected text, establish capability-aware cross-rig substitution. That limitation must not be assumed to imply a novel contribution without broader review.

### 9.2 EVA Framework — Describing and Animating Complex Communicative Verbal and Nonverbal Behavior (2014)

Mlakar, I., Kačič, Z. & Rojc, M. (2014). “Describing and Animating Complex Communicative Verbal and Nonverbal Behavior Using Eva-Framework.” DOI: https://doi.org/10.1080/08839514.2014.905819.  
Publisher record/abstract: https://www.tandfonline.com/doi/full/10.1080/08839514.2014.905819

The publisher abstract describes motion templates as guidelines rather than fixed expressive motions. Depending on an agent's features, expressive dimensions and even the core composition of a behaviour can vary. Templates may be adjusted to expressive features and personality traits; action realisation may be fine-tuned for affective states or communicative functions. The abstract gives nod and gaze as examples whose shape and dynamics can differ with approval/disapproval or happiness/anger.

**Evidence limitation:** The publisher page was not accessible for full-text inspection in this pass; this assessment is based on its indexed abstract. The full paper and related EVA publications must be retrieved before a detailed comparison.

**Threat to novelty:** High to very high for agent-dependent expressive adaptation and function-conditioned variation of behaviour composition. It directly challenges a simplistic claim that the system newly adapts behaviours to an avatar's expressive features. Whether EVA models explicit rig capability manifests, detects missing controls, selects semantically equivalent alternatives and evaluates preservation across heterogeneous embodiments remains unverified.

### 9.3 AsapRealizer / BMLA implementation evidence

AsapRealizer extends BML synchronisation and supports physical controllers, procedural animation, transition animations and face bindings that map lexemes to different face units (including MPEG-4 and morphs). Its documentation also reports partial rather than complete BML 1.0 conformance at the time of the inspected wiki snapshot.

Source: https://github.com/ArticulatedSocialAgentsPlatform/Asap/wiki/BML

**Implication:** mappings between abstract facial lexemes and heterogeneous low-level face-control systems are already part of ECA implementation practice. Do not claim that a semantic-to-control mapping layer is novel in itself. The open question, if any, concerns explicit capability-aware selection among alternatives and measured preservation of communicative function.

## 10. Revised assessment

The candidate is now substantially more constrained:

- Communicative function → one or more nonverbal behaviours: established by BodyChat and older ECA work.
- Contextual behaviour planning and scheduling: established by BEAT, SAIBA/BML and later systems.
- Agent/personality/affect-dependent expressive variation and composition: established in EVA and other ECA literature.
- Mapping semantic/face lexemes to different face units: documented in AsapRealizer.
- Cross-character retargeting and behaviour transfer: documented in SmartBody and modern facial-retargeting literature.
- Unsupported-action feedback and extension fallback: specified by BML.
- Explicit rig capability manifests that drive selection of alternative functionally equivalent actions, with controlled evaluation across heterogeneous rigs: not demonstrated by the sources inspected, but not established as absent.

**Revised conclusion:** the candidate research question is a search hypothesis only. It may be too narrow, may already exist under different terminology, or may be an engineering integration rather than a doctoral contribution. Continue searching adjacent robotics, HCI, animation, social signal processing and accessibility literature before treating it as a viable PhD gap.
