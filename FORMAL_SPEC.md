# Formal specification (candidate)
**Research specification v0.2 — candidate formalism; internal numerical reference remains v0.1**

## 1. State, frame and observation

Let a frame be fixed by focal subject, boundary, objective, observation time and forecast horizon. Let $S_t=(T_t,D_t,N_t)$ denote latent Heaven, Earth and Human components. Observations $O_t$ are noisy, incomplete measurements of these components and their relationships, not the complete latent state.

Each extracted feature has a scope, reference, time, evidence pointer and applicability status. Let the state tensor $B_t$ have shape $(3,4,2)$ and entries in $[0,1]$ before quantization. A distinct applicability mask and observation mask of the same shape distinguish inapplicable and unobserved entries. Confidence and inferred values are separate fields. Independent polarities need not sum to one.

For quantitative axes, a positive and a negative deviation from a domain-specified reference can be measured separately across scopes. More general semantic channels require independently grounded annotations. Aggregation must not cancel opposing evidence or conflate distinct subjects.

For the numerical reference, also retain a phase-coordinate tensor $Z_t$ of shape $(3,5,2)$ with values in $[-1,1]$. The final dimension stores local real and imaginary coordinates; it is not a categorical probability. The 24 $B$ channels and 30 $Z$ coordinates form 54 numeric slots, each with distinct observation and applicability masks. A concrete candidate state differs from a partial observation.

## 2. Structured quantization

With $L_k$ discrete levels per channel, a candidate scalar quantizer is

$$q_k(x)=\operatorname{round}((L_k-1)\,\operatorname{clip}(x,0,1)).$$

Decode by dividing by $L_k-1$. For a channel on $[l,h]$, first rescale to $[0,1]$ and undo that rescaling on decode. The reference uses five levels per group by default (B: [0,1], Z: [-1,1]). The product codebook has $\prod_k L_k$ possible combinations, with a theoretical information ceiling of $\sum_k\log_2 L_k$ bits. Actual fixed-length coding may require rounding up, and masks, identifiers, evidence pointers, interactions and headers incur additional cost.

Eight binary state channels give $2^8=256$ codes for one fully applicable, fully observed component. The tripartite tensor has 24 state channels, not just eight. None of these cardinalities implies that all codes are empirically realizable.

FSQ, learned vector quantization and other codebooks are valid alternatives. STE may approximate gradients for discrete operations but does not establish that compression is optimal. Evaluate the rate–distortion frontier using downstream predictive loss, not just reconstruction.

## 3. Phase- and action-aware representation

Let $p\in[0,1]^5$ encode mode intensities or let a simplex vector encode uncertainty over one categorical mode; do not confuse these two meanings. An optional complex resultant is

$$z=\sum_{k=0}^{4} p_k e^{i\theta_k}.$$

This map is many-to-one; preserve the original vector or residuals if needed. Equally spaced $\theta_k=2\pi k/5$ is an ablation candidate, not a physical law.

An interaction is a directed record with source and target, action phase distribution, target phase distribution, intensity, duration, context and observation status. Multiple simultaneous actions can be represented as sparse edges. The interaction may affect more than one state coordinate.

One candidate phase topology uses the directed cycle $i\to i+1\pmod5$ as a generative prior and $i\to i+2\pmod5$ as a restraining prior. All other relations may be learned. Distinguish the sign of the relation from the desirability of its outcome.

## 4. Adaptive dynamical prior

A candidate effective interaction operator is

$$A_{\mathrm{eff}}(S)=A_0\odot G_\theta(S)+R_\theta(S),\qquad G_\theta(S)\geq 0.$$

$A_0$ specifies the initial signed topology; $G$ adjusts strength; $R$ allows extra edges or reversal. Penalize unnecessary residual complexity only insofar as independent data justify that regularization. Validate signs and phase labels under interventions or controlled simulations. Do not force a model to fit contradicted relationships.

More broadly, let $F_\theta$ be a learned conditional transition operator. It may be stochastic or set-valued:

$$S_{t+1}\in F_\theta(S_t,U_t,C_t).$$

A single deterministic prediction is a special case. Use actions, boundaries and history explicitly; do not infer causality from predictive accuracy.

### Numerical reference v0.1 (implemented internally)

The local complex-coordinate representation keeps five complex nodes for each role, rather than retaining only a summed resultant. Define $A_0[i,j]$ as +1 for a one-step cyclic edge from j to i, -1 for a two-step edge, otherwise 0. The checkpoint-constant effective operator is $A=A_0\odot\exp(g)+D$ (ten active gains and 25 signed residuals). A trainable off-diagonal 3×3 role operator R has six coefficients. Shared cross-maps W_bz (8×10) and W_zb (10×8) and five angular rates complete the 206 parameters. The initial topology is a soft prior.

In local coordinates, with x = B - 0.5 on applicable channels and known directed action tensor U[r,s,i,j] (target role, source role, target phase, source phase), the reference uses the following index-aware update:

