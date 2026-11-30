# FAGEN Reborn — Cross-Embodiment Functional Equivalence Audit v0.1

**Date:** 30 November 2026  
**Status:** Targeted primary-source audit; not a systematic review.

This note isolates the remaining possible thesis direction after the broader autonomous-agent, full-duplex and facial-retargeting audits. It records direct prior art and the limits of the current novelty hypothesis.



## 1. Cross-embodiment facial motion and communicative fidelity — additional prior art

### 7.1 ROSE (November 2026): shared facial-motion latent across human, digital-human and robot

**Paper:** Fu et al., “ROSE: A Shared Cross-Embodiment Facial-Motion Latent Space for Humanoid Robot Expression.” arXiv:2611.20950. [Paper](https://arxiv.org/abs/2611.20950).

ROSE-VAE learns an identity-independent shared facial-motion latent space from human, digital-human and robot observations. ROSE-Flow maps text, audio or their combination directly to trajectories in that shared motion space, and ROSE-ACT maps trajectories into constrained actuator commands for a 34-actuator biomimetic robot head.

**Implication:** a shared cross-embodiment facial-motion representation spanning humans, digital humans and physical robots is already proposed. The work is focused on expressive robot hardware and actuator execution, not a complete conversational dialogue/turn-taking planner or a human-validated measure of communicative-function preservation across heterogeneous avatar rigs. However, it directly threatens any generic claim around cross-embodiment facial latent spaces.

### 7.2 Pose-Based Facial Animation Retargeting (May 2026)

**Paper:** Anadon Leon & Bütepage, “Pose-Based Facial Animation Retargeting.” *Proceedings of the ACM on Computer Graphics and Interactive Techniques*, 9(1), 1–18. DOI: https://doi.org/10.1145/3804499.

The method decomposes facial expressions into weighted FACS poses, learns FACS weights from source animation data only, and applies them to target-rig FACS poses after refinement. It aims to transfer facial animation across rigs/topologies without paired target data or complex correspondence mappings, while allowing artistic edits to target poses.

**Implication:** FACS-based cross-rig transfer with minimal target data is directly addressed. A new project cannot claim generic automatic semantic FACS retargeting as novel.

### 7.3 Facial Retargeting with Automatic Range of Motion Alignment (2017)

**Paper:** Blanco i Ribera, Zell, Lewis, Noh & Botsch, “Facial Retargeting with Automatic Range of Motion Alignment.” *ACM Transactions on Graphics*, 36(4), Article 154. DOI: https://doi.org/10.1145/3072959.3073674.

This work automatically transfers facial animation from an actor to stylized characters by aligning the motion spaces of actor and target blendshape rigs using manifold alignment. Its stated goal is to preserve the semantic meaning of the facial animation even when the target character has different facial proportions and blendshape sets.

**Implication:** semantic facial-expression preservation across realistic and stylized characters is not a new problem. This is foundational prior art that must be included in any cross-rig argument.

### 7.4 The Impact of Avatar Retargeting on Pointing and Conversational Communication (2025)

**Paper:** Nyatsanga, Roble & Neff, *IEEE Transactions on Visualization and Computer Graphics*, 31(5), 3108–3118. DOI: https://doi.org/10.1109/TVCG.2025.3549171.

Three studies investigate how retargeting between differently proportioned avatars changes pointing accuracy, iconic gesture communication and social signals in speech. Semantic inverse kinematics preserves pointing accuracy while changing pose; retargeting choice also changes perceived avatar personality in one speech task.

**Implication:** the social and functional consequences of retargeting are already empirically studied. The experiments focus on body/hand communication rather than full-duplex facial behaviour, but they make “human evaluation of communicative function after retargeting” a less novel general claim.

## 2. Final narrowed hypothesis — still not a proven gap

The cross-embodiment hypothesis must now be narrowed further:

> **Do full-duplex conversational facial behaviours preserve their intended communicative function, timing and perceived agent identity when transferred between heterogeneous photorealistic and stylised facial rigs with different expressive capabilities?**

Why this may still merit investigation:
- FacePlex, Moshi-Face, EvolvingAvatar and AV-Flow address full-duplex conversational generation, but do not establish a common human-validated cross-rig functional-equivalence benchmark.
- ROSE addresses a shared cross-embodiment facial-motion space across human/digital-human/robot data, but is not a full conversational intent/turn-taking system.
- Pose-Based Facial Animation Retargeting and the 2017 range-of-motion method address cross-rig facial motion transfer, but do not evaluate full-duplex conversational communicative function.
- Avatar Retargeting (2025) studies functional/social consequences of body-motion retargeting, not facial behaviours in full-duplex conversation.

This is only an **intersection hypothesis**. A combination of existing components is not automatically a doctoral contribution. The systematic review must search for direct prior work on full-duplex facial behaviour retargeting, cross-avatar social signal recognition, semantic facial equivalence and style/identity preservation. If an equivalent system or evaluation already exists, this direction must be abandoned or reframed.


## 3. STEER changes the novelty boundary

STEER (arXiv:2607.23840) combines dyadic partner-aware speaking/listening facial motion, explicit gaze/head-rhythm/emotion controls, a causal flow-matching generator, and a learned FLAME-to-Universal-Gaussian-Head-Avatar bridge. It includes an interactive 25 fps deployment and public inference code/annotations. Its current demonstrated avatar bridge is a photorealistic Gaussian head prior, not arbitrary heterogeneous or stylized facial rigs.

This closes the general claim that a full-duplex semantic facial controller plus an avatar-driving adapter is novel. The remaining hypothesis is only whether communicative function, timing and perceived identity can be preserved across genuinely heterogeneous rig families and stylized/photorealistic styles. This is still unproven.


## STEER and the narrowed boundary

STEER (arXiv:2607.23840) combines dyadic partner-aware speaking/listening facial motion, explicit gaze/head-rhythm/emotion controls, causal generation and a learned FLAME-to-Universal-Gaussian-Head-Avatar bridge. It has an interactive 25 fps deployment and public inference code/annotations. Its demonstrated bridge is a photorealistic Gaussian head prior, not arbitrary heterogeneous or stylized facial rigs. This closes the general claim that a full-duplex semantic facial controller plus an avatar adapter is novel. The remaining hypothesis is only cross-rig/stylized generalization with perceptual preservation of communicative function, timing and identity; it remains unproven.
