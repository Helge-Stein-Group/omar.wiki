## The Grow-Prune Strategy

At the heart of `omar` is the grow-prune strategy, as introduced in the original MARS algorithm by Friedman. The goal is to discover an interpretable, additive model made up of piecewise linear basis functions. This is accomplished in two main phases:

### 1. Basis expansion (Grow Phase)
<p align="center">
  <img src="https://github.com/user-attachments/assets/a4827bbe-3f38-40ba-80eb-19285441cb78">
</p>

The grow phase incrementally adds basis functions that best reduce the residual error. Each new pair of basis functions is a product of:

* a parent basis function already in the model, that is a promising candidate (queued by previous lof reductions),
* a new dimension (covariate), and
* a split point (root).

This produces expressions like:


$$ (x[c] - r)_+ * B_p(x)$$

where:

* $x[c]$ is the value of the c-th input feature,
* $r$ is a threshold (root),
* $(x - r)_+ = \max(x - r, 0)$, and
* $B_p(x)$ is an existing basis function.

The full expansion in pseudocode is
<p align="center">
  <img src="https://github.com/user-attachments/assets/d14ba386-fd8b-4167-9f01-c080e93b362a">
</p>

### 2. Pruning Bases (Prune Phase)

Once the maximum number of basis functions has been added, the model is often overfit. To address this, a greedy backward pass iteratively removes basis functions that increase a regularized error metric (LOF) the least. This improves generalization and yields a more compact model. The full pseudocode is

<p align="center">
  <img height=400pt src="https://github.com/user-attachments/assets/bb0868a7-b9c9-4195-9beb-f8324821524a">
</p>


## Complexity and Efficiency

Without heuristics, evaluating all basis candidates would require:

* $O(NdM^2)$ basis fits
* $O(M^3)$ time per least-squares solution (Cholesky)

where:

* $N$ is the number of samples,
* $d$ is the input dimension, and
* $M$ is the maximal number of basis functions.

To make this feasible in practice, `omar` leverages:

* **Efficient Cholesky updates** using a rank-1 decomposition technique \[Krause & Igel, 2015], avoiding recomputing from scratch.
* **Candidate queues** to limit which parents are considered.
* **Parallel backend (OpenMP in Fortran)** to search over (parent, covariate) pairs concurrently.

This leads to significant speedups without compromising model quality, theoretically achieving $O(dnM^2)$. See the \[\[Performance Benchmarks|Performance Benchmarks]] page for practical runtimes.

---

For deeper theoretical foundations, refer to:

* J. Friedman, "Multivariate Adaptive Regression Splines" (1991)
* J. Friedman, "Fast MARS" (1993)