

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

## Stance Geometry: Does a question-to-affirmation direction generalize?

Inspired by Li et al., [The Geometry of Concepts: Sparse Autoencoder Feature Structure](https://doi.org/10.3390/e27040344) (2025), I tested whether a grammatical operation corresponds to a consistent direction in Qwen's activation space.

For a fixed proposition $p$, define the difference between the affirming and questioning representations:

$$
\Delta(p)=h(p,\mathrm{affirmation})-h(p,\mathrm{question}).
$$

Train a reference direction on the other content groups and compare it with a held-out difference using cosine similarity. The crucial control reverses the meanings assigned to the two stance symbols while maintaining the **semantic direction** (question to affirmation). This distinguishes a codebook-stable operation from a direction tied to symbol identity.

The pilot used 23 content triples across four held-out groups (15 wholly new triples), two marker choices and two code assignments: 92 prompt evaluations per pinned Qwen checkpoint. Within each mapping, the paired inputs differed by exactly one marker token. We also measured a later, identical probe-token position. The pre-marker activations were identical in the paired counterfactuals.

| Measurement: mean held-out cosine to standard-map reference | Qwen3-0.6B | Qwen3-1.7B |
| --- | ---: | ---: |
| Marker hidden state, original mapping | +0.964 | +0.932 |
| Marker hidden state, meaning-swapped mapping | -0.755 | -0.510 |
| Identical downstream probe, original mapping | +0.813 | +0.514 |
| Identical downstream probe, meaning-swapped mapping | -0.598 | -0.516 |
| Marker SAE code, original mapping | +0.974 | +0.944 |
| Marker SAE code, meaning-swapped mapping | -0.719 | -0.635 |
| Downstream SAE code, original mapping | +0.792 | +0.511 |
| Downstream SAE code, meaning-swapped mapping | -0.654 | -0.581 |

Behavioral checks used forced-choice model logits, not generated translations. The original fixed-label classifier always favored the statement answer on both checkpoints (balanced accuracy 50%). A separate label-order-counterbalanced diagnostic was run on eight wholly new triples to check response-label bias; ties were not counted as correct. The two tests are reported separately:

| Check | Qwen3-0.6B | Qwen3-1.7B |
| --- | ---: | ---: |
| fixed-label standard | 23/46 | 23/46 |
| fixed-label swapped | 23/46 | 23/46 |
| paired-label diagnostic, standard | 8/16 (0 ties) | 8/16 (0 ties) |
| paired-label diagnostic, swapped | 6/16 (5 ties) | 8/16 (0 ties) |

The direction is consistent under the fixed mapping but points broadly opposite under the changed assignment in both checkpoints. It is therefore **not invariant to the codebook**. The downstream probe and SAE comparisons further characterize where symbol-sensitive structure persists. The behavioral checks are not evidence of a fluent shared language; the geometric result alone cannot establish a causal semantic operation.

This is a bounded experiment with dependent observations and no claim of statistical significance or biological analogy. A stronger test would require independently verified meaning judgments and matched context interventions. See the [stance-geometry results video](Sema_Stance_Geometry_Results.mp4).

## Research direction

The next step is a matched sender–receiver evaluation on previously unseen, permitted combinations, separating literal dictionary lookup from contextual interpretation. Future tests should include vocabulary-matched alternatives, fixed final questions with different earlier histories, unsupported-combination controls, and independently scored behavioral answers. Live voice and avatar delivery are interface components, not evidence of semantic performance.

## Selected references

- Li et al. (2025), [The Geometry of Concepts: Sparse Autoencoder Feature Structure](https://doi.org/10.3390/e27040344), Entropy. Geometric organization in SAE features.
- Bricken et al. (2023), [Towards Monosemanticity: Decomposing Language Models With Dictionary Learning](https://transformer-circuits.pub/2023/monosemantic-features). Sparse dictionary-learning background.
- Kornblith et al. (2019), [Similarity of Neural Network Representations Revisited](https://proceedings.mlr.press/v97/kornblith19a.html), ICML. CKA methodology.
- Hewitt and Liang (2019), [Designing and Interpreting Probes with Control Tasks](https://aclanthology.org/D19-1275/), EMNLP-IJCNLP. Diagnostic controls.
- Lazaridou et al. (2017), [Multi-Agent Cooperation and the Emergence of (Natural) Language](https://arxiv.org/abs/1612.07182), ICLR. Multi-agent communication.
- Lake and Baroni (2018), [Generalization without Systematicity: On the Compositional Skills of Sequence-to-Sequence Recurrent Networks](https://proceedings.mlr.press/v80/lake18a.html), ICML. Compositional generalization.

## Project material

- [Mathematical overview](math.md)
- [Methods and results video](Sema_Methods_and_Results.mp4)

The full codebook, exact grammar constraints, training corpus, model prompts, probe weights, and implementation remain private. This repository presents selected methods and results rather than a full reproducibility release. Technical questions and constructive discussion are welcome.
