# Dyadic Interactive Head Generation — Prior-Art Assessment v0.1

**Date:** 29 November 2026  
**Purpose:** Assess systems that move beyond listener-only generation toward unified, real-time conversational agents.  
**Status:** Main papers inspected for ARIG and INFP; Learning to Listen main paper inspected. This is a targeted prior-art assessment, not a systematic-review inclusion decision.

## 1. Why this cluster matters

The earlier competitor review focused heavily on listener-response generation. That is no longer sufficient. Recent work addresses a more complete conversational agent that can speak, listen, respond, pause, be interrupted and transition between conversational states.

Three especially relevant studies are:
- **ARIG (ICCV 2025):** real-time frame-wise interactive head generation with long-range interaction context, dual-track audio/visual motion, and explicit conversational-state understanding.
- **INFP (CVPR 2025):** unified audio-driven speaking/listening head generation in dyadic conversations, with learnable motion memory banks and implicit role transitions.
- **Learning to Listen (CVPR 2022):** multimodal speaker-to-listener facial motion generation, autoregressive and non-deterministic, with long-horizon motion generation and a 72-hour dataset.

These studies substantially challenge the claim that long-range context, conversational state, role transitions, memory mechanisms or unified speaking/listening behaviour are missing.

## 2. ARIG — Autoregressive Interactive Head Generation for Real-time Conversations

**Citation:** Guo, Y., Liu, X., Zhen, C., Yan, P. & Wei, X. (2025). "ARIG: Autoregressive Interactive Head Generation for Real-time Conversations." *Proceedings of ICCV 2025*, 12956–12965.  
**Paper:** https://openaccess.thecvf.com/content/ICCV2025/papers/Guo_ARIG_Autoregressive_Interactive_Head_Generation_for_Real-time_Conversations_ICCV_2025_paper.pdf  
**Project:** https://jinyugy21.github.io/ARIG/

### Demonstrated capabilities

ARIG is a particularly close systems-level competitor:
- Generates agent head motion frame by frame using continuous, non-quantised autoregression.
- Integrates dual-track (user and agent) and dual-modal (audio and visual motion) signals.
- Uses an Interactive Behaviour Understanding (IBU) module to summarise short-range interaction and maintain longer-range context through a context cache.
- Uses a Conversation States Understanding (CSU) module to represent conversational states, including speaking, listening, receiving/giving feedback, waiting during a pause, thinking pauses and interruptions.
- Conditions progressive motion prediction on contextual interaction summaries, state features, audio and previous motion.
- Reports inference at 31 FPS in its described setup.
- Trains on more than 200 hours of data drawn from MultiDialog, ViCo and RealTalk, with additional conversational-state annotations.
- Ablates long-range context, conversational-state guidance and visual input, reporting degradation when these are removed.

### Threat to FAGEN Reborn

**Very high.** ARIG already combines long-range contextual understanding, explicit conversational-state representations, past motion, multimodal interaction signals and real-time framewise generation. The candidate claim that FAGEN Reborn's novelty lies simply in separating interaction context, conversational state and temporal planning is not defensible.

### Potential distinction to test

ARIG's state and interaction summaries condition motion generation. The inspected paper does not establish a separate, user-configurable persistent behavioural identity policy that is maintained independently of the current conversational state and mapped through an explicit semantic action layer to heterogeneous rigs. That is a potential distinction, not proof of absence.

The candidate architecture must also avoid reinventing ARIG's conversational-state taxonomy. Any new state model must demonstrate a meaningful extension, such as stable agent policy constraints and cross-embodiment semantic action planning, not merely rename ARIG's state features.

### Evaluation and implementation notes

ARIG evaluates interactive and single-role generation with motion/visual/synchrony metrics and ablations. It reports the effect of long-range context and state guidance. Full user-study and supplementary/code details remain to be extracted.

**Next:** inspect supplementary material and public code; compare state labels, cache horizon, causal latency, annotations, and whether its state/action representation is exposed or only latent.

## 3. INFP — Audio-Driven Interactive Head Generation in Dyadic Conversations

**Citation:** Zhu, Y., Zhang, L., Rong, Z., Hu, T., Liang, S. & Ge, Z. (2025). "INFP: Audio-Driven Interactive Head Generation in Dyadic Conversations." *Proceedings of CVPR 2025*, 10667–10677. DOI: https://doi.org/10.1109/CVPR52734.2025.00997.  
**Paper:** https://openaccess.thecvf.com/content/CVPR2025/papers/Zhu_INFP_Audio-Driven_Interactive_Head_Generation_in_Dyadic_Conversations_CVPR_2025_paper.pdf  
**Project:** https://grisoon.github.io/INFP/

### Demonstrated capabilities

- Uses both agent and conversation-partner audio to generate interactive head motion.
- Dynamically transitions between speaking and listening behaviour without explicit role assignment or switching between separate speaker/listener generators.
- Learns an appearance-independent motion latent space from real conversation videos.
- Uses an interactive motion guider with learnable memory banks to retrieve verbal and nonverbal motion patterns from dual-track audio.
- Uses a conditional diffusion transformer to generate motion latent codes.
- Uses the last 10 frames of previous generated motion as context for continuity between windows.
- Trains on multi-turn dyadic conversation data and introduces DyConv, reported as more than 200 hours.
- Reports real-time and person-generic generation.

### Threat to FAGEN Reborn

**Very high.** INFP already includes a unified speaking/listening generator, learned motion memory banks, appearance-independent communicative-motion representations and multi-turn dyadic interaction. It directly challenges any broad claim about role-independent conversational behaviour, motion memory, or an appearance-independent motion representation.

