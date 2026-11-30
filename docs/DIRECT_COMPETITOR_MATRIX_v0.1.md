# FAGEN Reborn — Direct Competitor Matrix

**Version:** 0.1  
**Date:** 30 November 2026  
**Purpose:** Compare the closest systems against the candidate facial-specific research problem. This is an evidence-based pilot matrix, not a completed systematic review.

## 1. Comparison matrix

| System | Interaction/context | Semantic facial controls | Cross-embodiment / retargeting | Rig capability discovery/calibration | Temporal / real-time | Evaluation and limits |
|---|---|---|---|---|---|---|
| Bevacqua (2009) | Listener intent planner, backchannels, agent baseline/preferences | Communicative functions and multimodal signals | Greta + AIBO; BML mapped to FAP/BAP or robot outputs | Ad hoc embodiment mapping; no general automated facial-rig model demonstrated in inspected thesis | Timing and multimodal conflict resolution | Strong prior art for intent-to-signal selection and cross-embodiment mapping; facial function preservation not shown as a systematic cross-rig study |
| SAIBA / BML / SmartBody | Intent/behaviour planning and scheduling | Abstract behaviour tags and face lexicons | Abstract BML realised by embodiment-specific controllers | Existing authored mappings/retargeting; not proof of automatic semantic capability inference | Scheduling, synchronisation, incremental realisation | Architecture and semantic-to-control binding are established |
| Zhu & Joslin (2024) | Motion-capture-driven, not conversational planning | FACS AU and muscle activation semantics | Human, human-like and nonhuman characters | Automatic anatomy-inspired rig parameterisation, but patch scalars manually assigned | Reported 35 FPS after setup | Explicit limitations: cheek puff/lip suck unavailable from marker capture; manual scalars; highly stylised/animal faces difficult to normalise |
| Omens et al. (2026) | Performance tracking/retargeting | Semantically meaningful rig controls via calibration | Multiple rig frameworks, but same framework used for source tracking and target animation | Simon-Says expression calibration + regularisation + tracker fine-tuning | Depends on tracker pipeline | Close prior art for semantic rig calibration; does not establish topology-agnostic cross-rig conversational function transfer |
| MagicPose (2024) | Image/video-driven | Facial expression retargeting | Identity-aware human-to-human 2D retargeting | Not a 3D rig capability model | Diffusion-based | Identity-preserving expression retargeting established in 2D |
| DIM (ECCV 2024) | Joint speaker/listener dyadic context | Learned listener facial motion, head gestures, blinks | 3D listener generation; not general heterogeneous rig transfer | No general target rig capability model shown | Sequence generation | Direct prior art for dyadic facial behaviour generation |
| DiTaiListener (ICCV 2025) | Partner audio and facial motion | Learned listener responses | Photorealistic listener video synthesis | No general target rig capability model shown | Segment generation + diffusion transition refinement for long-form coherence | Human studies and benchmark gains; output is video rather than portable rig semantics |
| STEER (2026 preprint) | Partner audio/motion + target audio | Explicit gaze, head rhythm, seven emotion categories | FLAME motion to Universal Gaussian Head-Avatar Prior | Learned translator for a specific avatar pipeline, not arbitrary rig capability inference | Causal flow matching; 25 fps on RTX 5090 | Controls externally supplied; discrete axes; single-corpus bias; high-end GPU; future work includes higher-level planner and online personalization |
| ROSE (2026 preprint) | Text/audio-conditioned facial motion | Shared latent and text/audio conditions | Human + digital-human + robot shared latent; direct robot actuator mapping | Learns latent and actuator mapping; specific hardware embodiment | Multimodal diffusion and constrained actuator execution | 32,021 clips; 34-actuator face robot; peer-review/reproducibility and semantic-function labels need audit |
| TopoRig (2026 preprint) | FACS/AU-conditioned expression control; not conversational planning | 45 individual non-gaze AU controls | Direct per-vertex deformation on unseen mesh topology; preserves connectivity | Learns topology-agnostic deformation from multi-source supervision | Single-control expression generation; compound AU combinations not systematically evaluated | 3,496 identities; no artist-authored quantitative ground truth for transferred set; stylized examples qualitative; authors call for compound-control and perceptual evaluation |
| Choi et al. (2024/25) | Source performance-video retargeting | Local facial patch semantics | Mesh-agnostic, stylized character transfer | Automatic local patch extraction; target landmarks require user-selected vertices; target-specific training | Frame-by-frame transfer; head-pose variations not handled | Semantic transfer and ROM use established; limited unique nonhuman anatomy, eye closure/yaw/pitch issues; target rig limits detail |
| Schwarz et al. (2026) | Human expression capture; basic emotion transfer | Seven basic emotions | Human → avatar and Ameca robot with 13 facial actuators | Blendshape-to-actuator mapping + simulation-in-the-loop iterative optimization | Static/dynamic expressions, with/without speech | 40-participant recognition/realism study; dynamic speech improves recognition; subtle emotions poorly recognized on constrained robot |
| ProAct (SIGGRAPH Asia 2026) | Long-horizon reasoning, memory, proactive planning | Body/gesture intentions, not dedicated facial semantic rig controls in inspected source | Physical Unitree G1 humanoid | Body motion/retargeting tools; not facial rig capability modelling | Streaming motion + slow cognitive system | Closes broad agent architecture novelty; different output domain |
| CTEM (2026) | Cross-temporal emotional state and virtual-agent behaviour | Emotion-related behaviour | Virtual agents | Not a demonstrated heterogeneous facial rig solution | Temporal emotional modelling | Adjacent prior art; full method and evaluation need deeper audit |

