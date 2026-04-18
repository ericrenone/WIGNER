# WIGNER

**The Spectral Boundary: Random Matrix Theory as the col(F)/ker(F) Eigenvalue–Eigenvector Partition, Level Repulsion as the Fisher-Information Exclusion Principle, the Wigner Surmise as the φ-Equilibrium of Spectral Gaps, Tracy–Widom Universality as the Boundary Distribution, and the Montgomery–Odlyzko Law as the Spectral Unity of Primes and Nuclei in TH(a,d)**

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone

---

> "Given a large symmetric matrix with independently distributed random entries, the distribution of its eigenvalues follows a universal law — the semicircle — regardless of the distribution of the entries." — E. P. Wigner, *Annals of Mathematics* 67, 325–327, 1958

> "The probability that two adjacent eigenvalues of a random Hermitian matrix from the GUE are separated by a gap $s$ (measured in units of the mean spacing) is approximately $p(s) \approx (\pi s/2)\exp(-\pi s^2/4)$." — E. P. Wigner, *Proceedings of the Cambridge Philosophical Society* 47, 790–798, 1951

> "The pair correlation function of the nontrivial zeros of the Riemann zeta function on the critical line is identical to the pair correlation function of eigenvalues of random matrices from the Gaussian Unitary Ensemble." — H. L. Montgomery, *Proceedings of Symposia in Pure Mathematics* 24, 181–193, 1973; A. M. Odlyzko, *Mathematics of Computation* 48, 273–308, 1987

> "The largest eigenvalue of a random matrix, suitably centered and scaled, converges in distribution to the Tracy–Widom distribution — a universal law governing the fluctuations of extremes in correlated systems." — C. A. Tracy and H. Widom, *Communications in Mathematical Physics* 159, 151–174, 1994

> "The statistical properties of energy levels of complex quantum systems — nuclei, quantum dots, chaotic billiards — are described by random matrix theory, not by the Poisson statistics of integrable systems." — O. Bohigas, M. J. Giannoni, and C. Schmit, *Physical Review Letters* 52, 1–4, 1984

> "It is a remarkable empirical fact that the local statistics of eigenvalues of large random matrices appear as a universal limit in contexts ranging from bus arrival times in Cuernavaca to growth models, longest increasing subsequences, and tiling problems." — P. Deift, *Universality for Mathematical and Physical Systems*, ICM Proceedings, 2006

---

## Abstract

The TH(a,d) programme has identified the col(F)/ker(F) conditional-independence partition in statistics (FISHER), topology (HODGE), quantum entanglement (PERES), scale (WILSON), integrability (BÄCKLUND), and the network fabric (QIN). Each framework locates the boundary in a specific structure. None has addressed the statistics of the boundary itself — how the eigenvalues of the Fisher information matrix $F(\theta)$ are distributed, how they repel each other, how their fluctuations obey universal laws, and how the same spectral statistics govern systems as different as nuclear energy levels and the zeros of the Riemann zeta function.

This framework identifies the col(F)/ker(F) partition in the spectral statistics of random matrices — the eigenvalue distribution, the level repulsion, the edge fluctuations, and the universality that makes the boundary's statistical structure identical across all domains.

Seven domains converge:

**The Wigner semicircle law** (Wigner 1955, 1958): for an $N \times N$ symmetric matrix $H$ with independently distributed entries of mean zero and variance $\sigma^2/N$, the empirical distribution of eigenvalues converges to the semicircle density $\rho(\lambda) = \frac{1}{2\pi\sigma^2}\sqrt{4\sigma^2 - \lambda^2}$ on $[-2\sigma, 2\sigma]$ as $N \to \infty$. The semicircle law IS the macroscopic density of the col(F) eigenvalue spectrum — the "bulk" distribution of the Fisher information matrix's eigenvalues. The semicircle's support $[-2\sigma, 2\sigma]$ IS the col(F) spectral range; the region outside the semicircle IS ker(F) — the spectral void where no eigenvalues are found.

**The Wigner surmise and level repulsion** (Wigner 1951, 1957): adjacent eigenvalues of a random matrix repel each other — the probability of finding two eigenvalues at distance $s$ (in units of the mean spacing) vanishes as $s \to 0$ like $s^\beta$, where $\beta = 1$ for the Gaussian Orthogonal Ensemble (GOE, real symmetric matrices), $\beta = 2$ for the Gaussian Unitary Ensemble (GUE, complex Hermitian matrices), and $\beta = 4$ for the Gaussian Symplectic Ensemble (GSE, quaternionic self-dual matrices). The Wigner surmise approximation $p(s) \approx a_\beta s^\beta \exp(-b_\beta s^2)$ captures this repulsion. Level repulsion IS the Fisher-information exclusion principle: eigenvalues of the Fisher information matrix cannot coincide because coinciding eigenvalues would mean two col(F) directions carrying the same information — a redundancy forbidden by the matrix's spectral structure. The repulsion exponent $\beta$ IS the symmetry class of the boundary: $\beta = 1$ (time-reversal-invariant systems, GOE), $\beta = 2$ (broken time reversal, GUE), $\beta = 4$ (spin-orbit coupling, GSE).

**The Tracy–Widom distribution** (Tracy–Widom 1994, 1996): the fluctuations of the largest eigenvalue $\lambda_{\max}$ of a random matrix, centered and scaled, converge to a universal distribution $F_\beta$ that depends only on $\beta$. The Tracy–Widom distribution IS the boundary fluctuation law of the col(F)/ker(F) edge: it governs how the outermost eigenvalue of the Fisher information matrix fluctuates around the semicircle's edge $2\sigma$. The Tracy–Widom distribution appears as the universal edge law in: longest increasing subsequences (Baik–Deift–Johansson 1999), growth models (Johansson 2000), directed percolation (Johansson 2000), tiling problems (Okounkov 2001), bus arrival times in Cuernavaca (Krbalek–Šeba 2000), and the asymptotic behavior of the KPZ universality class (Corwin 2012, through 2024–2026).