### Potential distinction to test

The learned motion memory banks retrieve motion patterns for synthesis. This is not necessarily the same as a transparent, inspectable behavioural policy with stable agent-specific constraints, goals and configurable action preferences. The paper's appearance-independent latent representation is also not yet proof of cross-rig semantic transfer between photorealistic and stylised 3D character rigs.

These distinctions must be tested through implementation and evaluation rather than asserted.

### Evaluation and feasibility notes

INFP uses visual generation metrics and motion/synchrony comparisons. The framework is described as lightweight enough for real-time interaction. It should be examined as a candidate baseline or inspiration for low-latency motion realisation, although its exact dependencies, pretrained weights and dataset access require verification.

**Next:** inspect supplementary material, motion-memory bank semantics, temporal context, identity/appearance transfer, code availability and dataset terms.

## 4. Learning to Listen — Modeling Non-Deterministic Dyadic Facial Motion

**Citation:** Ng, E., Joo, H., Hu, L., Li, H., Darrell, T., Kanazawa, A. & Ginosar, S. (2022). "Learning to Listen: Modeling Non-Deterministic Dyadic Facial Motion." *Proceedings of CVPR 2022*, 20395–20405.  
**Paper:** https://openaccess.thecvf.com/content/CVPR2022/papers/Ng_Learning_To_Listen_Modeling_Non-Deterministic_Dyadic_Facial_Motion_CVPR_2022_paper.pdf  
**Project:** https://evonneng.github.io/learning2listen/

### Demonstrated capabilities

- Takes multimodal speaker inputs: speaker facial motion and speech audio.
- Uses a motion-audio cross-attention transformer.
- Uses a sequence-encoding VQ-VAE to learn a discrete latent representation of listener motion.
- Autoregressively generates multiple plausible listener motion sequences, explicitly modelling non-determinism.
- Supports long-horizon predictions and reports that the learned motion manifold prevents motion drift.
- Introduces a 72-hour in-the-wild dyadic conversation dataset with detailed 3D annotations.
- Evaluates realism, diversity and speaker-listener synchrony, including human observer assessments.

### Threat to FAGEN Reborn

**High.** Multimodal listener response, autoregressive generation, non-deterministic behaviour selection at the motion distribution level, long-horizon motion and human evaluation are established prior art.

### Potential distinction to test

Sampling multiple plausible motion sequences is not necessarily explicit selection of communicative actions according to a persistent agent policy, conversational goals, uncertainty and embodiment constraints. The difference between a generative motion distribution and an interpretable behavioural planner must be made precise.

## 5. Revised implications for the research gap

After ARIG and INFP, the following cannot be claimed as novel in isolation:
- long-range interaction context for conversational head generation;
- explicit conversational-state modelling for motion generation;
- handling interruptions, pauses, feedback and speaker/listener transitions;
- unified speaking/listening head generation;
- learnable motion memory banks;
- appearance-independent latent facial/head motion;
- multimodal, non-deterministic listener response generation;
- long-horizon autoregressive facial motion generation.

The candidate distinction is now narrower:

> An explicit, inspectable behavioural policy and semantic action-planning layer that separates stable agent configuration from transient conversational state, coordinates a broad set of nonverbal actions, and maps communicative intent to heterogeneous photorealistic and stylised rigs—evaluated against state-of-the-art interactive head-generation systems while holding the motion realiser constant.

Even this may not be novel. The next literature pass must search social-agent architectures, embodied conversational agents, behaviour planners, gaze/attention systems, multi-agent interaction, and retargeting/semantic action representations—not only computer-vision head-generation papers.

## 6. Revised baseline hierarchy

The earlier B0–B5 plan must be extended:
- **B0:** Scripted/rule-based behaviour.
- **B1:** Reactive current-input listener generation.
- **B2:** History-conditioned listener generation (e.g., CustomListener / L2L-style).
- **B3:** Identity-conditioned or multimodal listener generation (e.g., Lai et al.).
- **B4:** Event-level reaction generator/evaluator (e.g., GLARE; subject to reproducibility and compute).
- **B5:** Unified dyadic speaking/listening generation (INFP).
- **B6:** Context/state-aware real-time interactive generation (ARIG).
- **B7:** Proposed explicit behavioural policy and semantic action planner with embodiment adapters.

Baselines must be compared at matched input/output and rendering conditions. If the full models cannot be reproduced, label any substitute as a partial reimplementation or conceptual baseline, not a faithful reproduction.

## 7. Current research-direction decision

**Decision:** Retain the autonomous digital-human research ambition, but stop treating "context-aware autonomous facial behaviour" as a sufficient novelty claim.

The central object of study should now be the distinction between:
1. **State estimation:** What is happening in the interaction? (ARIG already addresses this strongly.)
2. **Motion generation:** What facial/head motion is statistically plausible? (Many systems address this.)
3. **Behavioural policy/planning:** Which communicative action should this particular agent choose, given stable explicit configuration, goals, history, uncertainty, constraints and the target embodiment?
4. **Embodiment adaptation:** How should the chosen action's communicative function be preserved across different rig topologies and expressive ranges?

The possible doctoral contribution is more likely to lie in the explicit policy/planning and semantic embodiment interface than in another head-motion generator. That remains a research hypothesis to test, not a settled claim.

## 8. Status

- ARIG main paper inspected: yes.
- INFP main paper inspected: yes.
- Learning to Listen main paper inspected: yes.
- Supplementary/code audits: outstanding.
- Dataset and licence verification: outstanding.
- Formal systematic-review inclusion decisions: not made.
- Novelty claim: not confirmed.
