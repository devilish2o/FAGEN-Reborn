# GLARE (2026) — Focused Prior-Art Assessment

**Study:** Liao, Z., Suh, Y., Ouyang, Y., Lee, Y.-L., Tsai, Y.-H. & Yin, Z. (2026). *GLARE: Generating Listening Heads with Appropriate Reactions*. arXiv:2609.40317.  
**Version/status:** arXiv preprint posted 30 September 2026; peer-reviewed publication status not established in this assessment.  
**Source:** https://arxiv.org/abs/2609.40317  
**Assessment date:** 29 November 2026.

## 1. Why this paper is strategically important

GLARE is a very close competitor for listener-reaction generation and reaction-focused evaluation. It materially changes the research-gap assessment. It explicitly addresses what reaction should occur, when it should occur, and how it unfolds, rather than relying solely on global video realism.

It curates approximately 147 hours of paired speaker-listener video from RealTalk and Seamless Interaction, with 64,557 event-level annotations in six classes: nodding, head shaking, smiling, laughing, frowning and surprise. It proposes an audio-driven flow-matching transformer with prosody conditioning and a temporal reaction loss, alongside reaction-centric evaluation metrics.

This is a direct counterexample to the claim that reaction-level annotation, reaction-aware synthesis or event-level reaction evaluation is absent.

## 2. Method and inputs

The method conditions generation on:
- a listener reference image / identity context;
- speaker audio features;
- speaker emotion features inferred from audio;
- a prosody timeline extracted using Qwen2-Audio-7B-Instruct;
- previous audio and listener-motion context.

It uses a conditional flow-matching transformer to predict listener motion latents. A temporal reaction loss supervises six reaction categories frame by frame. The output motion latents are decoded into listener video.

The method includes previous-context windows. This is important: the paper should not be described as purely current-frame reactive. However, a short temporal context window is not automatically equivalent to a persistent, explicit agent profile or long-horizon interaction memory.

## 3. Dataset and annotation

The authors report 107,149 speaker-audio/listener-video pairs, approximately 147 hours, and 64,557 reaction instances. The six categories are nodding, head shaking, smiling, laughing, frowning and surprised.

A methodological detail requiring careful interpretation: reaction annotations are produced by a visual reaction detector using head-motion cues, facial landmark dynamics, facial-expression cues and temporal smoothing. The paper reports manual verification to remove unreliable detections and resolve ambiguous overlaps. Thus, this is not equivalent to 64,557 independently hand-labelled semantic judgements of communicative appropriateness. The distinction matters when interpreting the labels as ground truth.

The authors state that they do not redistribute raw videos, audio, frames, crops, transcripts or media segments; they release the annotation pipeline and processed annotations. Seamless Interaction is used under CC-BY-NC 4.0 and RealTalk under its public dataset release terms. Any FAGEN Reborn reuse must independently verify the source dataset terms and permitted derivative use.

## 4. Evaluation — what is already covered

GLARE proposes:
- **R-F1:** reaction occurrence and type consistency;
- **R-tIoU:** temporal overlap/localisation;
- **R-ATD:** asymmetric temporal deviation, penalising premature reactions more strongly;
- **R-FID:** visual quality of reaction regions.

It also reports conventional visual/motion metrics, including FID, FVD, PSNR, SSIM, LPIPS, variation, speaker-listener correlation and DI-Sync.

Importantly, it includes a human evaluation of 100 generated videos, 165 reaction events and 23 participants. Participants rate naturalness, contextual appropriateness and timing plausibility, producing 3,795 event-participant annotations. The authors report overall human agreement rates of 89.9%, 89.4% and 93.5% respectively.

Therefore, FAGEN Reborn cannot claim that human evaluation of reaction naturalness, contextual appropriateness or timing plausibility is missing from listener-generation research.

## 5. Important qualifications and open questions

These are issues to investigate, not grounds to dismiss the work:

