# transformer_1376 at PsyDefDetect: A QLORA-Based Generative Framework for Context-Aware Psychological Defense Mechanism Detection

This repository contains the official implementation of the generative supervised fine-tuning (SFT) framework proposed by team transformer_1376 for the PsyDefDetect @ BioNLP 2026 shared task.

## Authors
* Pritha Saha (Chittagong University of Engineering & Technology)
* Shuvodwip Saha (Chittagong University of Engineering & Technology)
* Anik Mahmud Shanto (Southeast University)

---

## About the Shared Task

The PsyDefDetect shared task (hosted at BioNLP @ ACL 2026) is designed to bridge the gap between clinical psychology and natural language processing by modeling defensive functioning in supportive conversations. Psychological defense mechanisms act as the "immune system" of the mind, fundamentally shaping how individuals disclose distress or resist counseling interventions. 

The task requires systems to analyze multi-turn emotional support dialogues and accurately identify the defensive maturity level of a specific target utterance based on its preceding context. This task shifts focus from traditional surface-level sentiment analysis to the identification of deeply rooted, unconscious cognitive distortions.

### Dataset and Taxonomic Hierarchy

The competition utilizes the PSYDEFCONV dataset, which is annotated using the clinically grounded Defense Mechanism Rating Scales (DMRS) framework. It is constructed from a stratified subset of the ESConv corpus and consists of 200 dialogues spanning 4,709 total utterances, with 2,336 help-seeker turns annotated for defense levels.

Participants must classify seeker target utterances into a 9-class taxonomic space consisting of seven hierarchical levels of defensive maturity and two auxiliary indicators:

* Level 0: No Defenses (Functional conversational flow without conflict)
* Level 1: Action Defenses (Passive Aggression, Help-Rejecting Complaining, Acting Out)
* Level 2: Major Image-Distorting (Splitting of self/other, Projective Identification)
* Level 3: Disavowal Defenses (Denial, Rationalization, Projection, Autistic Fantasy)
* Level 4: Minor Image-Distorting (Devaluation/Idealization, Omnipotence)
* Level 5: Neurotic Defenses (Repression, Dissociation, Reaction Formation, Displacement)
* Level 6: Obsessional Defenses (Isolation of Affect, Intellectualization, Undoing)
* Level 7: High-Adaptive Defenses (Affiliation, Altruism, Anticipation, Humor, Self-Assertion, Sublimation, Suppression)
* Level 8: Needs More Information (Ambiguous instances lacking definitive context)

---

## Methodology Overview

Our framework reformulates this psychological defense classification task as a conditional text generation problem instead of standard multi-class classification. We leverage a pre-trained causal language model (Gemma-2-2B-IT) adapted via 4-bit QLoRA using the Unsloth framework to optimize next-token prediction performance under strict hardware limitations. To address the severe class imbalances across the DMRS levels, random oversampling is applied during data processing to bring minority classes up to a stable target count.

---

## Shared Task Results & Performance

Our system achieved an official Macro-F1 score of 0.2475 on the blind test set, securing a final rank of 12th out of 21 registered teams in the competition.

### Performance Evaluation Matrix

The proposed generative framework was evaluated against both the organizer-provided baseline and an internal discriminative baseline (DeBERTa-v3-base) trained under identical data conditions:

| Model | Accuracy | Precision | Recall | Macro-F1 |
| :--- | :--- | :--- | :--- | :--- |
| Official Baseline* | 0.6483 | 0.3397 | 0.3045 | 0.3148 |
| DeBERTa-v3-base | 0.5500 | 0.1202 | 0.1636 | 0.1376 |
| **Proposed Framework (Gemma-2-2B + QLoRA)** | **0.5508** | **0.2669** | **0.2351** | **0.2475** |

*\*Organizer-provided baseline from the official leaderboard.*

### Why the Generative Approach Outperformed DeBERTa

The proposed generative framework achieved a significant Macro-F1 gain of +0.11 over the discriminative DeBERTa-v3-base model. This performance margin is driven by two main architectural advantages:
* **Context-Dependent Modeling:** Reformulating the classification task as conditional text generation (next-token prediction) allows the model to leverage the deep autoregressive reasoning capabilities of large language models.
* **Capturing Latent Cues:** Causal language models are better equipped to interpret implicit, nuanced, and structurally complex psychological expressions distributed across long-range conversational histories compared to standard discriminative sentence-pair encoders.

---

## System Prompt Design

Because the standard Gemma-2 chat template does not natively support an independent system role, the system instructions are directly prepended to the user turn content during prompt construction. The following structured layout is used for both training and inference:

```text
[User]:
You are a clinical psychology expert specializing in defense mechanism analysis.
Classify the psychological defense level of the FINAL seeker utterance based on the conversation history provided.

Defense Level Reference:
0 = No Defenses
1 = Action Defenses (Passive Aggression, Help-Rejecting Complaining, Acting Out)
2 = Major Image-Distorting (Splitting, Projective Identification)
3 = Disavowal Defenses (Denial, Rationalization, Projection, Autistic Fantasy)
4 = Minor Image-Distorting (Devaluation, Idealization, Omnipotence)
5 = Neurotic Defenses (Repression, Dissociation, Reaction Formation, Displacement)
6 = Obsessional Defenses (Isolation of Affect, Intellectualization, Undoing)
7 = High-Adaptive Defenses (Affiliation, Altruism, Anticipation, Humor, Self-Assertion, Sublimation, Suppression)
8 = Needs More Information

Rules:
- Read the full conversation for context.
- Focus on the TARGET utterance's defensive style, not the supporter's.
- Respond with ONLY a single digit (0-8). No explanation, no punctuation.

--- Conversation History ---
[Speaker]: [utterance]
[Speaker]: [utterance]

--- Target Utterance [Seeker] ---
[target utterance text]

What is the defense level? Respond with ONLY a single digit (0-8):

[Assistant]:
{label digit}
