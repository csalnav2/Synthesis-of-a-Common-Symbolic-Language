# Synthesis of a Common Symbolic Language

**Sema | Shared Meaning — selected mathematical framework**

This project investigates whether a controlled symbolic structure can express shared meaning across distinct AI agents, and whether agreement in interpretation is reflected in their internal representations. Sema is a constructed experimental language, not a claim of spontaneously emergent language or demonstrated general fluency.

## 1. Compositional representation

Represent the intended content of a message by an ordered tuple

$$
m=(s,r,o,\sigma)\in\mathcal S\times\mathcal R\times\mathcal O\times\Sigma,
$$

where $s$ is a subject, $r$ a relation, $o$ a target, and $\sigma$ the communicative stance (for example, question or affirmation).

A role-sensitive encoding $E$ maps a permitted tuple to a symbolic sequence:

$$
x=E(m),\qquad m\in\mathcal M,\quad
\mathcal M\subseteq\mathcal S\times\mathcal R\times\mathcal O\times\Sigma.
$$

Not every Cartesian-product combination is licensed. A receiving agent attempts to reconstruct the intended meaning, conditioned on its conversation history $c$:

$$
\widehat m=D_B(x,c).
$$

For an independent sender–receiver test, a useful exact-recovery measure is

$$
A_{A\to B}=\frac{1}{N}\sum_{i=1}^{N}
\mathbf 1\!\left[D_B(E_A(m_i),c_i)=m_i\right].
$$

This is a proposed evaluation of communication, not a number inferred from the visualizations. The controlled dictionary itself is a necessary non-neural baseline. A successful lookup cannot by itself establish emergent semantics.

## 2. Sparse representations of internal activity

For each model, let $h_t\in\mathbb R^d$ denote its recorded transformer activation after processing token $t$. The two models use separate, frozen 96-feature sparse autoencoders (SAEs). With a calibration mean $\mu$ and positive scale $s_0$,

$$
u_t=\frac{h_t-\mu}{s_0},\qquad
z_t=\operatorname{ReLU}(W_eu_t+b_e),
$$

$$
\widehat h_t=\mu+s_0 W_dz_t.
$$

A standard sparse-reconstruction objective underlying this type of probe is

$$
\mathcal L=
\mathbb E_t\left[\frac{1}{d}\|u_t-W_dz_t\|_2^2
+\lambda\frac{1}{k}\|z_t\|_1\right],\qquad k=96.
$$

The SAE is a low-dimensional measurement instrument, not the language model's native decoder and not proof that each feature corresponds to a unique concept. A useful reconstruction diagnostic on one recorded line is

$$
R^2=1-
\frac{\sum_t\|h_t-\widehat h_t\|_2^2}
{\sum_t\|h_t-\mu\|_2^2}.
$$

Here the denominator is referenced to the SAE's calibration mean; it is not a conventional test-set-mean regression score.

## 3. Within-model continuity

For dialogue turn $j$, average the nonnegative SAE features over its $T_j$ tokens:

$$
\bar z_j=\frac1{T_j}\sum_{t=1}^{T_j} z_{j,t}.
$$

The cosine between means of consecutive turns is

$$
C_j=\frac{\bar z_j^\top\bar z_{j-1}}
{\|\bar z_j\|_2\|\bar z_{j-1}\|_2}.
$$

Larger values indicate similar feature patterns. Extending this to lagged comparisons would help distinguish short-lived similarity from recurrent structure, provided shared histories are deduplicated. Repeated vocabulary can also produce high cosine similarity; neither a high value nor a visually persistent peak establishes semantic memory.

## 4. Across-model representational similarity

A feature index in one model's SAE is not intrinsically equivalent to the same index in another. Instead, compare hidden-state geometry with linear centered kernel alignment (CKA).

Let $X\in\mathbb R^{n\times d_A}$ and $Y\in\mathbb R^{n\times d_B}$ contain hidden states for the same $n$ aligned tokens. Define

$$
H=I_n-\frac1n\mathbf1\mathbf1^\top,
\qquad K=HXX^\top H,\qquad L=HYY^\top H.
$$

The normalized alignment is

$$
\operatorname{CKA}(X,Y)=
\frac{\operatorname{tr}(KL)}{\|K\|_F\|L\|_F}.
$$

The implementation verifies matching symbolic histories and token ordering. A token-order permutation control and different-line comparisons help establish how much similarity can arise from common syntax or tokens, independent of the intended meaning.

## 5. Geometric visualization

The decoder view projects learned SAE decoder directions into three principal coordinates, separately for each model. In the terrain view, a smooth height field combines nearby active features in the first two projected coordinates. Schematically,

$$
F(q)=\sum_{i=1}^{k} z_i^2\,K_i(q),\qquad
h(q)=f\!\left(\sqrt{F(q)}\right),
$$

where $K_i$ is a localized nonnegative spatial kernel and $f$ is a bounded monotone display transformation.

The landscape is an interpretable projection of recorded features, not a physical neural surface. Nearby decoder links are projection-based visual guides, not causal neural connections. Texture, lighting, interpolation, and audio-driven motion are presentation layers. The full-dimensional activations, not the rendered pixels, determine the quantitative metrics.

## 6. Preliminary observations and scope

The archived experiment contains 64 selectable six-turn dialogue paths, sharing 126 distinct measured histories per model. The 12-turn presentation adds six authored practice turns; these do not constitute additional measured activations.

| Descriptive quantity | Observed mean |
|---|---:|
| SAE reconstruction $R^2$, Qwen3-0.6B | 0.272 |
| SAE reconstruction $R^2$, Qwen3-1.7B | 0.242 |
| Same-history linear CKA (126 matched histories) | 0.970 |
| Expected token-order shuffled CKA (same 126 histories) | 0.765 |
| Same-history CKA in the different-line control subset (92 histories) | 0.972 |
| Mean different-line control CKA (matched turn depth and token count) | 0.928 |

The high different-line control is informative: substantial alignment exists even when the symbolic line changes. The remaining difference motivates more carefully controlled tests, but does not establish semantic equivalence, independent generalization, or causality. Shared dialogue prefixes are statistically dependent, and these are descriptive averages rather than significance tests.

The experimental grammar supports new candidate combinations. The next research milestone is independent generation and interpretation of unseen propositions, with matched lexical controls, contextual disambiguation tests, and explicit abstention when a combination is unsupported. A dictionary-only baseline can already round-trip the literal permitted candidates. Actual live model performance on the expanded compositions is not yet established.

## Selected methodological references

- Bricken et al., [Towards Monosemanticity: Decomposing Language Models With Dictionary Learning](https://transformer-circuits.pub/2023/monosemantic-features) (2023). Background on sparse autoencoder features.
- Kornblith et al., [Similarity of Neural Network Representations Revisited](https://proceedings.mlr.press/v97/kornblith19a.html) (ICML 2019). Background on centered kernel alignment.

*Selected technical overview. The complete codebook, exact composition constraints, training corpus, checkpoints, optimization settings, prompts, and experimental implementation are intentionally not included in this disclosure. This document is not a full reproducibility release.*
