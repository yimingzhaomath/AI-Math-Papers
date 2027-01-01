## What is this repo?

This repository contains a series of AI-generated mathematics papers. The models used so far include Sol-6.2, Astra-6.2, Astra-6.3, Opus-5.5, Opus-5.6, and Fable 5.2.

---

## Why are there no authors listed on these papers?

The short answer is that there are no individuals or entities that can be held responsible for these papers. Additionally, if a reader wants to contact someone for clarification about a paper, there is no one they can email.

Here is the longer answer.

- Why am I not listed as an author on these papers? I believe that to be listed as an author on any paper, one has to make *significant* contributions to the main result. I do not consider paying for an AI subscription and the occasional ``solve it``, ``try harder``, or ``why don't you try the method in this paper`` to be sufficient contributions. But what's more important is that I don't think I can (at least right now) take responsibility for the mathematical correctness and the literature review of these papers *unless* I spend a *significant* amount of time carefully checking every line of proof (gaps are usually in the most innocent-looking places, which are easiest to overlook) and reviewing every relevant paper in the literature to determine how much credit each paper leading to the final resolution of the problem deserves. Let's face it: since September 2026, arXiv submissions have more than doubled. It is getting impossible to keep up with the literature. I should also emphasize that not every problem solved here is something I would otherwise spend time solving if AI wasn't a thing. In the past, people worked on problems that were of personal interest to them. They might have been interested in a problem because it was given to them by their PhD advisor when they started, or because it had a natural appeal to them (in other words, it fit their “taste”). It might also have been the case that they initially thought a problem was not interesting, but working on it exposed some unexpected “core” mathematical phenomenon that they found interesting or that even led to new conjectures. However, I do not think that people were working on a *massive* number of problems for the simple reason that they were open.
- Why aren't ChatGPT or Claude listed as authors on these papers? In the past, I have done whatever I could to ensure that a paper was error-free (including both the mathematical content and the literature review). It has not always turned out to be error-free, but I have tried my best. My motivation comes down to upholding my reputation: if a person repeatedly publishes papers with errors, they will eventually lose credibility and therefore lose respect in the scientific community. I have often spent months proofreading and figuring out ways to present my results in the best possible way. Now, suppose (and I think it is very likely that this is the case) a paper below contains a small issue: it attributes a result to one paper when it should have attributed it to another paper from 20 years ago. This happens often, as things get lost and rediscovered (both in life and in science). Or, God forbid, there is a small gap in the proof that is overlooked. Have you ever asked ChatGPT a question, received the wrong answer, and been wise enough to point it out? ``Sorry, you were right! I should have searched ...`` The stakes are much higher in the mathematics and science community, as later results necessarily build upon previous ones. If the previous ones are incorrect, well, you get the picture: you just wasted some other person's time and research funds. And the more prestigious your status, the more severe the consequences, as your research reaches a wider audience. Now, what do you do when an AI company is the author? Do you send a harshly worded email to the company? Do you post a tweet to damage the reputation of that “author”? Or do you ask that “author” to fix it? You get the picture, and that is why these papers will remain authorless.

---
## Summary of AI-generated papers in this repo (AI-generated)

- **[A dynamical criterion for the interior Lₚ Minkowski problem](papers/sublinear-minkowski-range.pdf)**
  - **Problem** — Which measures are $L_p$ surface area measures of convex bodies containing the origin in their interiors for $0 \lt p \lt 1$?
  - **Main result** — For $n\ge 2$, a solution exists exactly when the measure charges every open hemisphere and an explicit limit is positive. The limit gives the best centered inradius-to-circumradius ratio.

- **[A finite-dimensional criterion for the centro-affine Minkowski problem](papers/centro-affine-range.pdf)**
  - **Problem** — Which smooth positive functions on the sphere arise as reciprocal centro-affine curvatures?
  - **Main result** — A finite-dimensional criterion characterizes existence without symmetry assumptions. A convergent iteration reconstructs the body.

- **[Uniqueness in the chord Minkowski problem](papers/chord-minkowski-uniqueness.pdf)**
  - **Problem** — Does the chord measure of order $q$ determine a convex body up to translation?
  - **Main result** — For $n\ge 2$ and $q \gt n+1+\beta_\ast$, with $2 \lt \beta_\ast \lt 3$, three pairwise nonhomothetic boxes share a chord measure. One is incongruent to the other two.

- **[The range of Gaussian surface area measures](papers/gaussian-surface-area.pdf)**
  - **Problem** — Which measures on the sphere arise as Gaussian surface area measures of convex bodies containing the origin in their interiors?
  - **Main result** — For $n\ge 2$, a measure qualifies exactly when it charges every open hemisphere and its mass is at most a threshold given by an explicit series in the normalized measure.

- **[Wills polynomials with roots in the right half-plane](papers/wills-polynomial-stability.pdf)**
  - **Problem** — In which dimensions do all zeros of every convex body's Wills polynomial have negative real part?
  - **Main result** — Exactly in dimensions up to seven. In every higher dimension, some convex body has a zero with positive real part.

- **[Integrability of surface area measures of convex sets asymptotic to a cone](papers/asymptotic-cone-measure-growth.pdf)**
  - **Problem** — Must $\int_0^{\pi/2} A(t)^{1/(n-1)}\thinspace\mathrm{d}t$ be finite, where $A(t)$ measures surface area with normals more than angle $t$ inside the polar cone?
  - **Main result** — No. In each dimension $n\ge 3$, the sharp threshold for integrating $[tA(t)^{1/(n-1)}]^q$ against $dt/t$ is $q\ge n-1$.