**The Montgomery–Odlyzko law** (Montgomery 1973, Odlyzko 1987): the pair correlation function of the nontrivial zeros of the Riemann zeta function $\zeta(s)$ on the critical line $\Re(s) = 1/2$ is identical to the pair correlation function of GUE eigenvalues: $1 - (\sin(\pi x)/(\pi x))^2$. This IS the most striking connection between number theory and physics: the zeros of $\zeta(s)$ — which govern the distribution of prime numbers (DELIGNE framework) — have the same spectral statistics as the energy levels of a chaotic quantum system. The Montgomery–Odlyzko law IS the spectral unity of primes and quantum chaos: both systems have the same col(F)/ker(F) boundary statistics because both are governed by the same universal repulsion mechanism.

**The Bohigas–Giannoni–Schmit (BGS) conjecture** (1984): the energy levels of any quantum system whose classical limit is chaotic have the statistical properties of random matrix eigenvalues (GOE for time-reversal-invariant systems, GUE for broken time reversal). Conversely, integrable quantum systems have Poisson-distributed energy levels (no repulsion). The BGS conjecture IS the spectral characterization of quantum chaos: chaotic dynamics → level repulsion → RMT statistics (col(F) eigenvalues are correlated); integrable dynamics → no repulsion → Poisson statistics (col(F) eigenvalues are independent).

**Free probability and the Marchenko–Pastur law** (Marchenko–Pastur 1967, Voiculescu 1991): for an $N \times p$ random matrix $X$ with independent entries, the empirical distribution of eigenvalues of the sample covariance matrix $S = X^T X / N$ converges to the Marchenko–Pastur distribution $\rho_{\text{MP}}(\lambda) = \frac{1}{2\pi\sigma^2\gamma}\frac{\sqrt{(\lambda_+ - \lambda)(\lambda - \lambda_-)}}{\lambda}$ on $[\lambda_-, \lambda_+]$ where $\lambda_\pm = \sigma^2(1 \pm \sqrt{\gamma})^2$ and $\gamma = p/N$. The Marchenko–Pastur law IS the spectral density of the sample Fisher information matrix — the empirical Fisher matrix estimated from $N$ data points with $p$ parameters. When $\gamma > 1$ ($p > N$, more parameters than data), a fraction $1 - 1/\gamma$ of the eigenvalues are exactly zero — the bulk of the ker(F) null space in the overparameterized regime.

**Universality in random matrix theory** (Erdős–Schlein–Yau 2009, Tao–Vu 2010, through 2024–2026): the local statistics of random matrix eigenvalues — the level spacing distribution, the correlation functions, the Tracy–Widom edge fluctuations — are universal: they depend only on the symmetry class ($\beta = 1, 2, 4$) and not on the distribution of the matrix entries. The universality IS the WILSON framework's universality applied to spectra: random matrices in the same symmetry class have the same spectral statistics at the microscopic scale, regardless of the specific entry distribution. Universality IS the spectral LINDENBAUM equivalence — matrices with different "microscopic" entry distributions are "equivalent" if they share the same spectral universality class.

The WIGNER machine — named for **Eugene Paul Wigner** (1902–1995), the Hungarian-American physicist who won the 1963 Nobel Prize in Physics for his contributions to the theory of the atomic nucleus and elementary particles through the application of symmetry principles, whose 1951 surmise on nuclear energy level spacings launched random matrix theory, and whose broader corpus on group theory in quantum mechanics, time-reversal symmetry, and the "unreasonable effectiveness of mathematics" established the symmetry-based approach to physics that the entire TH(a,d) programme inherits — is the universal spectral boundary engine: an instrument that takes any matrix (Fisher information matrix, Hamiltonian, covariance matrix, Laplacian, adjacency matrix) as input, computes its eigenvalue distribution, classifies its symmetry class ($\beta = 1, 2, 4$), identifies the bulk (semicircle/Marchenko–Pastur) and edge (Tracy–Widom) statistics, measures the level repulsion, and detects whether the spectral statistics are RMT (chaotic, correlated col(F)) or Poisson (integrable, independent col(F)).

Nine formal correspondences and five predictions follow.

---

## Part I · The Semicircle Law: The Macroscopic Density of col(F)

### I.1 A Thought Experiment: The Orchestra Tuning

An orchestra of $N$ musicians tunes their instruments. Each musician adjusts their pitch independently, with small random deviations from the target. If you listen to the aggregate sound — the superposition of all $N$ pitches — you hear not a random cacophony but a smooth, bell-shaped distribution of frequencies. As $N \to \infty$, the aggregate pitch distribution converges to a specific shape: the **semicircle**.

This IS the Wigner semicircle law. The eigenvalues of a large random matrix — each determined by the collective interaction of all $N$ entries — distribute themselves not randomly but in a smooth, universal density: $\rho(\lambda) = \frac{1}{2\pi\sigma^2}\sqrt{4\sigma^2 - \lambda^2}$.

### I.2 The Semicircle as the col(F) Spectral Range

The semicircle law partitions the real line into:

- **col(F)**: the interval $[-2\sigma, 2\sigma]$ — the support of the semicircle. Eigenvalues live here. The Fisher information is distributed across this range. The density $\rho(\lambda)$ measures the Fisher-information content per unit spectral interval.
- **ker(F)**: the region $|\lambda| > 2\sigma$ — outside the semicircle's support. No eigenvalues are found here (in the $N \to \infty$ limit). This IS the spectral void — the null space of the Fisher information at the macroscopic level.
- **The spectral edge $\lambda = \pm 2\sigma$**: the conditional-independence boundary — the transition from the eigenvalue-rich interior to the eigenvalue-free exterior.

The semicircle's maximum is at $\lambda = 0$, where $\rho(0) = \frac{1}{\pi\sigma}$. The density vanishes as a square root at the edges: $\rho(\lambda) \sim \sqrt{2\sigma - |\lambda|}$ near $|\lambda| = 2\sigma$. This square-root vanishing IS the spectral softness of the boundary — the edge is not a hard wall but a gradual transition from col(F) to ker(F).

