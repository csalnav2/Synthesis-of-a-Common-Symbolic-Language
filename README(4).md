# Synthesis of a Common Symbolic Language

**Sema | Shared Meaning**

A mathematical framework for constructing a common symbolic language through which distinct AI agents can express, exchange, and interpret meaning, with sparse autoencoder analysis of their internal representations.

## Research question

Can agents using different language-model checkpoints communicate through a shared, compositional symbolic structure? Can we distinguish similarity caused by shared wording from similarity associated with the intended interpretation?

Sema begins with a controlled, authored vocabulary and grammar. Messages encode a subject, relation, target, and communicative stance. The aim is to progress from recorded exchanges toward independently generated and interpreted novel combinations.

## Method

- **Symbolic dialogue:** controlled exchanges between Qwen3-0.6B and Qwen3-1.7B.
- **Sparse autoencoder (SAE):** independent, frozen 96-feature probes of recorded transformer activity for each model.
- **Representation geometry:** principal-component projections of decoder directions; an activation-weighted terrain and decoder-node view.
- **Within-model continuity:** cosine similarity between mean feature vectors on successive turns.
- **Across-model comparison:** linear centered kernel alignment (CKA) between aligned token-level hidden states, with shuffled-token and different-line controls.

The interactive demonstration separates the recorded source data from presentation effects and supports a progressive teaching interface. Its longer 12-turn rehearsal includes authored follow-ups, not new model activation measurements.

## Preliminary observations

| Metric | Descriptive mean |
| --- | ---: |
| SAE reconstruction R², Qwen3-0.6B | 0.272 |
| SAE reconstruction R², Qwen3-1.7B | 0.242 |
| Same-history CKA, 126 matched histories | 0.970 |
| Expected token-order shuffled CKA, 126 histories | 0.765 |
| Same-history CKA in different-line control subset, 92 histories | 0.972 |
| Different-line control CKA, matched turn depth and token count | 0.928 |

The 64 selectable six-turn paths share 126 distinct recorded histories per model; they are not 64 independent experiments. In particular, the different-line control is already high. These observations describe representational geometry, not translation accuracy or proof of shared understanding.

## Research direction

The next step is a matched sender–receiver evaluation on previously unseen, permitted combinations, separating literal dictionary lookup from contextual interpretation. Future tests should include vocabulary-matched alternatives, fixed final questions with different earlier histories, unsupported-combination controls, and independently scored behavioral answers. Live voice and avatar delivery are interface components, not evidence of semantic performance.

## Project material

- [Mathematical overview](math.md)
- [Methods and results video](Sema_Methods_and_Results.mp4)

The full codebook, exact grammar constraints, training corpus, model prompts, probe weights, and implementation remain private. This repository presents selected methods and results rather than a full reproducibility release. Technical questions and constructive discussion are welcome.
