# Example: completely unobserved boundaries
**Pedagogical toy only — not the STRANGE research implementation**

Consider an abstract system with an observed scalar state $n_t=2$ on a grid from 0 to 4. Both enclosing context (Heaven) and substrate (Earth) are unobserved. For illustration, each boundary has two independent binary channels, $(y,x)$, with $y$ and $x$ mapped by an explicitly invented rule to negative and positive contributions to this single scalar. In a real domain, no such universal sign mapping is assumed.

Each boundary has four possible codes: 00, 10, 01, 11. Enumerate all 16 joint hypotheses. For each candidate, define the deliberately simple synthetic transition

$$n_{t+1}=2+(x_T-y_T)+(x_D-y_D).$$

All 16 initial candidates are admissible and the reachable endpoint set is {0, 1, 2, 3, 4}. The two codes 00 and 11 have the same net contribution in this toy model but are not the same evidence state.

Suppose a subsequently observed hard constraint establishes that the Heavenly positive contribution is present ($x_T=1$). Only eight joint hypotheses remain, with endpoint set {1, 2, 3, 4}. If the next endpoint is observed to be 3, retain all candidates that yield that endpoint; do not select one cause arbitrarily.

A prior or learned preference about phase interaction could rank the remaining candidates. It cannot eliminate any solely because its soft score is low. No probability is assigned in this illustrative example.

This illustrates a principle only: exhaustive enumeration can be practical for a small finite abstraction, and new constraints can narrow it. It does not prove that five phases, Eight-Principle semantics or the proposed triadic abstraction improve real forecasting.