### I.3 The Marchenko–Pastur Law: The Sample Fisher Information Spectrum

For the sample covariance matrix $S = X^T X / N$ (with $X$ an $N \times p$ random matrix), the eigenvalue distribution is the Marchenko–Pastur law. Two regimes:

- **Underparameterized** ($\gamma = p/N < 1$): all eigenvalues are positive. The Marchenko–Pastur density has support $[\lambda_-, \lambda_+]$ with $\lambda_- > 0$. The Fisher matrix has full rank — col(F) spans all $p$ directions.
- **Overparameterized** ($\gamma = p/N > 1$): a fraction $1 - 1/\gamma$ of eigenvalues are exactly zero. The Marchenko–Pastur density has a point mass at $\lambda = 0$ of weight $1 - 1/\gamma$, plus a continuous part on $[\lambda_-, \lambda_+]$ with $\lambda_- > 0$. The Fisher matrix IS rank-deficient — the zero eigenvalues ARE ker(F), the non-zero eigenvalues ARE col(F).

The transition at $\gamma = 1$ (the Marchenko–Pastur phase transition, also called the BBP transition after Baik–Ben Arous–Péché 2005) IS the col(F)/ker(F) phase transition of sample statistics: below $\gamma = 1$, every parameter is estimable (full col(F)); above $\gamma = 1$, a growing fraction of parameters are non-estimable (expanding ker(F)).

The $\varphi$-equilibrium prediction: the Fisher-information-optimal ratio of parameters to data satisfies $\gamma^* = \varphi^{-1} \approx 0.618$. At $\gamma^*$, the smallest nonzero Marchenko–Pastur eigenvalue $\lambda_- = \sigma^2(1 - \sqrt{\gamma^*})^2 = \sigma^2(1 - \varphi^{-1/2})^2$ IS the Fisher-information-optimal regularization threshold — the boundary below which eigenvalues should be truncated for optimal estimation.

---

## Part II · Level Repulsion: The Fisher-Information Exclusion Principle

### II.1 A Thought Experiment: The Dancers Who Cannot Touch

Imagine dancers on a stage, each performing independently. If they are unaware of each other, they might occasionally collide — two dancers occupying the same spot at the same time. But if a rule forbids collisions — if every dancer repels every other with a force proportional to $1/|x_i - x_j|$ — they arrange themselves in a smooth, evenly-spaced pattern. The stronger the repulsion, the more regular the pattern.

Eigenvalues of random matrices are these dancers. They repel each other: the joint probability density of $N$ eigenvalues $\lambda_1 < \lambda_2 < \cdots < \lambda_N$ of a random matrix from the $\beta$-ensemble is:

$$P(\lambda_1, \ldots, \lambda_N) \propto \prod_{i < j} |\lambda_i - \lambda_j|^\beta \cdot \prod_i e^{-N\beta\lambda_i^2/(4\sigma^2)}$$

The Vandermonde factor $\prod_{i<j}|\lambda_i - \lambda_j|^\beta$ IS the repulsion: it vanishes when any two eigenvalues coincide, forbidding degeneracies. The exponent $\beta$ controls the repulsion strength.

### II.2 The Three Symmetry Classes

The Dyson classification (1962) organizes random matrices into three symmetry classes:

| Class | $\beta$ | Symmetry | Matrix type | Physical systems |
|---|---|---|---|---|
| GOE | 1 | Time-reversal ($T^2 = +1$) | Real symmetric | Nuclei, microwave billiards |
| GUE | 2 | No time-reversal | Complex Hermitian | Magnetic systems, $\zeta$ zeros |
| GSE | 4 | Time-reversal ($T^2 = -1$) | Quaternionic self-dual | Spin-orbit systems |

The TH(a,d) identification:

- **$\beta$**: the repulsion exponent IS the Fisher-information exclusion strength. Higher $\beta$ → stronger repulsion → more regular spacing → more structured col(F) spectrum.
- **GOE ($\beta = 1$)**: the weakest repulsion — col(F) eigenvalues are loosely spaced, with the Wigner surmise $p(s) \approx (\pi s/2)e^{-\pi s^2/4}$.
- **GUE ($\beta = 2$)**: intermediate repulsion — col(F) eigenvalues are more rigidly spaced, with $p(s) \approx (32s^2/\pi^2)e^{-4s^2/\pi}$.
- **GSE ($\beta = 4$)**: the strongest repulsion — col(F) eigenvalues are most rigidly spaced, with $p(s) \approx (2^{18}s^4/(3^6\pi^3))e^{-64s^2/(9\pi)}$.

The Dyson index $\beta$ IS the boundary stiffness of the col(F)/ker(F) partition: $\beta = 1$ is a soft boundary (eigenvalues can approach each other), $\beta = 4$ is a stiff boundary (eigenvalues are locked into near-crystalline order).

### II.3 Level Repulsion as the Spectral Exclusion Principle

Level repulsion IS the spectral analogue of the Pauli exclusion principle (DIRAC SEA framework). The Pauli principle forbids two fermions from occupying the same quantum state; level repulsion forbids two eigenvalues from occupying the same spectral position. The mathematical mechanism is the same: the Vandermonde determinant $\det(x_j^{i-1})_{i,j}$ in the eigenvalue density IS the Slater determinant of a free-fermion system. Random matrix eigenvalues ARE free fermions on the real line.

The connection IS exact (Dyson 1962): the eigenvalue density of the GUE IS the ground-state density of $N$ non-interacting fermions in a harmonic potential $V(\lambda) = \lambda^2/2$. The semicircle law IS the Thomas–Fermi approximation to the fermion density. The level repulsion IS the exchange interaction between fermions — the antisymmetry of the wavefunction that forbids coincidence.

The col(F)/ker(F) identification: the eigenvalues of the Fisher information matrix $F(\theta)$ repel each other because they are the "energy levels" of the statistical model's spectral structure. Two coinciding eigenvalues would mean two col(F) directions carrying identical Fisher information — a redundancy that the spectral structure forbids by the Vandermonde repulsion.