- **[The weighted Blaschke–Santaló inequality for homogeneous potentials of degree at most two](papers/weighted-santalo-homogeneous-potentials.pdf)**
  - **Problem** — Which even, strictly convex homogeneous potentials, $C^2$ away from the origin, of degree $1 \lt p\le 2$ satisfy the weighted Blaschke–Santaló inequality?
  - **Main result** — In dimensions $n\ge 2$, the sharp constant is infinite below degree two. At degree two, the inequality holds exactly for positive definite quadratic forms.

- **[The weighted Blaschke–Santaló inequality for homogeneous potentials of degree larger than two](papers/weighted-santalo-above-two.pdf)**
  - **Problem** — Which even, strictly convex homogeneous potentials, $C^2$ away from the origin, of degree $p \gt 2$ satisfy the weighted Blaschke–Santaló inequality?
  - **Main result** — A family of convex minimization problems characterizes the inequality. For a fixed smooth, strictly convex planar norm ball, some $p \gt 2$ works exactly when the inverse Gauss map is Hölder continuous.

- **[A counterexample to Jerison’s two hyperplane conjecture](papers/jerison-two-hyperplane.pdf)**
  - **Problem** — Must both halves of a least-perimeter bisection of a symmetric convex body contain opposite caps of uniformly positive volume fraction?
  - **Main result** — No. In every dimension $n\ge 4002$, no positive fraction works even if it may depend on the dimension.

- **[Convex hulls of isoperimetric regions of log-concave measures](papers/isoperimetric-convex-hull.pdf)**
  - **Problem** — Can a convex set of mass bounded away from one always contain an isoperimetric region of prescribed mass $0 \lt \alpha \lt 1/2$ for a strictly log-concave probability measure?
  - **Main result** — No. In every dimension $n\ge 2$ and for every such $\alpha$, the region can have full convex hull even after removing any null set.

- **[The isoperimetric inequality for floating areas on the sphere](papers/spherical-floating-area.pdf)**
  - **Problem** — Which spherical convex bodies in an open hemisphere maximize $L_p$ floating area at fixed volume?
  - **Main result** — Geodesic balls are the unique maximizers in every dimension $n\ge 2$ for every finite $p\ge 1$.

- **[Minimal sections of Cartesian powers of symmetric convex bodies](papers/block-sections-cartesian-powers.pdf)**
  - **Problem** — Which sections of $K^m$ defined by a single nontrivial relation $\sum_i a_i x_i=0$ have least volume for an origin-symmetric convex body $K$?
  - **Main result** — The minimum is $\mathrm{vol}(K)^{m-1}$, attained exactly when the relation fixes one factor at the origin.

- **[Extremal hyperplane sections of the cube at prescribed distance](papers/fixed-offset-cube-sections.pdf)**
  - **Problem** — Which hyperplane sections of a cube have smallest and largest volume at a given positive distance from its center?
  - **Main result** — All extrema and ties are classified for $n\ge 2$. One can always choose a minimizing normal with all nonzero coordinates equal in magnitude. This can fail for maximizers.

- **[Minimum central slabs of the cube](papers/minimum-centered-cube-slabs.pdf)**
  - **Problem** — Which central slab of a given width cuts the least volume from the unit cube?
  - **Main result** — For $n\ge 4$, as width increases, the minimizing normal switches from an edge direction to diagonals of square faces, three-dimensional faces, and finally the whole cube.

- **[Maximal Gaussian hyperplane sections of the cube](papers/gaussian-cube-sections.pdf)**
  - **Problem** — Which central hyperplane sections of a cube maximize Gaussian measure?
  - **Main result** — For $n\ge 3$, the maximizing normals switch from square-face diagonals to main diagonals as the cube grows. Both tie at a unique threshold that decreases strictly with dimension.

- **[The dilation Gaussian Busemann–Petty problem in dimensions five and six](papers/gaussian-busemann-petty.pdf)**
  - **Problem** — If every central hyperplane section of $rK$ has at most the Gaussian measure of the corresponding section of $rL$ for all $r \gt 0$, must the same hold for the origin-symmetric bodies $K$ and $L$?
  - **Main result** — No. Bodies of revolution give counterexamples in both dimensions five and six.

- **[Affine quermassintegrals of the cross-polytope](papers/affine-quermassintegrals.pdf)**
  - **Problem** — Is the normalized affine quermassintegral for $k$-dimensional projections always bounded by $C\sqrt{n/k}$ for an absolute constant $C$?
  - **Main result** — No. The cross-polytope gives a lower bound of $\frac{\sqrt n}{17}$ for $1\le k\le\frac{\log n}{2\log 5}$. The universal upper bound of order $\sqrt n$ is sharp.

- **[Iterations of the intersection body operator](papers/intersection-body-iterates.pdf)**
  - **Problem** — Do repeated applications of the intersection body operator to any star body converge to the ball in Banach–Mazur distance?
  - **Main result** — Yes, in every dimension $n\ge 3$. After rescaling, the even and odd iterates converge exponentially to an ellipsoid and its intersection body, respectively.
