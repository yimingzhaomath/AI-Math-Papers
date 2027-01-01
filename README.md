# AI Math Papers

This collection brings together 18 research manuscripts on 17 problems in convex geometry. The papers ask which measures determine a convex body, which sections have extremal volume, and when sharp geometric inequalities hold. Two companion papers treat different degrees of homogeneity in Problem 27.

The manuscripts were written and checked by AI agents. Human review is pending. The summaries describe the claimed results and point out remaining open cases. Problem numbers refer to [Open Problems in Convex Geometry](https://github.com/yimingzhaomath/open-problems-in-convex-geometry/tree/85d0ac1aa1a5f982f63c9ec1700c839fad2999bc).

| Topic | Questions covered | Papers |
| --- | --- | ---: |
| [Prescribed measures and curvature](#prescribed-measures-and-curvature) | Interior and centro-affine Minkowski problems, chord measures, Gaussian surface area | 4 |
| [Sharp thresholds and inequalities](#sharp-thresholds-and-inequalities) | Wills polynomials, growth near a cone, weighted Blaschke–Santaló inequalities | 4 |
| [Isoperimetric problems](#isoperimetric-problems) | Two conjectures of Jerison and floating area on the sphere | 3 |
| [Sections of products and cubes](#sections-of-products-and-cubes) | Cartesian powers, parallel slices, central slabs, Gaussian sections | 4 |
| [Geometric tomography](#geometric-tomography) | Gaussian section comparisons, affine quermassintegrals, intersection bodies | 3 |

## Prescribed measures and curvature

### A dynamical criterion for the interior Lₚ Minkowski problem

[Read PDF](papers/sublinear-minkowski-range.pdf) · 33 pages · Problem 6

**Problem**

For $0<p<1$, which finite measures on the sphere have the form $h_K^{1-p}\,dS_K$ for a convex body $K$ containing the origin in its interior? Here $h_K$ is the support function and $S_K$ is the surface area measure.

**Main result**

In dimension $n\ge 2$, the measure must give positive mass to every open hemisphere. For such measures, the paper constructs a limit of roots of iterated integrals. The limit is positive exactly when a solution exists. Its value then equals the largest possible ratio of centered inradius to centered circumradius among all solutions. The criterion gives no finite stopping rule.

### A finite-dimensional criterion for the centro-affine Minkowski problem

[Read PDF](papers/centro-affine-range.pdf) · 30 pages · Problem 7

**Problem**

Which smooth positive functions on the sphere occur as the reciprocal centro-affine curvature of a smooth convex body with positive curvature?

**Main result**

The paper reduces existence to finding a zero of a continuous function of finitely many parameters, with a nonsingular normalizing matrix. The dimension and bounds on the prescribed function determine how many samples suffice. At a qualifying zero, an iteration reconstructs the body at a geometric rate. The criterion requires no symmetry.

### Uniqueness in the chord Minkowski problem

[Read PDF](papers/chord-minkowski-uniqueness.pdf) · 30 pages · Problem 18

**Problem**

Does the measure obtained by varying the integral of the $q$th powers of chord lengths determine a convex body up to translation?

**Main result**

For every $n\ge 2$ and $q>n+1+\beta_*$, where $2<\beta_*<3$, three centered boxes share one chord measure. No two are homothetic, and the third is incongruent to either of the first two. Earlier work already implies nonuniqueness in this range. The paper supplies the three boxes and leaves the exact transition open.

### The range of Gaussian surface area measures

[Read PDF](papers/gaussian-surface-area.pdf) · 85 pages · Problem 19

**Problem**

Which finite measures on the sphere, with their total mass prescribed, are Gaussian surface area measures of convex bodies containing the origin in their interiors?

**Main result**

For $n\ge 2$, write a nonzero measure as $m\nu$ with $\nu$ a probability measure. The paper characterizes membership by two conditions. The support of $\nu$ must lie in no closed hemisphere, and $m$ must be at most a threshold determined by $\nu$. An explicit series gives this threshold with error at most $5n\,2^{-j}$ at step $j\ge 2$. At equality, the paper gives no guarantee of a decision in finitely many steps.

## Sharp thresholds and inequalities

### Wills polynomials with roots in the right half-plane

[Read PDF](papers/wills-polynomial-stability.pdf) · 11 pages · Problem 16

**Problem**

The Wills polynomial of a convex body is the generating polynomial of its intrinsic volumes. In which dimensions do all its zeros lie in the open left half-plane for every convex body?

**Main result**

The sharp cutoff is dimension seven. The paper constructs a body in dimension eight with a zero of positive real part by taking the convex hull of the unit ball and a large three-dimensional ball. Products with cubes give counterexamples in every higher dimension.

### Integrability of surface area measures of convex sets asymptotic to a cone

[Read PDF](papers/asymptotic-cone-measure-growth.pdf) · 19 pages · Problem 17

**Problem**

Let $A(t)$ be the surface area whose outer normals lie more than angle $t$ inside the polar cone. For a convex set asymptotic to a pointed cone in dimension $n\ge 3$, must $\int_0^{\pi/2} A(t)^{1/(n-1)}\,dt$ be finite?

**Main result**

No. The paper determines the sharp threshold for $F(t)=tA(t)^{1/(n-1)}$. The integral of $F(t)^q$ against $dt/t$ is finite for every such set when $q\ge n-1$. A single example in each dimension gives divergence for every $0<q<n-1$, including the conjectured case $q=1$.

### The weighted Blaschke–Santaló inequality for homogeneous potentials of degree at most two

[Read PDF](papers/weighted-santalo-homogeneous-potentials.pdf) · 25 pages · Problem 27

**Problem**

For which even, strictly convex potentials of degree $1<p\le 2$, twice continuously differentiable away from the origin, does the weighted Blaschke–Santaló inequality hold for every even convex test function?

**Main result**

In dimensions at least two, the sharp constant is infinite when $1<p<2$, as follows from Milman's work. At degree two the paper computes the sharp constant without assuming positive curvature. The proposed inequality holds exactly for positive definite quadratic forms.

### The weighted Blaschke–Santaló inequality for homogeneous potentials of degree larger than two

[Read PDF](papers/weighted-santalo-above-two.pdf) · 36 pages · Problem 27

**Problem**

Which even, strictly convex potentials of degree $p>2$, twice continuously differentiable away from the origin, satisfy the weighted inequality? For a fixed planar norm ball, does any such degree work?

**Main result**

The inequality holds exactly when every minimum in a family of convex minimization problems on the sphere is at least one. Each problem has a unique minimizer. In the plane, a strictly convex norm ball with $C^2$ boundary admits some degree $p>2$ exactly when its inverse Gauss map is Hölder continuous with a positive exponent.

## Isoperimetric problems

### A counterexample to Jerison’s two hyperplane conjecture

[Read PDF](papers/jerison-two-hyperplane.pdf) · 25 pages · Problem 51

**Problem**

When a partition of least relative perimeter bisects an origin-symmetric convex body, must the two halves contain opposite caps, each occupying a fixed positive fraction of the body's volume?

**Main result**

For every fixed dimension $n\ge 4002$, the answer is negative even if the fraction may depend on $n$. The examples are convex hulls of a planar disk and a shrinking ball in its orthogonal complement. The largest fraction guaranteed on both sides tends to zero uniformly over all minimizing bisections.

### Convex hulls of isoperimetric regions of log-concave measures

[Read PDF](papers/isoperimetric-convex-hull.pdf) · 14 pages · Problem 52

**Problem**

For a strictly log-concave probability measure, can every perimeter minimizer of mass $0<\alpha<1/2$ be enclosed between two convex sets, with the inner mass bounded away from zero and the outer mass bounded away from one in terms of $\alpha$ alone?

**Main result**

The outer bound fails for every such $\alpha$ in every dimension $n\ge 2$. The paper constructs a smooth uniformly log-concave density whose unique minimizing region, up to null sets, forces every convex set containing it up to a null set to be the whole space. The inner bound alone remains open.

### The isoperimetric inequality for floating areas on the sphere

[Read PDF](papers/spherical-floating-area.pdf) · 24 pages · Problem 113

**Problem**

Among spherical convex bodies of fixed volume contained in an open hemisphere, which maximize the $L_p$ floating area, a boundary integral of a power of spherical curvature?

**Main result**

On every sphere of dimension at least two and every finite $p\ge 1$, geodesic balls are the only maximizers. For ordinary floating area ($p=1$), the paper also gives a stability estimate measuring how close a nearly optimal body must be to a ball.

## Sections of products and cubes

### Minimal sections of Cartesian powers of symmetric convex bodies

[Read PDF](papers/block-sections-cartesian-powers.pdf) · 46 pages · Problem 61

**Problem**

Let $K$ be an origin-symmetric convex body. Among sections of $K^m$ defined by one relation $a_1x_1+\cdots+a_mx_m=0$ with $\sum_i a_i^2=1$, which have least volume?

**Main result**

Every section has volume at least $\operatorname{vol}(K)^{m-1}$. Equality holds exactly when just one coefficient is nonzero, so the relation fixes one factor at the origin and leaves the others free. Taking $K$ to be an interval recovers the minimum central section theorem for the cube.

### Extremal hyperplane sections of the cube at prescribed distance

[Read PDF](papers/fixed-offset-cube-sections.pdf) · 490 pages · Problem 62

**Problem**

At a fixed positive distance from the center of a cube, which hyperplanes cut sections of smallest and largest volume? Can one always choose a normal whose nonzero coordinates have equal absolute value?

**Main result**

The paper classifies both extrema and all ties in every dimension $n\ge 2$. Equal absolute values always suffice for a minimum. For a unit cube at distance $1/6<t<1/2$, every maximizing normal has exactly two nonzero coordinates of unequal absolute value. Dimension four also has a range with three equal magnitudes and a smaller fourth.

### Minimum central slabs of the cube

[Read PDF](papers/minimum-centered-cube-slabs.pdf) · 161 pages · Problem 67

**Problem**

For a pair of parallel hyperplanes a prescribed distance apart and symmetric about the center of the unit cube, which orientation encloses the least volume of the cube?

**Main result**

In dimension $n\ge 4$, as the width increases from zero to the length of the main diagonal, the minimizing normal switches from an edge direction to a square-face diagonal, then to a three-dimensional face diagonal, and finally to a main diagonal. The paper determines all three transition widths and all ties.

### Maximal Gaussian hyperplane sections of the cube

[Read PDF](papers/gaussian-cube-sections.pdf) · 104 pages · Problem 68

**Problem**

For a cube centered at the origin, which central hyperplane sections have the largest standard Gaussian measure in their hyperplanes?

**Main result**

In each dimension $n\ge 3$ there is a single critical side length. Below it the maximizing normals are parallel to square-face diagonals. Above it they are parallel to main diagonals. Exactly these two families tie at the critical size, which decreases strictly as the dimension grows.

## Geometric tomography

### The dilation Gaussian Busemann–Petty problem in dimensions five and six

[Read PDF](papers/gaussian-busemann-petty.pdf) · 14 pages · Problem 234

**Problem**

Suppose every central hyperplane section of $rK$ has Gaussian measure at most that of the corresponding section of $rL$ for every $r>0$. For origin-symmetric convex bodies in dimensions five and six, must $K$ have Gaussian measure at most that of $L$?

**Main result**

The paper constructs counterexamples in both dimensions using bodies of revolution. Every sectional comparison holds at every common scale, yet $K$ has greater Gaussian measure. Together with Zvavitch's results, this settles the question in all dimensions $n\ge 2$, with affirmative answers exactly in dimensions two through four.

### Affine quermassintegrals of the cross-polytope

[Read PDF](papers/affine-quermassintegrals.pdf) · 16 pages · Problem 236

**Problem**

Is the normalized affine quermassintegral formed from $k$-dimensional projections of a convex body in $\mathbb{R}^n$ always at most $C\sqrt{n/k}$ for an absolute constant $C$?

**Main result**

No. For the cross-polytope, the convex hull of the signed coordinate vectors, the quantity is at least $\sqrt n/17$ whenever $1\le k\le \log n/(2\log 5)$. This disproves the proposed bound as $k$ grows. The paper also proves an upper bound of order $\sqrt n$ for every body and every projection dimension.

### Iterations of the intersection body operator

[Read PDF](papers/intersection-body-iterates.pdf) · 40 pages · Problem 240

**Problem**

The radial function of the intersection body $IK$ records the volumes of the central hyperplane sections of $K$. For every star body in dimension $n\ge 3$, do repeated applications of $I$ converge to the Euclidean ball in Banach–Mazur distance?

**Main result**

Yes. After suitable dilations, the even iterates converge uniformly in radial function to a centered ellipsoid $E$, and the odd iterates converge to $IE$. The convergence is exponential with a rate depending only on dimension. This holds even for nonconvex, asymmetric star bodies.