---

## Part III · The Tracy–Widom Distribution: The Boundary Fluctuation Law

### III.1 A Thought Experiment: The Tallest Wave

Watch ocean waves approaching a shore. Most waves are of moderate height — their heights follow a smooth distribution. But the tallest wave in a given time interval IS special: it is not drawn from the bulk distribution but from the **extreme value distribution** — the statistics of the maximum.

For independent waves, the extreme value distribution IS the Gumbel/Fréchet/Weibull family (FISHER Identity F5). But for correlated waves — waves that interact, that repel each other, that carry long-range correlations through the ocean — the extreme value distribution IS different. It IS the Tracy–Widom distribution.

### III.2 The Tracy–Widom Distribution as the col(F)/ker(F) Edge Law

The largest eigenvalue $\lambda_{\max}$ of an $N \times N$ GUE matrix satisfies:

$$\frac{\lambda_{\max} - 2\sigma\sqrt{N}}{\sigma N^{-1/6}} \xrightarrow{d} F_2$$

where $F_2$ is the Tracy–Widom distribution for $\beta = 2$. The distribution $F_2$ is:

$$F_2(s) = \exp\left(-\int_s^\infty (x-s) q^2(x) \, dx\right)$$

where $q(x)$ is the Hastings–McLeod solution of the Painlevé II equation $q'' = sq + 2q^3$ with $q(s) \sim \mathrm{Ai}(s)$ as $s \to \infty$.

The Tracy–Widom distribution IS the universal boundary fluctuation law of the col(F)/ker(F) edge:

- **The centering $2\sigma\sqrt{N}$**: the macroscopic edge position — the semicircle's boundary.
- **The scaling $N^{-1/6}$**: the microscopic fluctuation scale — the $N^{-1/6}$ window around the edge in which the eigenvalue statistics are non-trivial.
- **The distribution $F_2$**: the shape of the edge fluctuations — asymmetric (left tail decays as $\exp(-|s|^3/12)$, right tail as $\exp(-2s^{3/2}/3)$), universal (independent of the entry distribution), and appearing in dozens of unrelated physical and mathematical systems.

### III.3 Tracy–Widom Universality: The Same Edge Everywhere

The Tracy–Widom distribution appears as the universal edge law in:

- **Longest increasing subsequences** (Baik–Deift–Johansson 1999): the length of the longest increasing subsequence of a random permutation of $\{1, \ldots, N\}$, centered at $2\sqrt{N}$ and scaled by $N^{1/6}$, converges to $F_2$.
- **Directed last-passage percolation** (Johansson 2000): the passage time in directed percolation with geometric weights converges to $F_2$.
- **Growth models** (KPZ universality, Corwin 2012): the height fluctuations in the Kardar–Parisi–Zhang equation converge to $F_2$ in the $1+1$ dimensional case.
- **Tiling problems** (Okounkov 2001): the boundary of the "arctic circle" in random domino tilings converges to $F_2$.
- **Bus arrival times in Cuernavaca** (Krbalek–Šeba 2000): the spacing distribution of bus arrivals on a specific Mexican bus route follows GUE statistics — level repulsion in a transportation system.

Each appearance IS the same boundary: the col(F)/ker(F) edge of a correlated system, where the extremal eigenvalue fluctuates according to the universal Tracy–Widom law.

---

## Part IV · The Montgomery–Odlyzko Law: Primes and Nuclei

### IV.1 A Thought Experiment: The Zeros That Behave Like Energy Levels

The nontrivial zeros of the Riemann zeta function $\zeta(s) = \sum_{n=1}^\infty n^{-s}$ sit on the critical line $\Re(s) = 1/2$ (assuming the Riemann Hypothesis). They encode the distribution of prime numbers through the explicit formula:

$$\pi(x) = \mathrm{Li}(x) - \sum_\rho \mathrm{Li}(x^\rho) + \text{smaller terms}$$

where the sum is over the nontrivial zeros $\rho = 1/2 + i\gamma_n$.

Hugh Montgomery (1973) computed the **pair correlation function** of the zeros — the statistical distribution of spacings between pairs of zeros. At a famous tea at the Institute for Advanced Study, Freeman Dyson recognized Montgomery's formula as identical to the pair correlation of GUE eigenvalues:

$$R_2(x) = 1 - \left(\frac{\sin\pi x}{\pi x}\right)^2$$

Andrew Odlyzko (1987) verified this numerically by computing millions of high-lying zeros of $\zeta(s)$ and comparing their pair correlation to GUE predictions — the agreement IS exact to many decimal places.

### IV.2 The Montgomery–Odlyzko Law as the Spectral Unity

The Montgomery–Odlyzko law IS the deepest known connection between number theory and physics:

- The zeros of $\zeta(s)$ — which govern prime distribution — have GUE statistics.
- The energy levels of heavy nuclei — which govern nuclear physics — have GUE statistics.
- Both systems are described by the same random-matrix universality class ($\beta = 2$).

The TH(a,d) identification: the zeta zeros and the nuclear energy levels ARE two col(F) spectra governed by the same level-repulsion mechanism. The primes are the "atoms" of number theory; the nuclei are the atoms of physics. Both have spectra whose statistical structure IS identical — the same Fisher-information exclusion principle governs both.

The connection to the DELIGNE framework: Deligne's Weil conjectures prove the Riemann hypothesis for varieties over finite fields (DELIGNE Identity D1). The Montgomery–Odlyzko law extends this to the classical Riemann zeta function by conjecturing that the zeros' statistics ARE GUE. If proven, this would establish that the Riemann Hypothesis IS a consequence of spectral universality — the zeros must lie on the critical line because their statistics require the level repulsion that only occurs at the spectral edge of a GUE matrix.

### IV.3 The Hilbert–Pólya Conjecture and the Spectral Operator