```text
F[r,i,j] = sum_s U[r,s,i,j] * (1 + 0.5 Re(Z[s,j]))
drive[r,i] = sum_j A[i,j] * F[r,i,j]

dZ = -d_z Z + A Z + R Z + reshape(x W_bz)
     + i Ω Z + drive_in_real_coordinate
Z_next = mask(clip_and_optional_FSQ(Z + dt dZ))
dB = -d_b x + R x + flatten(Z_next) W_zb
B_next = mask(clip_and_optional_FSQ(B + dt dB))
```

Here A acts along phases, R along roles; dt and decay constants are configured, and output FSQ is optional (off by default). Bounds and clipping are not proof of stability. The trainer minimizes masked one-step squared error plus optional residual regularization. The current $A^+=\max(A,0)$ and $A^-=\max(-A,0)$ are derived from a single signed matrix, **not** independently identifiable simultaneous effect operators. The data schema retains separate promote/restrain evidence; a future Heart must model both independently and validate them on data.

The SHQ1 compact observation representation uses a four-byte identifier, two 16-bit level counts, two seven-byte masks, observed symbols at fixed-length bits and zero padding. It excludes frame/evidence metadata and actions. This is loss of numeric precision with mask preservation, not proof of task-preserving semantic compression.

## 5. Reasoning under missingness

Let $\Omega$ be a finite candidate grid (or a symbolic representation of it) and $O$ a partial observation. Define the admissible state set

$$\mathcal A(O)=\{s\in\Omega:\exists\ \text{an observation-compatible realization of }s\}.$$

With a hard predicate $C$ backed by independent knowledge, form $\mathcal A_C=\{s\in\mathcal A: C(s)\}$. Unknown coordinates originally admit all applicable code levels, not a default zero or imputed value. No confidence scores are invented.

Propagate all admissible state / action / boundary hypotheses to Horizon $h$:

$$\mathcal R_{t+h}=\bigcup_{s\in\mathcal A_C}\ \bigcup_{u,c\in\mathcal U,\mathcal C} F_\theta^{(h)}(s,u,c).$$

The notation abstracts over time-indexed action and context sequences; practical computation must respect their admissible transitions. Model uncertainty and quantization error require conservative enclosures or explicitly calibrated approximations. A learned soft prior ranks alternatives but cannot certify an impossibility.

For two missing boundary components with two binary polarity channels each, there are 16 possible one-step boundary codes within that abstraction (not 16 exact worlds). A multistep search may grow exponentially; exploit validated constraints, symbolic sets, dynamic programming or certified bounds. If using sampling or beam search, mark coverage as approximate. Do not label a pruned alternative impossible merely because it was not explored.

An empty candidate set triggers a contradiction, out-of-vocabulary alert or model review rather than forced completion.

For the reference with two fully unknown and applicable roles and five levels per coordinate, there are 5^36 candidate codes. A search-budget error is unresolved inference, not an empty admissible set. Exact enumeration is only available within submitted finite joint support and explicit action plans; there is no certified symbolic propagation in the current reference.

## 6. Macro-transitions

Let $Q_3$ be a candidate three-bit encoder, constrained or learned only after defining useful macrostate axes. The set of macro-transitions at horizon $h$ is

$$\mathcal T_h=\{(Q_3(s_t),Q_3(s_{t+h})): s_t,s_{t+h}\text{ lie on an admissible trajectory}\}.$$

The ordered pair vocabulary has at most 64 classes. Current reference contrasts yield experimental bits with deadband alternatives and an ordered index 8 Q_start + Q_end. They are not learned classical trigrams. Test semantic composition with independent line-level, trigram-level and transition-level anchors; preserving mixed polarity and ambiguity is required. If the start code is known, there are at most eight possible end codes. Preserve witness paths, branching conditions, elapsed time, uncertainty and finer state information wherever available. The diagonal is an unchanged macro-code, not proof of unchanged microstate.

## 7. Energy

Any energy function $E$ must declare its domain, units (if any), reference and interpretation. $\Delta E=E(s_t)-E(s_{t+h})$ measures change in this defined model quantity. A positive value is neither evidence of real-world intervention benefit nor a causal estimate. Where intended, evaluate stability using appropriate theory for forced and stochastic systems. Domain outcomes and utility remain separate.

The reference uses a candidate quadratic potential around an adapter-supplied reference:
$$E(S)=\tfrac12\sum_k w_k(S_k-S_{\mathrm{ref},k})^2+\tfrac\lambda2\|A(Z-Z_{\mathrm{ref}})\|^2.$$
Weights and graph coefficient are nonnegative and applicability masks are respected. The reported ranges/ranks compare this quantity only; E has not been demonstrated to be a Lyapunov function or a universal balance measure.

## 8. Testable properties

- Validity: a hypothesis inconsistent with a sound hard constraint is rejected.
- Monotonic refinement: for added consistent observations under a fixed vocabulary and constraint model, the admissible state set cannot expand.
- Coverage relative to the model: exhaustive enumeration covers all admitted codes, not all physical trajectories.
- Soft-prior non-exclusion: reversing an unvalidated phase relation alone does not reject a candidate.
- Uncertainty distinction: unknown, not applicable, observed absence and simultaneous opposing channels remain distinguishable.

These are desired properties of the formal abstraction. Actual implementations require tests and empirical evaluation.