1. **Annotation construct validity:** the reaction detector creates dense labels and event boundaries, with manual verification. We must inspect the appendix and any released pipeline to understand detector reliability, human verification protocol, inter-rater agreement and class-specific errors.
2. **Multi-valid responses:** the authors acknowledge that multiple reactions may be plausible for the same context, but their metrics compare outputs to a reference event set. This creates a legitimate question about how well reference matching measures appropriateness when several responses are valid.
3. **Human study scope:** the study rates 165 generated events from 100 videos. Inspect the full protocol, stimulus sampling, participant assignment, agreement, confidence intervals and whether baselines were included in the human comparison.
4. **Context horizon:** the model uses previous audio and listener-motion windows. Determine exact temporal lengths and whether it retains information across turns, sessions or changes in interaction goals.
5. **Semantic context:** the model uses audio, emotion and prosody. The paper itself reports that prosody can improve reaction occurrence but may worsen temporal precision, and notes that semantic/contextual cues matter. Inspect whether transcripts or dialogue semantics are used in the actual generator.
6. **Action scope:** the six event classes are broader than nod-only systems but do not represent the entire facial behaviour space (e.g., gaze allocation, blink regulation, subtle attention shifts, conversational turn management, coordinated action conflicts).
7. **Embodiment:** the output is a generated listener video conditioned on a reference portrait. The paper does not, from the inspected sections, demonstrate semantic transfer across different rig systems or photorealistic and stylised character embodiments.
8. **Compute:** the reported training setup uses 4× NVIDIA L40S GPUs, 650 epochs, 512×512 frames, a batch size of 256 and 25 FPS video. This is a substantial compute footprint and not a sensible assumption for FAGEN Reborn's first prototype.
9. **Generalisation:** inspect the 9:1 split details and whether evaluation is identity-, source-video-, conversation- or segment-disjoint. A random segment split can overestimate generalisation if related segments from the same identities or conversations occur across train and test.
10. **Status:** this is an arXiv preprint as of the record inspected. Treat it as important recent prior art, but verify whether a peer-reviewed version has appeared before final academic citation.

## 6. Implications for FAGEN Reborn

### Claims that must be abandoned or narrowed

Do not claim novelty for:
- event-level listener reaction categories;
- reaction timing and type prediction;
- reaction-aware motion synthesis;
- reaction-specific temporal metrics;
- evaluation of naturalness, contextual appropriateness and timing plausibility by human raters;
- multimodal audio/prosody/emotion-conditioned listener response.

### Questions that remain worth investigating

A defensible contribution may need to move above the event-reaction generator to a different problem:

- **State and policy:** Does an explicit, inspectable separation between stable agent configuration and transient interaction state improve long-horizon behavioural consistency and adaptation?
- **Action coordination:** Can a planner coordinate a broader action space (gaze, blink, brows, expression, head orientation, nods and turn-management cues), including conflicts and priorities, rather than predicting isolated reaction categories?
- **Semantic planning:** Can the system select among multiple plausible communicative actions based on dialogue semantics, role, uncertainty, goals and interaction history, instead of matching a single reference reaction?
- **Embodiment transfer:** Can communicative function be preserved when the same plan is realised on photorealistic and stylised rigs with different controls and expressive ranges?
- **Evaluation:** Can decision quality, policy consistency and cross-embodiment semantic preservation be measured separately from event occurrence, timing and rendered motion quality?

These are candidate questions only. The wider review must search for systems that already address them.

## 7. Feasibility implications

GLARE should be treated as a high-quality recent comparator, not a target to reproduce wholesale. Its reported compute requirements are beyond a sensible first-stage personal-compute prototype.

A feasible FAGEN Reborn strategy:
1. Reproduce event-level reaction metrics on small, permitted samples if data access and licences allow.
2. Begin with lightweight rule-based and compact learned planners.
3. Use a modular realiser with low-dimensional semantic controls.
4. Evaluate planner decisions independently of high-resolution neural video synthesis.
5. Only explore large flow-matching video models if a later experiment proves they are essential and compute is available.

## 8. Sources inspected

- Main preprint: https://arxiv.org/abs/2609.40317
- Main method, dataset, metrics and results: Sections 1–7.
- Dataset construction, licensing and reaction detector: Appendix A–B.
- Evaluation protocol: Appendix D.
- Human evaluation: Section 6.2.

## 9. Status

- Main preprint text inspected: yes.
- Supplementary/appendix text inspected: yes (appendices included in arXiv HTML).
- Public code audit: not completed.
- Dataset access and licence verification for independent use: not completed.
- Peer-review status verified: no.
- Formal systematic-review screening decision: not made.
- Impact on novelty: major; reaction-aware evaluation cannot be claimed as a missing contribution.