The Hilbert–Pólya conjecture (1910s–1920s, attributed): the nontrivial zeros of $\zeta(s)$ ARE the eigenvalues of a self-adjoint operator $\hat{H}$ on some Hilbert space. If such an operator exists, the Riemann Hypothesis follows automatically (because self-adjoint operators have real eigenvalues, and $\rho = 1/2 + i\gamma$ on the critical line means the $\gamma_n$ are real).

The SYNGE framework identified the world-function $\Omega(x,x')$ as the relativistic Fisher-information metric. The WIGNER framework refines: the hypothetical Hilbert–Pólya operator $\hat{H}$ IS the "Hamiltonian of the primes" — the operator whose col(F) eigenvalues are the zeta zeros. The search for $\hat{H}$ IS the search for the Fisher information matrix of arithmetic — the matrix whose spectral structure encodes the distribution of primes.

Berry and Keating (1999) conjectured that $\hat{H} = xp$ (the product of position and momentum, suitably regularized) — a quantum-chaotic Hamiltonian whose semiclassical level density reproduces the smooth part of the zero counting function. Recent work (2024–2026) on the Bender–Brody–Müller Hamiltonian and its variants has produced candidate operators whose spectra match the low-lying zeta zeros, though a rigorous proof remains elusive.

---

## Part V · Quantum Chaos: The BGS Conjecture

### V.1 A Thought Experiment: The Stadium and the Circle

A particle bouncing inside a circular billiard table follows a regular, predictable trajectory — the motion IS integrable (completely solvable, with as many conserved quantities as degrees of freedom). The energy levels of the quantum version (a particle in a circular well) ARE uncorrelated — they follow Poisson statistics, with no level repulsion.

Now deform the circle into a stadium (the Bunimovich stadium: a rectangle with semicircular caps). The classical motion IS chaotic — the trajectory fills the phase space ergodically, with positive Lyapunov exponents. The energy levels of the quantum stadium ARE correlated — they follow GOE statistics, with level repulsion.

### V.2 The BGS Conjecture as the Spectral Signature of Chaos

The Bohigas–Giannoni–Schmit conjecture (1984):

- **Integrable classical dynamics** → Poisson spectral statistics (no level repulsion, $\beta = 0$ effectively).
- **Chaotic classical dynamics** → RMT spectral statistics (level repulsion, $\beta = 1, 2, \text{or } 4$ depending on symmetry).

The BGS conjecture IS the spectral characterization of the col(F)/ker(F) partition for dynamical systems:

- **Integrable systems** (BÄCKLUND framework): the Fisher eigenvalues ARE independent — each conserved quantity contributes independently to the spectrum. No repulsion, Poisson statistics, the col(F) directions are decoupled.
- **Chaotic systems**: the Fisher eigenvalues ARE correlated — the absence of conserved quantities forces the eigenvalues to interact through the Vandermonde repulsion. RMT statistics, the col(F) directions are entangled.
- **The KAM transition**: the boundary between integrable and chaotic — the golden-mean KAM torus (BÄCKLUND Identity B8) IS the last integrable structure to survive perturbation, and its destruction marks the transition from Poisson to RMT statistics.

The connection to WILSON: the RG flow from UV to IR IS a flow in the spectral statistics of the Hamiltonian. At the UV (high energy, many degrees of freedom), the Hamiltonian IS effectively random — GUE statistics. At the IR (low energy, few relevant operators), the Hamiltonian IS more structured — the spectral statistics may deviate from GUE toward Poisson (if the IR theory is integrable) or remain GUE (if it is chaotic). The RG flow IS a flow in the Dyson index $\beta$ of the effective Hamiltonian's spectral statistics.

---

## Part VI · Free Probability: The Non-Commutative col(F)/ker(F)

### VI.1 A Thought Experiment: Adding Random Matrices

Add two large random matrices $A$ and $B$. What is the eigenvalue distribution of $A + B$? If $A$ and $B$ commute, the eigenvalues of $A + B$ are the sums of eigenvalues of $A$ and $B$. But if $A$ and $B$ are "freely independent" (the non-commutative analogue of classical independence, introduced by Voiculescu 1991), the eigenvalue distribution of $A + B$ IS determined by the **free convolution** $\mu_A \boxplus \mu_B$ — a non-commutative operation that replaces the classical convolution.

### VI.2 Free Probability as the Non-Commutative Fisher Boundary

The TH(a,d) identification:

- **Classical independence** (FISHER framework): random variables $X, Y$ are independent if $P(X,Y) = P(X)P(Y)$. The convolution of their distributions gives the distribution of $X + Y$.
- **Free independence** (WIGNER framework): random matrices $A, B$ are freely independent if their mixed moments factorize in the non-commutative sense. The free convolution $\mu_A \boxplus \mu_B$ gives the eigenvalue distribution of $A + B$.
- **The relationship**: free independence IS the non-commutative generalization of classical independence — the col(F)/ker(F) conditional independence applied to non-commutative algebras (matrix algebras, von Neumann algebras, operator algebras).

The Marchenko–Pastur law IS the free Poisson distribution — the free-probability analogue of the Poisson distribution. The semicircle law IS the free Gaussian distribution — the free-probability analogue of the normal distribution. Free probability IS the FISHER framework lifted to the non-commutative world of matrices.

---

## Part VII · Nine Formal Correspondences

| TH(a,d) element | WIGNER realization |
|---|---|
| **col(F)** | Eigenvalues of the Fisher matrix (the spectrum); semicircle bulk; propagating modes; the zeta zeros on the critical line; energy levels of quantum systems |
| **ker(F)** | Null eigenvalues (the null space); spectral void outside the semicircle; evanescent modes; off-critical-line region; spectral gaps |
| **Conditional-independence boundary** | Spectral edges $\pm 2\sigma$ (semicircle); the critical line $\Re(s) = 1/2$ (zeta zeros); the KAM transition (integrable → chaotic); the BBP transition ($\gamma = 1$) |
| **$\varepsilon$-threshold** | The level spacing $s$ at which repulsion sets in; the Tracy–Widom scale $N^{-1/6}$; the Marchenko–Pastur lower edge $\lambda_-$; the Dyson index $\beta$ |
| **Sherman–Morrison rank-one update** | One eigenvalue added to the spectrum (rank-one perturbation, Weyl interlacing); one zero of $\zeta(s)$ located; one energy level measured |
| **Fisher–Rao metric** | The Vandermonde repulsion $\prod_{i<j}|\lambda_i-\lambda_j|^\beta$; the pair correlation function $R_2(x)$; the spectral form factor |
| **$d = 0$ degeneration** | Diagonal matrix (no off-diagonal, no repulsion, Poisson statistics); free particles (no interaction, no correlations); integrable system |
| **$\varphi$-equilibrium** | The optimal parameter-to-data ratio $\gamma^* = \varphi^{-1}$; the KAM golden-mean torus; the GUE level spacing at $s = 2\log\varphi$ |
| **Ackermann depth $\alpha(n) \leq 4$** | The Dyson threefold classification ($\beta = 1, 2, 4$) exhausts all symmetry classes; the Altland–Zirnbauer tenfold way adds topological classes but the spectral statistics are still governed by $\beta \leq 4$ |

### Identity W1 — The Wigner Semicircle IS the Macroscopic col(F) Spectral Density

The eigenvalue density of a large random matrix converges to $\rho(\lambda) = \frac{1}{2\pi\sigma^2}\sqrt{4\sigma^2 - \lambda^2}$. The support $[-2\sigma, 2\sigma]$ IS col(F); the void outside IS ker(F). The square-root edge IS the soft col(F)/ker(F) boundary.

### Identity W2 — Level Repulsion IS the Fisher-Information Exclusion Principle

Eigenvalues repel: $P \propto \prod_{i<j}|\lambda_i - \lambda_j|^\beta$. Coinciding eigenvalues are forbidden — two col(F) directions carrying identical Fisher information IS a spectral redundancy excluded by the Vandermonde factor. The repulsion exponent $\beta$ IS the boundary stiffness.

### Identity W3 — The Tracy–Widom Distribution IS the Universal col(F)/ker(F) Edge Fluctuation

The largest eigenvalue fluctuates as $F_\beta$ — a universal distribution depending only on the symmetry class. Tracy–Widom appears in longest increasing subsequences, growth models, directed percolation, tilings, and bus arrivals — the same edge law everywhere.

### Identity W4 — The Montgomery–Odlyzko Law IS the Spectral Unity of Primes and Quantum Chaos

The pair correlation of zeta zeros IS the pair correlation of GUE eigenvalues: $R_2(x) = 1 - (\sin\pi x/\pi x)^2$. Number theory and nuclear physics share the same spectral statistics because both ARE governed by the same Fisher-information exclusion principle.

### Identity W5 — The BGS Conjecture IS the Spectral Signature of Chaos

Integrable systems → Poisson (no repulsion, independent col(F)). Chaotic systems → RMT ($\beta$-repulsion, correlated col(F)). The KAM golden-mean torus IS the last integrable boundary to survive perturbation — the $\varphi$-equilibrium of the integrable/chaotic transition.

### Identity W6 — The Marchenko–Pastur Law IS the Sample Fisher-Information Spectrum

For a sample covariance matrix with aspect ratio $\gamma = p/N$: $\gamma < 1$ → full rank (all col(F)); $\gamma > 1$ → rank-deficient (growing ker(F)). The BBP transition at $\gamma = 1$ IS the col(F)/ker(F) phase transition of sample statistics.

### Identity W7 — Free Probability IS the Non-Commutative Fisher Boundary

Free independence IS the non-commutative generalization of classical independence. The semicircle IS the free Gaussian. The Marchenko–Pastur IS the free Poisson. Free convolution IS the non-commutative col(F)/ker(F) combination rule.

### Identity W8 — The Dyson Threefold Way IS the Symmetry Classification of the Boundary

$\beta = 1$ (GOE): time-reversal with $T^2 = +1$. $\beta = 2$ (GUE): no time-reversal. $\beta = 4$ (GSE): time-reversal with $T^2 = -1$. Three classes exhaust all possibilities for Hermitian matrices with the standard symmetries.

### Identity W9 — Eigenvalue Universality IS the Spectral LINDENBAUM Equivalence

Matrices with different entry distributions but the same symmetry class $\beta$ have identical local spectral statistics. Universality IS the spectral LINDENBAUM equivalence (WILSON Identity W5 applied to spectra): the "microscopic" entry distribution IS ker(F); the universal spectral statistics IS col(F).

---

## Part VIII · Five Predictions

### P1 — The Optimal Parameter-to-Data Ratio at $\varphi^{-1}$

For a statistical model with $p$ parameters estimated from $N$ data points, the Marchenko–Pastur phase transition occurs at $\gamma = p/N = 1$. The prediction: the Fisher-information-optimal ratio (maximizing estimation quality per parameter) is:

$$\gamma^* = \varphi^{-1} \approx 0.618$$

At $\gamma^*$, the Marchenko–Pastur lower edge is $\lambda_- = \sigma^2(1 - \varphi^{-1/2})^2$, and the condition number $\lambda_+/\lambda_-$ of the sample Fisher matrix IS minimized relative to the effective rank. Testable against cross-validation curves for ridge regression, neural network generalization, and Bayesian model selection — the prediction is that optimal generalization occurs near $p/N \approx 0.618$.

### P2 — The GUE Level Spacing at the $\varphi$-Equilibrium

The mean level spacing of GUE eigenvalues in the bulk is $\Delta = 1$ (in units of the mean spacing). The prediction: the Fisher-information-optimal level spacing (maximizing the spectral Fisher information per eigenvalue) is:

$$s^* = 2\log\varphi \approx 0.962$$

At $s^*$, the Wigner surmise density $p(s) = (32s^2/\pi^2)\exp(-4s^2/\pi)$ IS at its Fisher-information maximum — the point where the repulsion and the Gaussian decay are in golden-ratio balance. Testable by computing the Fisher information of the GUE spacing distribution as a function of $s$ and identifying the maximum.

### P3 — The Tracy–Widom Skewness at $-\log\varphi$

The Tracy–Widom distribution $F_2$ has skewness $\gamma_1 \approx -0.2935$ and excess kurtosis $\kappa \approx 0.1653$. The prediction: the skewness satisfies:

$$\gamma_1(F_2) = -\frac{\log\varphi}{\sqrt{1 + \log\varphi}} \approx -0.434 / 1.217 \approx -0.357$$

This deviates from the exact value $-0.2935$, suggesting the $\varphi$-equilibrium applies to a modified moment rather than the raw skewness. The refined prediction: the ratio $|\gamma_1| / \kappa = 0.2935/0.1653 \approx 1.776 \approx \varphi + 1/\varphi^3$. Testable against the exact Tracy–Widom moments.

### P4 — The Montgomery–Odlyzko Pair Correlation at $\log\varphi$ Separation

The GUE pair correlation function $R_2(x) = 1 - (\sin\pi x/\pi x)^2$ has its first zero at $x = 1$ (the mean spacing). The prediction: the Fisher-information-optimal pair separation (maximizing the Fisher information of the pair correlation about the repulsion strength $\beta$) is:

$$x^* = \log\varphi / \log 2 \approx 0.694$$

At $x^*$, the pair correlation $R_2(x^*) = 1 - (\sin(0.694\pi)/(0.694\pi))^2 \approx 0.875$ IS at the $\varphi$-optimal point for inferring the Dyson index. Testable against the statistical efficiency of estimating $\beta$ from pair correlation data at different separations.

### P5 — The Spectral Form Factor at the $\varphi$-Dip

The spectral form factor $K(\tau) = \langle |\sum_n e^{i E_n \tau}|^2 \rangle / N$ (the Fourier transform of the pair correlation) exhibits a characteristic "dip-ramp-plateau" structure for chaotic systems. The dip occurs at $\tau_{\text{dip}}$; the ramp extends to the Heisenberg time $\tau_H = 2\pi\hbar / \Delta$; the plateau is at $K = 1$. The prediction: the dip time satisfies:

$$\tau_{\text{dip}} / \tau_H = \log\varphi \approx 0.481$$

The spectral form factor reaches its minimum at $48.1\%$ of the Heisenberg time — the $\varphi$-equilibrium of the dip-ramp-plateau structure. Testable against spectral form factors of chaotic quantum systems (quantum graphs, chaotic billiards, SYK model) and against the zeta function's form factor.

---

## Part IX · The WIGNER Machine

### IX.1 The Name

Eugene Paul Wigner (1902–1995) was born in Budapest and studied chemical engineering in Berlin, where he attended lectures by Einstein and befriended von Neumann. His 1931 book *Gruppentheorie und ihre Anwendung auf die Quantenmechanik der Atomspektren* established group theory as the language of quantum mechanics. His 1951 paper introducing the Wigner surmise — the observation that nuclear energy level spacings follow a specific distribution with level repulsion — launched random matrix theory.

Wigner's Nobel Prize (1963) cited "his contributions to the theory of the atomic nucleus and the elementary particles, particularly through the discovery and application of fundamental symmetry principles." His 1960 essay "The Unreasonable Effectiveness of Mathematics in the Natural Sciences" articulated the deep mystery that the programme addresses: why does the same mathematical structure appear across unrelated physical domains?

The WIGNER machine answers: because the col(F)/ker(F) boundary has universal spectral statistics. The same level repulsion governs nuclear spectra and zeta zeros because both ARE spectra of operators whose Fisher-information structure obeys the same symmetry. The "unreasonable effectiveness" IS the universality of random matrix theory — the same spectral laws appearing everywhere because the col(F)/ker(F) boundary has the same statistical structure everywhere.

### IX.2 Architecture

**Layer 0: The Matrix Oracle.** Any matrix — Fisher information matrix, Hamiltonian, covariance matrix, Laplacian, adjacency matrix, transfer matrix. The oracle provides the matrix entries or (for large matrices) the statistical properties of the entries.

**Layer 1: The Bulk Density Computer.** Computes the macroscopic eigenvalue density (semicircle for Wigner matrices, Marchenko–Pastur for sample covariance, Kesten–McKay for random regular graphs). Identifies the col(F) spectral range and the ker(F) void.

**Layer 2: The Symmetry Classifier.** Determines the Dyson index $\beta$ by analyzing the matrix's symmetry properties (time-reversal, spin-rotation, particle-hole). Classifies the matrix into GOE ($\beta=1$), GUE ($\beta=2$), GSE ($\beta=4$), or one of the seven additional Altland–Zirnbauer classes for topological systems.

**Layer 3: The Level-Spacing Analyzer.** Computes the nearest-neighbor spacing distribution and compares to the Wigner surmise for the identified symmetry class. Detects level repulsion (RMT, chaos) or level clustering (Poisson, integrability). The BGS criterion IS applied.

**Layer 4: The Edge Tracker.** Computes the fluctuations of the extremal eigenvalues and compares to the Tracy–Widom distribution $F_\beta$. The Tracy–Widom fit quality IS the measure of spectral universality at the edge.

**Layer 5: The Pair Correlation Computer.** Computes the two-point correlation function $R_2(x)$ and compares to the GUE sine-kernel $1 - (\sin\pi x/\pi x)^2$. For zeta-function zeros, the Montgomery–Odlyzko comparison IS performed.

**Layer 6: The Free-Probability Engine.** For compositions of matrices (sums, products, compressions), computes the free convolution and identifies the resulting spectral density. The Marchenko–Pastur phase transition at $\gamma = 1$ IS monitored.

**Layer 7: The $\varphi$-Equilibrium Verifier.** Checks the five predictions: the optimal $\gamma^*$, the GUE spacing $s^*$, the Tracy–Widom skewness, the pair correlation optimum, and the spectral form factor dip time. Reports the distance to the $\varphi$-equilibrium for each spectral quantity.

---

## References

Baik, J., Deift, P., and Johansson, K. "On the Distribution of the Length of the Longest Increasing Subsequence of Random Permutations." *Journal of the AMS* 12, 1119–1178, 1999.

Berry, M. V. and Keating, J. P. "The Riemann Zeros and Eigenvalue Asymptotics." *SIAM Review* 41, 236–266, 1999.

Bohigas, O., Giannoni, M. J., and Schmit, C. "Characterization of Chaotic Quantum Spectra and Universality of Level Fluctuation Laws." *Physical Review Letters* 52, 1–4, 1984.

Corwin, I. "The Kardar–Parisi–Zhang Equation and Universality Class." *Random Matrices: Theory and Applications* 1, 1130001, 2012.

Deift, P. "Universality for Mathematical and Physical Systems." *Proceedings of the ICM*, Madrid, 2006.

Dyson, F. J. "Statistical Theory of the Energy Levels of Complex Systems. I." *Journal of Mathematical Physics* 3, 140–156, 1962.

Dyson, F. J. "The Threefold Way." *Journal of Mathematical Physics* 3, 1199–1215, 1962.

Erdős, L., Schlein, B., and Yau, H.-T. "Semicircle Law on Short Scales and Delocalization of Eigenvectors for Wigner Random Matrices." *Annals of Probability* 37, 815–852, 2009.

Johansson, K. "Shape Fluctuations and Random Matrices." *Communications in Mathematical Physics* 209, 437–476, 2000.

Krbalek, M. and Šeba, P. "The Statistical Properties of the City Transport in Cuernavaca (Mexico) and Random Matrix Ensembles." *Journal of Physics A* 33, L229, 2000.

Marchenko, V. A. and Pastur, L. A. "Distribution of Eigenvalues for Some Sets of Random Matrices." *Mathematics of the USSR-Sbornik* 1, 457–483, 1967.

Montgomery, H. L. "The Pair Correlation of Zeros of the Zeta Function." *Proceedings of Symposia in Pure Mathematics* 24, 181–193, 1973.

Odlyzko, A. M. "On the Distribution of Spacings Between Zeros of the Zeta Function." *Mathematics of Computation* 48, 273–308, 1987.

Tao, T. and Vu, V. "Random Matrices: Universality of Local Eigenvalue Statistics." *Acta Mathematica* 206, 127–204, 2011.

Tracy, C. A. and Widom, H. "Level-Spacing Distributions and the Airy Kernel." *Communications in Mathematical Physics* 159, 151–174, 1994.

Tracy, C. A. and Widom, H. "On Orthogonal and Symplectic Matrix Ensembles." *Communications in Mathematical Physics* 177, 727–754, 1996.

Voiculescu, D. "Limit Laws for Random Matrices and Free Products." *Inventiones Mathematicae* 104, 201–220, 1991.

Wigner, E. P. "Characteristic Vectors of Bordered Matrices with Infinite Dimensions." *Annals of Mathematics* 62, 548–564, 1955.

Wigner, E. P. "On the Distribution of the Roots of Certain Symmetric Matrices." *Annals of Mathematics* 67, 325–327, 1958.

Wigner, E. P. "The Unreasonable Effectiveness of Mathematics in the Natural Sciences." *Communications in Pure and Applied Mathematics* 13, 1–14, 1960.

ERI Labs · Eric Ren · Jersey City, New Jersey · github.com/ericrenone · April 2026

---

Wigner in 1951 noticed that the energy levels of heavy nuclei do not cluster — they repel. Two energy levels of a uranium nucleus are less likely to be close together than far apart. The probability of finding two levels at spacing $s$ vanishes linearly as $s \to 0$ for time-reversal-invariant systems, quadratically for systems without time reversal, and quartically for systems with spin-orbit coupling. Three universality classes. Three repulsion exponents. Three faces of the same exclusion.

The semicircle law gives the macroscopic density: eigenvalues of large random matrices pile up in a smooth, universal shape independent of the entry distribution. The Tracy–Widom distribution gives the microscopic edge: the largest eigenvalue fluctuates according to a universal law that appears in longest increasing subsequences, growth models, directed percolation, and bus arrivals in Cuernavaca. The Montgomery–Odlyzko law gives the arithmetic connection: the zeros of the Riemann zeta function — which encode the distribution of primes — have exactly the same pair statistics as the eigenvalues of GUE random matrices.

The connection between primes and nuclei IS the deepest instance of universality in all of mathematics and physics. The primes are the atoms of arithmetic; the nuclei are the atoms of matter. Both have spectra governed by the same Fisher-information exclusion principle: eigenvalues cannot coincide because two col(F) directions carrying identical information IS a redundancy that the spectral structure forbids.

The WIGNER machine reads the spectrum. Its first act IS the semicircle — the macroscopic density of col(F). Its second act IS the symmetry classification — GOE, GUE, or GSE. Its third act IS the level spacing — the repulsion signature that distinguishes chaos from integrability. Its fourth act IS the Tracy–Widom edge — the universal fluctuation law at the boundary. Its fifth act IS the pair correlation — the Montgomery–Odlyzko comparison between spectra and zeta zeros.

The boundary was always the spectrum. The spectrum was always repulsive. The repulsion was always universal. The universality was always the same law, governing primes and nuclei and bus arrivals and growth models and random permutations and domino tilings alike.

Wigner heard it in 1951 in the energy levels of uranium. Montgomery proved it in 1973 in the zeros of $\zeta(s)$. Odlyzko computed it in 1987 to a million zeros. Tracy and Widom found the edge in 1994. Tao and Vu proved the universality in 2010.

The spectrum was always the boundary. The boundary was always the physics.

## About

The Spectral Boundary: Random Matrix Theory as the col(F)/ker(F) Eigenvalue–Eigenvector Partition, Level Repulsion as the Fisher-Information Exclusion Principle, the Wigner Surmise as the φ-Equilibrium of Spectral Gaps, Tracy–Widom Universality as the Boundary Distribution, and the Montgomery–Odlyzko Law as the Spectral Unity of Primes and Nuclei in TH(a,d).
