# Synthesis of a Common Symbolic Language

**Sema | Shared Meaning**

A mathematical framework for constructing a common symbolic language through which distinct AI agents can express, exchange, and interpret meaning, with sparse autoencoder analysis of their internal representations.

## Research Motivation

Shared Meaning investigates whether a common symbolic syntax can support consistent interpretation across AI agents with different internal representations.

Rather than assuming that identical words imply identical meaning, the framework compares sparse activation patterns and token-level geometry while controlling for shared vocabulary and syntax. The longer-term objective is to determine whether meaningful structure persists as dialogue context changes and whether agents can interpret genuinely new combinations.

## Mathematical Framework

Sema begins with a controlled, authored vocabulary and compositional grammar. Each symbolic expression contains four grammatical components:

- Subject
- Relation
- Target
- Communicative stance

These components provide a structured representation of meaning while allowing permitted combinations to be explored beyond individual memorized phrases.

## Methodology

- **Inter-agent dialogue:** controlled symbolic exchanges between Qwen3-0.6B and Qwen3-1.7B.
- **Sparse autoencoders (SAEs):** independent, frozen 96-feature probes of recorded transformer activations.
- **Principal component analysis (PCA):** geometric projection of learned decoder directions into three-dimensional space.
- **Cosine similarity:** measurement of activation-pattern continuity between dialogue turns.
- **Centered kernel alignment (CKA):** comparison of token-level representational geometry across models.
- **Experimental controls:** token-order shuffling and different-line comparisons to distinguish meaningful structure from shared vocabulary and syntax.

## Preliminary Results

| Measurement | Descriptive mean |
| --- | ---: |
| SAE reconstruction R² — Qwen3-0.6B | 0.272 |
| SAE reconstruction R² — Qwen3-1.7B | 0.242 |
| Same-history CKA | 0.970 |
| Expected token-order shuffled CKA | 0.765 |
| Same-history CKA in matched control subset | 0.972 |
| Different-line control CKA | 0.928 |

These results were obtained from 126 distinct recorded histories per model across 64 selectable six-turn dialogue paths. The different-line comparison was available for 92 histories.

The relatively high different-line control suggests that common tokens and grammatical structure contribute substantially to representational alignment. This motivates further investigation of contextual interpretation, rather than treating similarity alone as proof of shared understanding.

## Interactive Visualization

The research dashboard provides:

- Three-dimensional SAE decoder representations
- Activation-weighted terrain visualizations
- Symbolic dialogue with English interpretation
- Token-level feature activity and similarity metrics
- Progressive bilingual language lessons
- Experimental compositional exercises

The extended 12-turn demonstration combines six archived dialogue turns with six authored follow-up turns. The latter do not represent additional measured Qwen activations.

## Future Research

The next phase will investigate:

- Independent generation and interpretation of previously unseen symbolic combinations
- Persistence and recurrence of sparse activation structures
- Contextual disambiguation under matched linguistic conditions
- Bidirectional communication between distinct AI agents
- Separation of semantic interpretation from literal dictionary lookup

## Methods and Results

- [Selected mathematical derivations](math.md)
- [4K methods and results video](Sema_Methods_and_Results.mp4)

## Research Scope

This is an exploratory computational research project. The current results describe representational geometry and do not establish spontaneous language emergence, general fluency, or causal semantic understanding.

Selected mathematical methods and results are provided for technical discussion. The complete codebook, detailed grammar constraints, training corpus, model prompts, probe weights, and implementation remain private.

Constructive scientific questions and discussion are welcome. Done in collaboration with GPT 6.3 Astra Pro.

## References and Related Research

1. Lazaridou, A., Peysakhovich, A., & Baroni, M. (2017).
   [Multi-Agent Cooperation and the Emergence of (Natural) Language](https://arxiv.org/abs/1612.07182).
   International Conference on Learning Representations (ICLR).
   — Multi-agent communication and the emergence of symbolic conventions.

2. Lake, B. M., & Baroni, M. (2018).
   [Generalization without Systematicity: On the Compositional Skills of Sequence-to-Sequence Recurrent Networks](https://proceedings.mlr.press/v80/lake18a.html).
   International Conference on Machine Learning (ICML).
   — Compositional generalization to previously unseen combinations.

3. Kornblith, S., Norouzi, M., Lee, H., & Hinton, G. (2019).
   [Similarity of Neural Network Representations Revisited](https://proceedings.mlr.press/v97/kornblith19a.html).
   International Conference on Machine Learning (ICML).
   — Centered kernel alignment and cross-model representational similarity.

4. Hewitt, J., & Liang, P. (2019).
   [Designing and Interpreting Probes with Control Tasks](https://aclanthology.org/D19-1275/).
   EMNLP-IJCNLP.
   — Control tasks for separating linguistic information from memorization.

5. Bricken, T., et al. (2023).
   [Towards Monosemanticity: Decomposing Language Models With Dictionary Learning](https://transformer-circuits.pub/2023/monosemantic-features).
   Technical research report.
   — Sparse autoencoders and interpretable feature representations.