## 2. Candidate research dimensions and evidence status

| Candidate dimension | Prior-art pressure | Current status |
|---|---|---|
| New autonomous-agent architecture with memory and proactive planning | Very high: ProAct, CTEM, SAIBA, Bevacqua | Reject as central novelty |
| New dyadic listener/head behaviour generator | Very high: DIM, DiTaiListener, STEER | Reject as central novelty |
| Explicit semantic controls for gaze/head/emotion | Very high: STEER | Reject as central novelty |
| Shared human/digital-human/robot facial motion latent | Very high: ROSE | Reject as central novelty |
| Semantic retargeting to nonhuman/stylised characters | High: Zhu & Joslin | Cannot claim absent |
| Facial rig semantic calibration | High: Omens et al. | Cannot claim absent |
| Automated topology-agnostic facial deformation / FACS rigging | Very high: TopoRig, RigAnyFace, NFS, NFR, OmniFaceRig | Reject as standalone novelty |
| Semantic retargeting to stylized faces and target ROM | Very high: Choi et al.; Blanco i Ribera et al.; Zhu & Joslin | Reject as standalone novelty |
| Automated expression transfer to constrained robot actuators with human validation | Very high: Schwarz et al. (2026), ROSE | Reject as standalone novelty |
| Dialogue-level function preservation with online facial feasibility, arbitration and context-appropriate cross-modal fallback during live interaction | Very high: Bevacqua and Axelsson review already cover alternatives/conflicts; Schwarz, ROSE, STEER cover constrained face generation | Only remaining candidate; very high novelty risk and may be too narrow |
| Perceptual validation of conversational function, identity and naturalness across stylised and photorealistic rigs | Unclear | Possible evaluation contribution, not novelty by itself |

## 3. What would constitute a defensible contribution?

A candidate thesis must demonstrate more than an abstract representation or a collection of adapters. A potentially meaningful contribution would require:

1. A formal representation of a target rig's controllable facial capabilities, including semantics, ranges, dependencies, conflicts, temporal limits and unavailable actions.
2. An automated or semi-automated method to infer/calibrate that representation from a defined input budget, with comparison to manual authoring and existing calibration methods.
3. A constrained realisation algorithm that selects control sequences preserving an explicitly defined communicative function while respecting rig-specific limits.
4. A measurable method for handling unsupported actions: alternative realisation, graceful degradation or an explicit statement that the function cannot be preserved.
5. Cross-rig experiments including at least one conventional blendshape rig, one structurally different rig, one highly stylised/nonhuman rig, and one deliberately capability-limited rig.
6. Human evaluation separating intended communicative-function recognition, naturalness, identity preservation, appropriateness and perceived intensity.
7. Ablations separating the value of capability inference, semantic constraints, temporal planning and perceptual optimisation.

## 4. Required baselines

- Manual expert-authored mapping per target rig.
- Direct normalized blendshape/FACS mapping where compatible.
- Zhu & Joslin anatomy-inspired transfer where its assumptions apply.
- Omens et al. calibration approach where compatible.
- A shared semantic control baseline without capability-aware selection.
- A no-fallback baseline that clips or drops unsupported controls.
- Where feasible, STEER or ROSE as generation/representation baselines, while clearly acknowledging their distinct output domains.

## 5. Feasibility gates

Do not commit to this thesis until all gates pass:

- **Literature gate:** reproducible searches across ACM DL, IEEE Xplore, Scopus or Web of Science, plus backward/forward citation chasing.
- **Technical gate:** a prototype can read or probe at least three genuinely different rigs without requiring a common topology.
- **Data gate:** lawful access to sufficient facial motion/interaction examples and permission to publish derived annotations.
- **Evaluation gate:** communicative functions can be operationalised and tested with human participants under an appropriate ethics process.
- **Compute gate:** the main method can be trained/evaluated within realistic personal or modest academic compute, or a justified collaboration is identified.
- **Novelty gate:** no existing work is found that already solves the same problem under different terminology.

## 6. Decision

**No novelty claim approved.** The candidate problem is retained as a research hypothesis only. The next phase is systematic search and feasibility assessment, not proposal rewriting.
