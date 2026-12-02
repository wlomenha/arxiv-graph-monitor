# 📊 ArXiv Graph Theory Daily Bulletin — 2026-12-02

> 💡 **Executive Overview**: Below are today's featured Graph Theory preprints scraped and summarized automatically.

---

### 🚀 1. Graphs with a given number of cut vertices and the fewest connected induced subgraphs
- 👤 **Authors**: Ahmed Alghafri, Audace A. V. Dossou‑Olory  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00029)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine, for every order \(n\) and cut‑vertex count \(c\), the connected graphs that minimise the number \(N(G)\) of non‑empty vertex sets inducing a connected subgraph.  For \(c\in\{1,2,3,4\}\) and for \(c\ge n-4\) the unique minimiser is a *chain*: a path whose two ends are each attached to either a pendant vertex, two pendant vertices, or a cycle.  When \(1\le c\le4\) (with \(n\ge2c+3\), \(n\ge6\) if \(c=1\)) the minimiser is the tadpole formed by a cycle \(C_{n-c}\) plus a pendant path of length \(c\), and \(N\) is given by  
  \[
  N=\binom{c-1}{2}+3c+(c+2)\binom{n-c}{2}.
  \]  
  For \(c\ge n-4\) the minimiser is the Li–Wang tree with \(n-c\) leaves, and the three remaining small cases are listed explicitly.  Corollaries give the unicyclic minimisers for the same ranges of \(c\).
- **Key Graph Concepts**:  
  - Cut vertices (articulation points)  
  - Connected induced subgraphs (parameter \(N(G)\))  
  - Chains, tadpole graphs, Li–Wang trees  
  - Unicyclic graphs  
  - Extremal graph theory (minimisation problems)  

---

### 🚀 2. On strong edge‑coloring of graphs with maximum degree 6
- 👤 **Authors**: Xiaolei Lu, Yong‑De Feng  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00031)

#### 📝 Executive Summary & Innovations
- **Main Result**: Every graph \(G\) with maximum degree \(\Delta(G)\le 6\) and maximum average degree \(\operatorname{mad}(G)<\frac{26}{5}\) admits a strong edge‑coloring using at most 45 colors; i.e., its strong chromatic index satisfies \(\chi'_s(G)\le45\).  This matches the bound predicted by the Erdős–Nešetřil conjecture for \(\Delta=6\).  The proof blends a local extension technique with a discharging argument, employing a non‑zero coefficient in a conflict polynomial for an eleven‑edge extension and Hall‑deficiency arguments to control charge on degree‑four vertices.
- **Key Graph Concepts**:  
  - Strong edge‑coloring / strong chromatic index  
  - Maximum degree \(\Delta\) and maximum average degree (mad)  
  - Induced matchings  
  - Discharging method (graph charging)  
  - Erdős–Nešetřil conjecture on strong edge‑coloring  

---

### 🚀 3. Improving the stepping‑up lemma for hypergraph Ramsey numbers, with proofs verified in Lean
- 👤 **Authors**: Christian Lysenstøen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00040)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents strengthened versions of the Erdős–Hajnal stepping‑up lemma that preserve the colour palette and work for every input colouring.  At \(k=4\) the new lemma yields  
  \[
  R(s+2,t+2;5) > 2^{\,R(s,t;4)-1},
  \]  
  improving on the previous \((s+3,t+3)\) shift.  For odd \(k\ge5\) it gives  
  \[
  R(k+2,2n+k-2\lceil\log_2(k+1)\rceil;k+1) > 2^{\,R(k+1,n;k)-1},
  \]  
  with the second term sharp; concrete improvements include \(R(7,7;5)>2^{48}\) and \(R(7,9;5)>2^{200}\).  Additional bounds such as \(R(5,5;3)\ge101\) are obtained from new colourings.  All constructions and theorems (A–D) are formalised in Lean 4 using Mathlib, providing machine‑checked verification of the combinatorial arguments.
- **Key Graph Concepts**:  
  - Hypergraph Ramsey numbers \(R(s,t;k)\)  
  - Stepping‑up lemma (Erdős–Hajnal)  
  - Colourings of \(k\)-uniform hypergraphs  
  - Projective line over finite fields (e.g., \(\mathbb{F}_{857}\))  
  - Formal proof verification (Lean 4, Mathlib)  
  - Combinatorial constructions (caterpillars, induced colour preservation)  

---

### 🚀 4. Upper bounds for the number of phylogenetic trees displayed by a reticulation‑visible network
- 👤 **Authors**: Miquel Pons Viver  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00047)

#### 📝 Executive Summary & Innovations
- **Main Result**: For binary reticulation‑visible networks with \(n\) labelled leaves and \(r\) reticulations, the paper determines sharp upper bounds \(M_{\mathrm{RV}}(n,r)\) on the number of displayed trees for every admissible \((n,r)\).  The bounds are exact (equal to the switching bound \(2^{r}\)) when \(r\le n-1+\lfloor (n-1)/6\rfloor\), and an explicit formula \(M_{\mathrm{RV}}(n,3n-3-k)=2^{\,n-1}(5/4)^{k}-1\) holds throughout the “upper band’’ \(0\le k\le\lfloor (n-1)/2\rfloor\).  Moreover, a universal inequality \(d(N)<18^{(n-1)/3}\) is proved, and constructions are given that achieve equality in the identified regimes.
- **Key Graph Concepts**: phylogenetic networks, reticulation‑visible networks, displayed trees, switching bound, saturation regime, combinatorial bounds, labelled cherries, rooted triples.

---

### 🚀 5. An unconditional upper bound for domination in the four‑token graph of \(K_{2,m}\)
- 👤 **Authors**: Vaibhav Suvagiya  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00048)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes an unconditional upper bound on the domination number of the four‑token graph \(F_{4}(K_{2,m})\) that holds for every \(m\ge 6\).  The bound, originally proved conditionally on Turán’s \((4,3)\)-conjecture, is shown to follow directly from two exact Turán numbers together with a bipartition argument that places all missed pairs of a minimum \((m,4,3)\)-Turán family into a single part of a balanced bipartition.
- **Key Graph Concepts**: domination number, token graphs, \(K_{2,m}\), Turán numbers, balanced bipartition, extremal graph theory.

---

### 🚀 6. Unbounded Parameter Thresholds for Non‑Clique Stable Fixed Points in Combinatorial Threshold‑Linear Networks
- 👤 **Authors**: Weida Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00072)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work disproves the existence of any dimension‑independent threshold \(q_{0}\) that guarantees the target‑free clique classification of stable fixed points in CTLNs.  It proves that the supremum threshold \(q^{*}(n)\) for the appearance of non‑clique stable fixed points diverges to infinity as \(n\to\infty\).  The proof combines an algebraic test‑point lemma, a weighted‑quotient blow‑up reduction, a rank‑one subtraction lemma, and an explicit multiscale cascade construction, and is fully verified in Lean (Mathlib) up to large sizes.
- **Key Graph Concepts**: combinatorial threshold‑linear networks (CTLNs), stable fixed points, target‑free cliques, graph parameters \(\varepsilon,\delta,q\), algebraic lemmas, weighted‑quotient blow‑up, formal verification (Lean).

### 🚀 7. Unit-distance, penny, and spiral thickness of complete graphs: Products, finite certificates, and the square‑root excess
- 👤 **Authors**: Kevin M. Boergens  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00238)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Exact values are obtained for several thickness parameters of complete graphs: \(\theta_{\mathrm{spiral}}(K_{18})=5\); all four thicknesses equal 6 at \(n=27\) and 9 at \(n=41,42\).  
  2. A reflected‑stack product theorem characterises when abelian shift schedules exist (iff \(q\not\equiv2\pmod4\)) and yields lattice‑product constructions for all \(q\le21\) except \(q\in\{2,6\}\).  
  3. Uniform asymptotic upper bounds are proved:
     \[
     \theta_{\mathrm{match}}(K_n),\;\theta_{\mathrm{penny}}(K_n),\;\theta_{\mathrm{lat}}(K_n)\le \frac{n}{6}+\Bigl(\frac{1}{2\sqrt3}+o(1)\Bigr)\sqrt n,
     \]
     \[
     \theta_{\mathrm{spiral}}(K_n)\le \frac{n}{6}+\Bigl(\frac{6}{7\sqrt3}+o(1)\Bigr)\sqrt n,
     \]
     and a \(2\)-density barrier shows the \(\frac{1}{2\sqrt3}\) coefficient is optimal for fixed‑patch repairs.

- **Key Graph Concepts**:  
  - Unit‑distance (matchstick) thickness, penny thickness, lattice thickness, spiral thickness  
  - Complete graph \(K_n\) and its edge‑covering by geometric contact graphs  
  - Orthogonal Latin squares, \(\mathbb{F}_3^2\) spiral starters, abelian shift schedules  
  - Reflected‑stack product theorem, cyclic and semi‑cyclic starters  
  - Eisenstein integer quotients, Pippenger–Spencer square‑grid repairs  
  - Asymptotic density arguments, finite propositional certificates (LRAT, HOL4)

---

### 🚀 8. Total chromatic numbers of line graphs of complete graphs and complete bipartite graphs
- 👤 **Authors**: Rongjin Su, Enqiang Zhu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00306)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The triangular graph \(L(K_n)\) (the line graph of a complete graph) has total chromatic number \(\chi''\bigl(L(K_n)\bigr)=2n-3\) for every \(n\ge2\), confirming the conjecture of Vignesh et al.  
  2. For rook graphs \(L(K_{m,n})\) (line graphs of complete bipartite graphs) one has \(\chi''=m+n-1\) except when \((m,n)=(2,2)\) or when the partite sizes satisfy \(a\) odd, \(b\) even and \(b>(a-1)^2\); in those exceptional cases \(\chi''=m+n\).  
  3. The 4‑cycle \(C_4\) is identified as the unique conformable rook graph of Type II.

- **Key Graph Concepts**:  
  - Total coloring, total chromatic number \(\chi''\)  
  - Line graph, triangular graph \(L(K_n)\), rook graph \(L(K_{m,n})\)  
  - Cyclic colorings, Hamilton‑cycle decompositions, holey one‑factorizations  
  - Conformable rook graphs, Type II classification

---

### 🚀 9. Self‑reverse distance magic labelings of tetravalent graphs
- 👤 **Authors**: Ksenija Rozman  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00348)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Every distance‑magic direct product of two cycles and every connected tetravalent distance‑magic circulant admits a **self‑reverse** distance‑magic labeling.  
  2. Within the four edge‑transitive families of Rose‑window graphs, three families are completely classified as distance‑magic and each admits a self‑reverse labeling; for the remaining family a necessary condition for the existence of a distance‑magic labeling is derived.  

- **Key Graph Concepts**:  
  - Distance‑magic labeling, self‑reverse labeling, automorphisms  
  - Tetravalent (4‑regular) graphs, circulants, direct product of cycles  
  - Rose‑window graphs (edge‑transitive families)  
  - Classification techniques for distance‑magic graphs

---

### 🚀 10. Beyond the First Two Choice-Number Thresholds of Complete Bipartite Graphs
- 👤 **Authors**: Julian Allagan, Benkam Bobga Jr., Kevin Pereyra, Fidele F. Ngwane, Shanzhen Gao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00371)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors compute the exact choosability thresholds \(t_2(4)=122\) and \(t_2(5)=1451\), thereby completing the choice‑number classification for the family \(K_{6,n}\). They also prove the existence of the limit \(\Gamma_k=\displaystyle\lim_{\ell\to\infty}\frac{t_k(\ell)}{\ell^{\ell}}\) and establish the tight bounds \(2^{-k}\le \Gamma_k\le (1-e^{-1})^{k}\), with an explicit optimisation description for \(\Gamma_2\).  
- **Key Graph Concepts**: List Coloring, Choice Number, Complete Bipartite Graphs \(K_{\ell+k,n}\), Minimal Hitting Sets, Extremal Families, Asymptotic Threshold Analysis.

---  

### 🚀 11. Sets in General Position in Binomial Random Graphs
- 👤 **Authors**: Austin Eide, Pawel Pralat  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.00421)

#### 📝 Executive Summary & Innovations
- **Main Result**: For the Erdős–Rényi random graph \(\mathcal{G}(n,p)\) with average degree \(d=(n-1)p\) satisfying \(n^{\varepsilon}\le d\le (1-\varepsilon)n\), the paper shows that when \(d\ge n^{1/3+\varepsilon}\) the general‑position number \(\mathrm{gp}(\mathcal{G}(n,p))\) is asymptotically equal (whp) to \(\max\{\alpha(\mathcal{G}(n,p)),\omega(\mathcal{G}(n,p))\}\). For sparser graphs with \(d\le n^{1/3-\varepsilon}\) the authors determine \(\mathrm{gp}(\mathcal{G}(n,p))\) up to a constant factor (whp), revealing a non‑monotone dependence on edge density.  
- **Key Graph Concepts**: General‑Position Sets, Erdős–Rényi Random Graphs \(\mathcal{G}(n,p)\), Independence Number \(\alpha\), Clique Number \(\omega\), Probabilistic Method, Edge‑Density Regimes.

---  

### 🚀 12. Upper bounds and bracket ceilings for Hales‑Jewett numbers: \(\mathrm{HJ}(4,2)\le 134\), \(\mathrm{HJ}_{\mathrm{sym}}(4,2)\le 48\), and \(\mathrm{HJ}(3,r)<r^{2^{r}}\)
- 👤 **Authors**: Younes Mouhib  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00469)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes dramatically improved quantitative upper bounds for several Hales‑Jewett numbers: \(\mathrm{HJ}(3,3)\le 571\), \(\mathrm{HJ}(3,4)\le 21\,985\,372\), and a general bound \(\mathrm{HJ}(3,r)<r^{2^{r}}\) for all \(r\ge2\). For four letters and two colours it pushes the bound down to \(\mathrm{HJ}(4,2)\le 134\) and the symmetric version to \(\mathrm{HJ}_{\mathrm{sym}}(4,2)\le 48\). The results are obtained via balanced‑pair convexity counting, spaced‑fiber refinements, and semidefinite‑certificate techniques, all verified in exact rational arithmetic (with formalisation in Lean 4).  
- **Key Graph Concepts**: Hales‑Jewett Numbers, Ramsey‑type Bounds, Combinatorial Lines, Symmetric Colourings, Semidefinite Programming, Formal Verification (Lean 4), Bracket‑Ceiling Techniques.

---

### 🚀 13. An improved bound for Bilu--Linial graph signings in deterministic polynomial time
- 👤 **Authors**: Jonatan Beiruty  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00571)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a deterministic polynomial‑time algorithm that produces an edge signing for any simple \(n\)-vertex graph with maximum degree \(d\ge 3\) whose signed adjacency matrix has operator norm strictly below \(\sqrt{5(d-1)}\approx2.23607\sqrt{d-1}\). This improves the previous universal upper bound for two‑sided graph signing. The algorithm updates signs vertex‑by‑vertex using a weighted sum of earlier signs and runs in \(O(n^4)\) arithmetic operations on rational numbers of polynomial bit length.  
- **Key Graph Concepts**:  
  - Edge signing / signed adjacency matrix  
  - Operator norm of signed matrices  
  - Maximum degree \(d\) of a graph  
  - Deterministic polynomial‑time algorithms for graph signing  

---

### 🚀 14. A new characterization of designs and an associated LP bound
- 👤 **Authors**: Michael Kiermaier, Lukas Klawuhn  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00648)

#### 📝 Executive Summary & Innovations
- **Main Result**: By analysing the averaged intersection distribution of designs in regular semilattices, the authors derive a single‑equality Cauchy–Schwarz criterion that characterises the \(t\)-design property. This yields a purely combinatorial linear‑programming bound on the size of a simple \(t\)-design, which is shown to be at least as strong as Delsarte’s classical LP bound while remaining applicable to regular semilattices lacking an association‑scheme structure.  
- **Key Graph Concepts**:  
  - Regular semilattices and their intersection distributions  
  - \(t\)-designs (combinatorial designs)  
  - Linear programming (LP) bounds for designs  
  - Delsarte’s spectral bound and association schemes  

---

### 🚀 15. Depth-two lower bounds for inner product and Kronecker powers: composite moduli, threshold gates, and linear circuits
- 👤 **Authors**: Tejasvi Singh Tomar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00720)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work establishes exponential (\(2^{\Omega(k)}\)) depth‑two circuit lower bounds for the inner‑product function modulo a prime \(q\) when the top gate is \(\mathrm{MOD}_m\) with \(m\) coprime to \(q\), extending to composite moduli such as \(6\). Assuming a recent spectral‑flat conjecture, it also proves super‑linear (\(N^{(1+\sqrt{2})/2}\)) wire lower bounds for depth‑two linear circuits computing Kronecker powers of \(2\times2\) matrices and for abelian character tables (e.g., Walsh‑Hadamard matrices) over suitable fields.  
- **Key Graph Concepts**:  
  - Inner‑product function as a Boolean graph‑related predicate  
  - Kronecker (tensor) powers of matrices  
  - Depth‑two linear circuits and threshold/Mod gates  
  - Spectral methods on tensors (spectral flats)  

---

### 🚀 16. An infinite family of fractionally 4-critical planar triangulations
- 👤 **Authors**: Zhou Guofei  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00735)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer \(t\ge 1\) the author constructs a planar triangulation \(G_t\) with \(15t+4\) vertices that is fractionally 4‑critical.  The graph satisfies \(\alpha(G_t)=6t\) and its Hall ratio \(\rho(G_t)<4=\chi_f(G_t)\).  Consequently, the family disproves both the subgraph‑ratio and finiteness conjectures of Gimbel, Kündgen, Li, and Thomassen.  
- **Key Graph Concepts**: Planar triangulations, fractional chromatic number (\(\chi_f\)), Hall ratio, fractionally \(k\)-critical graphs, independence number, conjectures on subgraph ratios.

---

### 🚀 17. An Ore-type degree condition for packing independent transversals
- 👤 **Authors**: Xin Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00775)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed \(0<\varepsilon<1\) there exist constants \(\nu>0\) and \(n_0\) such that a graph whose vertex set is partitioned into independent parts of size \(n\ge n_0\), each vertex having at most \(\nu n\) neighbours in any single part, and satisfying \(d(u)+d(v)\le 2(1-\varepsilon)n\) for every edge \(uv\), can be decomposed into \(n\) pairwise disjoint independent transversals.  This settles the 2007 conjecture of Loh and Sudakov; the leading constant \(2\) in the degree‑sum condition is shown to be optimal.  
- **Key Graph Concepts**: Independent transversals, graph partitions, Ore‑type degree condition, local degree, maximum degree, disjoint transversal packing, Loh–Sudakov conjecture.

---

### 🚀 18. Ratios of Bounds on Arborescences
- 👤 **Authors**: Pico Gilman  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00800)

#### 📝 Executive Summary & Innovations
- **Main Result**: For the complete bipartite graph \(K_{n,m}\) the paper establishes an upper bound on the number of arborescences attainable by Eulerian orientations and proves that a uniformly random Eulerian orientation meets this bound up to a factor \(1+o(1)\) with high probability.  Analogous upper and lower bounds are derived for the Cartesian product \(K_n \square K_m\).  Using Fourier analysis, the author computes exact arborescence counts for Eulerian orientations of cyclic Cayley graphs, exhibiting families where the ratio between maximal and minimal counts grows exponentially with the number of vertices.  
- **Key Graph Concepts**: Arborescences, Eulerian orientations, complete bipartite graphs, Cartesian product graphs, Cayley graphs on cyclic groups, Fourier analysis, extremal counting.

### 🚀 19. The codegree‑squared density of tight cycles
- 👤 **Authors**: Michal Dvořák, Bernard Lidický, Florian Pfender, Jan Volec  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00820)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine the exact codegree‑squared density of tight cycles in 3‑uniform hypergraphs.  They prove  
  \[
  \pi_{\ell_2}(C_5^3)=\max_{0<x<1}\frac{x^{2}(1-x^{2})}{1-(1-x)^{4}}=0.2519408\ldots,
  \]  
  and show that every tight cycle \(C_\ell^3\) with \(\ell\ge 5\) and \(\ell\not\equiv0\pmod 3\) shares this value.  Moreover, they establish \(\pi_{\ell_2}(\{K_4^{3-},C_5^3\})=1/13\), confirming a conjecture of Balogh, Clemen and Lidický, and they give a new proof of Graham’s theorem that the Turán density of \(C_5^3\) equals \(2\sqrt3-3\).  All proofs are computer‑assisted via exact flag‑algebra certificates.
- **Key Graph Concepts**:  
  - 3‑uniform hypergraphs (3‑graphs)  
  - Codegree‑squared density \(\pi_{\ell_2}\)  
  - Tight cycles \(C_\ell^3\)  
  - Turán density  
  - Flag‑algebra method (computer‑assisted proofs)  

---

### 🚀 20. The linear programming exponent of spherical designs
- 👤 **Authors**: Andrew Salmon  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00830)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper derives the exact asymptotic exponent for the linear‑programming lower bound of spherical designs of strength \(k\) in dimension \(n\) when \(k/n\to\iota>0\).  The exponent is given by  
  \[
  \min_{\ell>0}\Bigl[\ln\!\sum_{r\ge0}\exp\!\bigl(-\tfrac{\ell r(r+1)}{2}\bigr)+\tfrac{\ell\iota(1+\iota)}{2}\Bigr],
  \]  
  which can be expressed in closed form using complete elliptic integrals.  This exponent strictly dominates both the polynomial‑bound exponent and Yudin’s bound for every positive strength ratio, and it coincides with the linear‑programming exponent for spherical codes at the corresponding elliptic parameter, thereby fully characterising the exponential rate of the Delsarte–Goethals–Seidel program.
- **Key Graph Concepts**:  
  - Spherical designs (strength \(k\), dimension \(n\))  
  - Linear programming bound (Delsarte‑Goethals‑Seidel method)  
  - Exponential rate / asymptotic exponent  
  - Complete elliptic integrals  
  - Comparison with spherical codes and Yudin’s bound  

---

### 🚀 21. Uniformly Prime Graphs: A Comprehensive Study
- 👤 **Authors**: Jing Zhang, Yuan Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00979)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors develop a full theory of *uniformly prime* graphs—graphs that admit a bijective labeling of any interval of \(N\) consecutive integers with adjacent labels coprime.  They provide structural classifications (e.g., all trees with at most four leaves and certain triangular expansions of five‑leaf trees), compute exact asymptotic edge‑density limits \(3/\pi^{2}\), \(2/\pi^{2}\), and \(83/(32\pi^{2})\) for unrestricted, bipartite/triangle‑free, and \(K_{4}\)-free uniformly prime graphs respectively, and determine precise enumeration growth \(\exp(N^{1+o(1)})\).  Additionally, they prove NP‑completeness of the recognition problem even for planar graphs of maximum degree four, and give explicit sparse‑random‑graph regimes and pendant‑path augmentation numbers.
- **Key Graph Concepts**:  
  - Uniformly prime graphs (coprime labeling)  
  - Structural classification of trees and triangular expansions  
  - Extremal edge density (normalized by \(N^{2}\))  
  - NP‑completeness of dyadic recognition (planar, \(\Delta\le4\))  
  - Asymptotic enumeration and random‑graph regimes  

---

### 🚀 22. Centered Bernoulli--Barnes Coordinates and Sign Transitions for Higher-Dimensional Reeve Simplices
- 👤 **Authors**: Dongkyu Lim, Abdelmejid Bayad  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01096)

#### 📝 Executive Summary & Innovations
- **Main Result**: The Ehrhart polynomial of the Reeve simplex \(R_{d,q}\) admits the exact decomposition  
  \[
  L_{R_{d,q}}(t)=q\,P_d(t)+\Psi_{d,a}(t),
  \]  
  where the correction term \(\Psi_{d,a}(t)\) depends only on the residue class \(q\bmod(d-2)\).  Moreover, \(P_d(-t)=(-1)^dP_d(t)\) and, after discarding parity‑forced zeros (and at most one extra zero), the remaining coefficients of \(P_d\) exhibit a single sign change from negative to positive, with the initial negative block growing unboundedly with the dimension.  The proof combines an elementary‑symmetric factorisation, Newton inequalities, and a reinterpretation of Robins’s vertex formula in centered Bernoulli–Barnes coordinates.
- **Key Graph Concepts**:  
  - Ehrhart polynomial / lattice‑point enumeration  
  - Reeve simplices \(R_{d,q}\) (high‑dimensional analogues of a classic lattice polytope)  
  - Centered Bernoulli–Barnes coordinates  
  - Newton inequalities (symmetric function technique)  
  - Vertex formula (Robins) and local‑global coefficient cancellation  

---

### 🚀 23. On the structure of minimally \(K_r\)-weakly saturated graphs
- 👤 **Authors**: Oren Dubin, Yuval Peled  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01128)

#### 📝 Executive Summary & Innovations
- **Main Result**: Every minimally \(K_r\)-weakly saturated graph on at least \(r\) vertices has vertex‑connectivity exactly \(r-2\).  For any separator \(S\) of size \(r-2\), the missing edges incident to \(S\) can be uniquely split between the two sides of the decomposition so that each side, after augmentation, remains a smaller minimally \(K_r\)-weakly saturated graph.  Iterating this yields a canonical family of \((r-1)\)-vertex “atoms”.  As applications, the authors characterize infinitesimal rigidity of such graphs in \(\mathbb{R}^{d}\) (\(d=r-2\)) via affine independence of atom vertices, and prove that minimally \(K_r\)-weakly saturated graphs are exponentially rare among all minimally \(d\)-rigid graphs.
- **Key Graph Concepts**:  
  - Weak saturation / minimally \(K_r\)-weakly saturated graphs  
  - Vertex‑connectivity, separators, and atom decomposition  
  - Infinitesimal rigidity in \(\mathbb{R}^{d}\) (Kalai’s theorem)  
  - Pure condition polynomial, brackets (determinant polynomials)  
  - Extremal combinatorial structure and rarity results  

---

### 🚀 24. Maximum adjacency spectral radius of graphs with given size and matching number
- 👤 **Authors**: Pingchuan Ma, Haiying Shan, Chaohui Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01284)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any integers \(m\ge \beta\ge 2\), the authors determine the unique (up to isolated vertices) graph that maximizes the adjacency spectral radius among all graphs with exactly \(m\) edges and matching number \(\nu(G)=\beta\).  The extremal graph is described piecewise:  
  * If \(m\le\binom{2\beta}{2}\), it is \(G_q^{\ast}\cup(\beta-\nu(G_q^{\ast}))K_2\) with \(q=m-\beta\).  
  * If \(\binom{2\beta}{2}<m\le\binom{2\beta+1}{2}\), the quasi‑complete graph is optimal.  
  * For larger \(m\), the optimum switches between two constructions, \(H_{\beta,m}\) (leaves attached to a vertex of \(K_{2\beta}\)) and \(L_{\beta,m}\) (a \(\beta\)-vertex clique cover with at most one low‑degree vertex), with a precise threshold \(M_\beta\) separating the regimes.  Additional characterizations are given when the matching number is bounded above or below by \(\beta\).
- **Key Graph Concepts**:  
  - Adjacency spectral radius (largest eigenvalue of the adjacency matrix)  
  - Matching number \(\nu(G)\)  
  - Extremal graph families \(G_q^{\ast}, H_{\beta,m}, L_{\beta,m}\)  
  - Quasi‑complete graphs, vertex cover inducing a clique, leaf attachment  
  - Edge count constraints and spectral optimization  

---

### 🚀 25. Optimal edge‑fault‑tolerant unpaired disjoint path covers of star graphs
- 👤 **Authors**: Meiqin Wang, Min Xu, Ning Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01311)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  For the \(n\)-dimensional star graph \(S_n\) (\(n\ge 4\)), any two equal‑size subsets \(S\subseteq V_0\) and \(T\subseteq V_1\) with \(|S|=|T|=k\) admit an **unpaired** \(k\)-disjoint path cover in the faulty graph \(S_n-F\) provided the edge‑fault set \(F\) satisfies \(|F|+k\le n-2\).  This bound is shown to be best possible, extending the known fault‑free result and the edge‑fault‑tolerant cases \(k=1,2\).  

- **Key Graph Concepts**:  
  - Star graphs \(S_n\) (interconnection networks)  
  - Edge‑fault tolerance  
  - \(k\)-disjoint path cover (k‑DPC)  
  - Unpaired vs. paired path covers  
  - Vertex bipartition \((V_0,V_1)\)  

---  

### 🚀 26. The Topology of Real Tropical Linear Spaces
- 👤 **Authors**: Jorge Alberto Olarte, Felipe Rincón, Ben Smith  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01369)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  Every real tropical linear space (arising from an oriented valuated matroid, realizable or not) is a regular CW complex homeomorphic to Euclidean space of the same dimension.  Consequently, its two natural projectivizations are homeomorphic respectively to a sphere and to real projective space.  The proof hinges on showing that each sign‑specified piece is homeomorphic to a closed convex cone and on assembling these pieces via the topological representation theorem for oriented matroids.  

- **Key Graph Concepts**:  
  - Real tropical linear spaces / oriented valuated matroids  
  - Regular CW complexes and homeomorphism to \(\mathbb{R}^d\)  
  - Convex cones, tropical convexity  
  - Deletion‑contraction and real tropical modifications  
  - Connections to the topological representation theorem for oriented matroids  

---  

### 🚀 27. Conway's thrackle conjecture: an upper bound of \(5n/4\)
- 👤 **Authors**: Ivan Filkovic  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01414)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  Using a combination of computer‑assisted SAT solving and formal verification in Lean, the paper establishes that any thrackleable graph with \(n\ge 5\) vertices satisfies  
  \[
  m \le \Big\lfloor\frac{5}{4}(n-1)\Big\rfloor,
  \]
  and if the graph is bipartite with \(n\ge 10\), then  
  \[
  m \le \Big\lfloor\frac{5}{4}(n-2)\Big\rfloor.
  \]  
  This improves the previous best constant \(4/3\) and is shown to be optimal given the verified cases up to 16 vertices.  

- **Key Graph Concepts**:  
  - Thrackles (planar drawings with each pair of edges meeting exactly once)  
  - Conway’s thrackle conjecture  
  - Edge‑count bounds for thrackleable graphs  
  - Boolean SAT encoding of local crossing conditions  
  - Discharging method and parity lemmas (Lovász–Pach–Szegedy)  
  - Formal verification with Lean (DRAT/LRAT certificates)  

---

### 🚀 28. $A_\alpha$-matrix thresholds, Schrijver number, and the clique number
- 👤 **Authors**: Xin Liu, Xiying Yuan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01591)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The authors prove the sharp inequality \( \frac{1}{\alpha_0(G)}\le \vartheta'(\overline G) \), improving the previous bound of Coutinho–Oliveira that involved the Lovász number.  
  2. For graphs that admit a chordal completion preserving the clique number, they completely characterize the optimal matrices attaining \(\vartheta'(\overline G)\) as convex combinations of normalized maximum‑clique matrices, thereby confirming the Chung–Richardson conjecture for this class and providing a counterexample for general graphs.  
  3. They show that the completely‑positive threshold \(\alpha_0^{\mathbb C}(G)\) equals the optimal value of a copositive program, attaining the lower bound \(1/\omega(G)\) exactly when \(G\) has a fractional maximum‑clique edge decomposition and attaining the upper bound \(1/2\) precisely when a triangle‑free component contains an edge; fractional triangle packings yield a matching spectral upper bound.

- **Key Graph Concepts**:  
  - $A_\alpha$‑matrix (convex combination of adjacency and degree matrices)  
  - Positive semidefinite and completely positive thresholds (\(\alpha_0(G),\alpha_0^{\mathbb C}(G)\))  
  - Schrijver number \(\vartheta'(\cdot)\) and Lovász number \(\vartheta(\cdot)\) of graph complements  
  - Clique number \(\omega(G)\) and chordal completions  
  - Fractional maximum‑clique edge decompositions  
  - Copositive programming and spectral bounds  
  - Triangle‑free components  

---

### 🚀 29. Minimum certified dominating sets in subdivided corona graphs
- 👤 **Authors**: Marek Gałązka, Hanna Wdowicka  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01611)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The certified domination number \(\gamma_{\mathrm{cer}}(G)\) of a subdivided corona graph equals the total number of attached leaves plus the minimum cost of a selected base‑vertex set, where each chosen vertex \(v\) costs \(b_v=r_v+1\) and each unchosen edge contributes cost 1.  
  2. For bipartite base graphs \(H\), this minimum cost coincides with the size of a maximum simple \(\mathbf b\)-matching, yielding a polynomial‑time min‑cut formulation that produces one optimal set and enumerates all optima with linear delay after a single max‑flow computation.  
  3. Counting all minimum certified dominating sets is \(\#\mathrm P\)-complete for bipartite bases (when leaf counts are part of the input), and computing \(\gamma_{\mathrm{cer}}(G)\) is NP‑hard even for planar cubic bases with a single leaf per vertex; in that case the numbers of minima for path and cycle bases are the Fibonacci and Lucas numbers, respectively.

- **Key Graph Concepts**:  
  - Certified domination (no vertex has exactly one neighbor outside the set)  
  - Subdivided corona construction (leaves attached to base vertices, edges subdivided)  
  - Cost function on base vertices and edges (\(\mathbf b\)-matching)  
  - Maximum flow / min‑cut techniques for optimization  
  - Complexity classes: \(\#\mathrm P\)-completeness, NP‑hardness  
  - Planar cubic graphs, bipartite graphs  
  - Fibonacci numbers \(F_n\) and Lucas numbers \(L_n\) as enumeration results  

---

### 🚀 30. Set‑coloring Erdős–Gyárfás function
- 👤 **Authors**: Guantao Chen, Qiong Fan, Chunxiang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01688)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Introducing the set‑coloring Erdős–Gyárfás function \(f_s(n,p,q)\), the authors prove that for fixed \(p,s,q\) with \(s<q\le s\binom{p}{2}\) and \(\gamma_s=(p-2)/b\) (where \(b=s\binom{p}{2}-q+1\)), one has  
     \[
     f_s(n,p,q)=O_{p,s,q}\!\left(\frac{n^{\gamma_s}}{(\log n)^{1/b}}\right)
     \]
     whenever \(\gamma_s\notin\{1/t,2/t:1\le t\le s\}\); at the exceptional exponents the bound tightens to \(\Theta_{p,s,q}(n^{\gamma_s})\).  
  2. This establishes the exact sub‑polynomial, linear, and quadratic growth thresholds for all \(p\ge4\), and yields asymptotically sharp leading coefficients in many regimes.  
  3. In particular, for every fixed \(s\ge1\) they determine the exact value  
     \[
     f_s(n,6,15s-1)=\Bigl(s-\frac16\Bigr)\binom{n}{2}+O(n),
     \]
     with equality (no error term) when \(n\equiv1,4\pmod{12}\), thereby extending the six‑vertex results of Bennett, Cushman, and Dudek to the set‑coloring setting.

- **Key Graph Concepts**:  
  - Set‑coloring of edges (assigning an \(s\)-subset of colors to each edge)  
  - Generalized Erdős–Gyárfás function \(f_s(n,p,q)\)  
  - Parameters \(p\) (clique size), \(s\) (set size), \(q\) (union size condition)  
  - Exponent \(\gamma_s\) and logarithmic correction factor  
  - Threshold phenomena (sub‑polynomial, linear, quadratic growth)  
  - Asymptotic analysis and exact extremal constructions  
  - Connections to classical results for ordinary edge‑colorings (case \(s=1\))  

---

### 🚀 31. A near‑quadratic upper bound for 2‑weakly compatible split systems
- 👤 **Authors**: Pei Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01710)

#### 📝 Executive Summary & Innovations
- **Main Result**: The extremal function \(M(n)\) for 2‑weakly compatible split systems satisfies  
  \[
  M(n)\le n^{2}\exp\!\bigl(B(\log\log n)^{2}\bigr)
  \]
  for all sufficiently large \(n\), where \(B>0\) is an absolute constant.  This improves the previous \(O(n^{5/2})\) bound and is essentially near‑quadratic up to a sub‑polynomial factor.  
- **Key Graph Concepts**:  
  - 2‑weakly compatible split systems (hypergraph‑like structures)  
  - Turán‑type extremal problems  
  - Ball‑covering arguments and forbidden configuration analysis  
  - Sub‑polynomial recursion on the normalized extremal function  

---  

### 🚀 32. A structural extension of a random version of Sperner's theorem
- 👤 **Authors**: Jiabao Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01781)

#### 📝 Executive Summary & Innovations
- **Main Result**: The conjectured expansion bound of Balogh–Krueger holds for **every** fixed integer \(\ell\ge 1\); the condition \(p>1-2^{-2/\ell}\) is shown to be optimal.  Moreover, for any fixed \(p\in(0,1)\), with high probability every maximum antichain of the random subset family lies in three consecutive layers (the middle layer and its two neighbours), and any 2‑linked component intersecting an adjacent layer has size < \(\ell\).  
- **Key Graph Concepts**:  
  - Bipartite graph \(M\) between \(\binom{[2k-1]}{k}\) and \(\binom{[2k-1]}{k-1}\) (containment graph)  
  - Closed and 2‑linked families, expansion properties  
  - Random induced subgraph \(X\) (vertex percolation)  
  - Strong container lemma, minimal vertex cover, antichains, Sperner’s theorem  

---  

### 🚀 33. Hitting times for the Erdős–Ko–Rado theorem
- 👤 **Authors**: Jiabao Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01800)

#### 📝 Executive Summary & Innovations
- **Main Result**: For all \(k\) satisfying \(\xi n\le k\le (1/2-\xi)n\) (with fixed \(0<\xi<1/4\)), the random edge‑addition process on the Kneser graph \(K(n,k)\) a.a.s. reaches the Erdős–Ko–Rado threshold: the independence number drops to \(\binom{n-1}{k-1}\) exactly when every star becomes maximal, and stars become the unique maximum independent sets once the last independent near‑star disappears.  Additionally, at the hitting time \(\tau_\ell\) the largest non‑star independent family has size \(\binom{n-1}{k-1}-\ell+1\) for all \(1\le\ell\le c_\xi n\).  
- **Key Graph Concepts**:  
  - Kneser graph \(K(n,k)\) (vertices = \(k\)-subsets, edges = disjointness)  
  - Stars and near‑stars (Erdős–Ko–Rado extremal families)  
  - Random edge‑addition (hitting time) process  
  - Independence number dynamics, maximal independent sets, extremal combinatorics  

---

### 🚀 34. Skew Zero Forcing Over Affine Geometry Suburbia
- 👤 **Authors**: Dennis Hall, Carter V Oxford, Simon Pfeil, Jesse Taylor  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01917)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the vast majority of affine geometries arising from linear independence over a finite field fail to be realizable as skew‑zero‑forcing (SZF) matroids. In particular, they exhibit structural obstructions showing that only a limited family of affine matroids can arise from the SZF game on graphs.  
- **Key Graph Concepts**: Skew Zero Forcing, Matroid Realizability, Affine Geometry, Finite Fields, Graph‑Based Matroids, Linear Independence.

---

### 🚀 35. Equitable tree coloring of graphs II
- 👤 **Authors**: Yuping Gao, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01948)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any simple graph \(G\) with maximum degree \(\Delta\), the paper establishes that an equitable \(k\)-coloring in which each color class induces a forest exists whenever \(k \ge (\Delta+1)/2\). This bound is shown to be optimal and settles the 2013 conjecture of Wu, Zhang, and Li.  
- **Key Graph Concepts**: Equitable Coloring, Forest‑Inducing Color Classes, Maximum Degree \(\Delta\), Hajnal–Szemerédi Theorem, Tree Coloring, Proper vs. Forest Coloring.

---

### 🚀 36. Graham's rearrangement conjecture in finite groups
- 👤 **Authors**: Peiru Kuang, Yan Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02209)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove the existence of an absolute constant \(n_{0}\) such that any subset of at least \(n_{0}\) non‑identity elements of an arbitrary finite group admits a **valid ordering** (all partial products are distinct). The proof extends additive‑dimension techniques to abelian quotients and introduces random‑walk return probabilities to link long rainbow paths with growth in Cayley digraphs.  
- **Key Graph Concepts**: Valid Ordering, Finite Groups, Cayley Digraphs, Random Walks, Additive Dimension, Rainbow Paths, Group‑Theoretic Combinatorics.

### 🚀 Paper 37. Counting the number of primitive extensions in a rational polytope
- 👤 **Authors**: Maxwell Forst  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02215)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper derives an asymptotic formula for the number of interior lattice points \( \mathbf{z}\in t\mathcal{P} \) (as \( t\to\infty \)) that can be added to a fixed primitive set \(\{\mathbf{a}_1,\dots,\mathbf{a}_k\}\) to obtain a larger primitive set.  This is achieved by analysing the Ehrhart function of the rational polytope \(\mathcal{P}\) and relating it to the count of primitive lattice points in dilates \(t\mathcal{P}\).  Moreover, the author improves existing upper and lower estimates for the total number of primitive points in \(t\mathcal{P}\).  
- **Key Graph Concepts**: Primitive Sets, Lattice Basis, Ehrhart Theory, Rational Polytopes, Primitive Lattice Points, Integer Geometry  

---  

### 🚀 Paper 38. Strong edge coloring via random star forests
- 👤 **Authors**: Runze Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02357)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every finite simple graph with sufficiently large maximum degree \(\Delta\), the author proves the existence of a strong edge coloring using at most \(1.3332\,\Delta^{2}\) colors, narrowing the gap to the Erdős–Nešetřil conjectured coefficient \(1.25\).  The proof employs the Lovász Local Lemma together with a novel assignment of edges to ordered random star forests, followed by a local sampling and coloring‑extension argument.  As a corollary, an upper bound of \(0.33332\,\theta^{2}\) is obtained for graphs whose Ore‑degree \(\theta\) is large enough.  
- **Key Graph Concepts**: Strong Edge Coloring, Maximum Degree \(\Delta\), Ore‑degree \(\theta\), Random Star Forests, Lovász Local Lemma, Edge‑coloring Extensions  

---  

### 🚀 Paper 39. Dimers and \(n\)-Valued Groups
- 👤 **Authors**: Mikhail Kornev  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02364)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work establishes a bridge between algebraic \(n\)-valued laws and Harnack curves via dimer models on the two‑dimensional torus, showing that Gaussian coefficient deformations preserve the Harnack property and that each non‑zero coefficient row of a reduced real Harnack polynomial is real‑rooted.  It further proves that the absolute coefficient rows are log‑concave, with signs dictated by spin structures on the dimer torus, and identifies the extremal coefficients (largest in absolute value) as occurring at balanced exponent triples.  
- **Key Graph Concepts**: Dimer Model, Perfect Matchings on the Torus, Harnack Curves, \(n\)-Valued Groups, Spin Structures, Real‑Rooted Polynomials, Log‑Concavity, Partition Functions  

---

### 🚀 40. Positive Greedoids from Concave Phylogenetic Functions
- 👤 **Authors**: Darij Grinberg, Benjamin Liber  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02365)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any rooted tree with a designated leaf set \(X\) and any concave phylogenetic function on subsets of \(X\), the family of subsets that maximize the function (among all subsets of a given size) constitutes a *positive greedoid*. Consequently, for each cardinality the maximizing subsets form a positroid.  
- **Key Graph Concepts**: Greedoids, Positroids, Concave phylogenetic functions, Rooted trees, Stalactic minors, Rational matrix representation, Biodiversity measures, Generalized factorials (Bhargava).

---

### 🚀 41. The planar Gates of Hell problem via recursive matrix sparsification
- 👤 **Authors**: Balázs Maga  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02393)

#### 📝 Executive Summary & Innovations
- **Main Result**: Every Borel probability measure on the unit square admits an equal‑weight \(n\)-point approximation whose star discrepancy is at most \(\bigl(\tfrac12\lceil\log_2 n\rceil+1\bigr)/n\). Combined with Schmidt’s planar lower bound for Lebesgue measure, this resolves the planar Gates of Hell problem affirmatively. The proof hinges on a recursive sparsification algorithm that, for any doubly stochastic \(n\times n\) matrix, produces a permutation matrix with prefix‑sum error ≤ \(\tfrac12\lceil\log_2 n\rceil\) in \(O(n^{2})\) time.  
- **Key Graph Concepts**: Star discrepancy, Borel probability measures, Unit square, Planar Gates of Hell problem, Doubly stochastic matrices, Permutation matrices, Recursive matrix sparsification, Prefix‑sum error.

---

### 🚀 42. Ramsey Numbers of Sparse Graphs: The Power of Many Cliques
- 👤 **Authors**: Nemanja Draganić, Benny Sudakov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02430)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the \(k\)-colour Ramsey number of any \(n\)-vertex graph with maximum degree \(\Delta\) satisfies \(R_k(G)\le 2^{c_k\Delta}\,n\), confirming the Conlon–Fox–Sudakov conjecture. They also show that for any graph with \(m\) edges and no isolated vertices, \(R_k(G)\le 2^{c_k\sqrt{m}}\), settling the multicolour extension of Erdős’s conjecture. Both bounds are optimal up to the constants in the exponents and arise from a new embedding method using many cliques of order \(4\Delta\).  
- **Key Graph Concepts**: Ramsey numbers, Sparse graphs, Maximum degree, Clique embeddings, Multicolour Ramsey theory, Conlon–Fox–Sudakov conjecture, Erdős conjecture, Off‑diagonal Ramsey numbers, Bounded‑degree hypergraphs, Ramsey multiplicity.

### 🚀 43. Circuit complexity of $\operatorname{CLIQUE}$ with a logarithmic negation budget
- 👤 **Authors**: Bruno Andrades  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41792)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that any polynomial‑size Boolean circuit that computes the $\operatorname{CLIQUE}(n,\lfloor n/2\rfloor)$ function must contain at least $\frac12\log n-\log\log n-O(1)$ negation (NOT) gates. This lower bound matches the known upper bound up to a constant factor, establishing optimality of the logarithmic negation requirement.
- **Key Graph Concepts**: Clique problem, Boolean circuit complexity, NOT‑gate lower bounds, Polynomial‑size circuits, Extremal combinatorial constructions.

---

### 🚀 44. When does an $n$-point set look like a regular $n$-gon?
- 👤 **Authors**: Thang Pham, Dung Tran, Chun‑Yen Shen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00068)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any set $P$ of $n\ge 3$ planar points with diameter $L$, if any two equal‑radius disks centered at points of $P$ differ in their point counts by at most $k$, then there exists a bijection between $P$ and the vertices of a regular $n$‑gon such that each matched pair is at distance at most $C\,L\frac{k+1}{n}$ (with $C$ an absolute constant). The factor $L/n$ is shown to be unavoidable even when $k=0$.
- **Key Graph Concepts**: Planar point sets, regular polygon approximation, Diameter scaling, Disk discrepancy, Geometric matching, Combinatorial geometry.

---

### 🚀 45. Projective Deformation Spaces of Coxeter Cubes
- 👤 **Authors**: Yongho Seo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00069)

#### 📝 Executive Summary & Innovations
- **Main Result**: The deformation space of a labeled combinatorial cube $\mathcal G$ (with a connected Coxeter diagram and fixed finite edge labels) is empty precisely when $\mathcal G$ contains two opposite facet pairs whose mutual edges all have order two. Otherwise, the space is homeomorphic to $\mathbb{R}^{9-e_2}$, where $e_2$ counts edges of order two, and explicit global coordinates are constructed via the two‑dimensional left kernels of the associated Cartan matrices.
- **Key Graph Concepts**: Coxeter groups, Projective convex geometry, Labeled combinatorial cubes, Cartan matrices, Deformation spaces, Edge‑order two configurations.

### 🚀 46. Ramsey theory for trees without amalgamation
- 👤 **Authors**: Stevo Todorcevic, Spencer Unger  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00253)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish new infinite‑dimensional Ramsey theorems for trees, and use these to analyse spaces of copies of the rational order and the Rado graph.  They provide a topological characterisation that underlies Devlin’s theorem on finite big‑Ramsey degrees of ℚ, and exhibit a natural setting where a weak form of the Abstract Ramsey Theorem holds despite the failure of the amalgamation axiom.  
- **Key Graph Concepts**:  
  - Trees (infinite‑dimensional Ramsey theory)  
  - Rado graph  
  - Rational order (ℚ) and its big‑Ramsey degrees  
  - Abstract Ramsey Theorem (weak amalgamation)  

---

### 🚀 47. Griffiths non‑vanishing in families of triple products of curves
- 👤 **Authors**: Ari Shnidman, Naomi Sweeting  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00332)

#### 📝 Executive Summary & Innovations
- **Main Result**: By relating the modified diagonal cycle Δ\_C on C³ to the tropical Ceresa class, the authors prove that Δ\_C has infinite order modulo algebraic equivalence for a very general plane curve of degree d ≥ 4 and for a density‑1 set of genus‑3 S₄‑curves over ℚ.  Consequently, a density‑1 set of elliptic curves \(E_u\) has Griffiths group \(\mathrm{Gr}_1(E_u^3)\) of positive rank, providing explicit non‑vanishing instances predicted by the Beilinson–Bloch conjecture.  
- **Key Graph Concepts**:  
  - *Not applicable (algebraic‑geometric focus)* – the paper deals with modified diagonal cycles, Griffiths groups, and tropical invariants rather than graph‑theoretic objects.  

---

### 🚀 48. Nonvanishing of modified diagonal classes via semistable reduction
- 👤 **Authors**: Ari Shnidman, Naomi Sweeting  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00336)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors show that for a curve \(C\) arising as the generic fiber of a semistable family over a Henselian DVR, the Gross–Schoen modified diagonal cycle \(\Delta_e\) maps to a combinatorial “tropical modified diagonal cycle,” yielding a concrete non‑vanishing criterion.  Using the ℓ‑adic Abel–Jacobi map and the weight spectral sequence, they deduce that the Griffiths group \(\mathrm{Gr}_1(E^3)\otimes\mathbb{Q}\) is infinite‑dimensional for many elliptic curves, and that \(\Delta_e\) has infinite order for a positive proportion of degree‑\(d>3\) plane curves over any number field.  
- **Key Graph Concepts**:  
  - *Not applicable (algebraic‑geometric focus)* – the work centers on semistable reduction, tropical cycles, and Griffiths groups rather than traditional graph theory.  

---

### 🚀 49. Seed barriers and ignition windows for bootstrap percolation with heterogeneous thresholds
- 👤 **Authors**: Aleksandr Rodionov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00492)

#### 📝 Executive Summary & Innovations
- **Main Result**: For the random graph \(G(n,d/n)\) with i.i.d. vertex thresholds satisfying \(q_1=(1-c/d)/d\) and \(q_2\ge q_*>0\) (with \(n^{1/9}\ll d\ll n^{1/7}\)), the conditional probability that a uniformly chosen seed set of size \(a\) ignites a cascade reaching at least \(\kappa n\) vertices is asymptotically  
  \[
  \Phi\!\Big(\frac{a-a_c}{\sqrt{c}\,w_q}\Big),
  \]  
  where \(a_c=nc^2/[2(q_2-q_1)d^4]\) and \(w_q^2=n/(q_2d^3)\); the maximal absolute error over all integer seed budgets tends to zero in mean square over graphs and thresholds.  Additional results give fixed‑margin seed thresholds for independent‑edge and nearly‑regular simple graphs and identify a cubic regime with a critical seed fraction of order \(d^{-3}\).  

- **Key Graph Concepts**:  
  - Random graph \(G(n,d/n)\)  
  - Bootstrap percolation with heterogeneous (iid) thresholds  
  - Seed set selection (uniform size‑\(a\) seeds)  
  - Gaussian ignition curve / normal CDF \(\Phi\)  
  - Critical seed size \(a_c\) and width \(w_q\)  
  - Cubic regime, deterministic barrier, nearly‑regular degree sequences  

---

### 🚀 50. Derivations and isomorphisms of \(n\)-th partial flag incidence algebras
- 👤 **Authors**: Mykola Khrypchenko  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00584)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any finite poset \(X\) and any associative, commutative, unital ring \(R\), the \(n\)-th partial flag incidence algebra \(I^{n}(X,R)\) (with \(n\ge 3\)) admits **no non‑zero derivations**.  Moreover, if \(R\) is indecomposable and \(Y\) is another finite poset, then every \(R\)-algebra isomorphism \(I^{n}(X,R)\to I^{n}(Y,R)\) is uniquely induced by an order isomorphism \(X\to Y\).  

- **Key Graph Concepts**:  
  - Partial flag incidence algebra \(I^{n}(X,R)\)  
  - Finite posets and order isomorphisms  
  - Derivations of associative algebras  
  - \(R\)-algebra isomorphisms (with indecomposable base ring)  

---

### 🚀 51. Computer‑verified results on the binary rank of Kronecker powers and on point sets with no three collinear in the \(7\times7\times7\) grid
- 👤 **Authors**: Naoto Nishida  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00585)

#### 📝 Executive Summary & Innovations
- **Main Result**: The binary rank of the 27‑th Kronecker power of the matrix \(M\) satisfies  
  \[
  \operatorname{br}(M^{\otimes 27}) \le 4^{27}\cdot 410 < 5^{27},
  \]  
  thereby disproving Watson’s conjecture for all \(k\ge 27\).  The authors also establish \(\operatorname{br}(M\otimes M)=25\) (the smallest \(k\) for which the conjecture fails lies between 3 and 27) and construct a set of **74 points** in \(\{0,\dots,6\}^3\) with no three collinear, improving the previous lower bound of 73 for OEIS A399138.  All claims are backed by exhaustive computer‑checked certificates.  

- **Key Graph Concepts**:  
  - Binary rank of 0/1 matrices and combinatorial rectangles  
  - Kronecker (tensor) powers of matrices  
  - Watson’s conjecture on binary rank  
  - Computer‑assisted proof verification (Python script, C checker)  
  - Point sets in the \(7\times7\times7\) grid with no three collinear  
  - Incidence matrices of graphs, extremal configurations  

---

### 🚀 52. Pattern Recurrence Indices of Double Occurrence Words
- 👤 **Authors**: Tristan Cohen‑Rider, Manda Riehl, Kaelin Wang Hu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00880)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that an optimal reduction of a double‑occurrence word (DOW) to the empty word can always be achieved using only *maximal* repeat and return reductions, which shrinks the search space for exact algorithms without losing optimality. Leveraging this structural insight, they compute pattern recurrence indices exhaustively for DOWs up to size 9 and statistically for random DOWs up to size 24, revealing an approximately linear growth of the mean index and a tightening concentration of its normalized value. They also conjecture—and verify up to size 20—a cubic formula for the number of leximin DOWs with pattern recurrence index 2.
- **Key Graph Concepts**:  
  - Pattern Recurrence Index (a combinatorial invariant)  
  - Maximal repeat/return reductions (algorithmic reduction technique)  
  - Exhaustive enumeration & random sampling of DOWs  
  - Leximin ordering of DOWs  

---

### 🚀 53. Sharp constants and extremal functions for the fractional Hardy‑Littlewood maximal operator on finite directed graphs
- 👤 **Authors**: Shengzhe Lu, Fayou Zhao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00894)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper derives exact norm formulas for the fractional Hardy‑Littlewood maximal operator on any finite directed graph, valid for all \(0<p,q\le\infty\) and \(0\le\alpha<1\). It shows that outward star digraphs uniquely attain the lower bound while inward star digraphs uniquely attain the upper bound, and fully characterises the extremal functions as either Kronecker‑delta functions or two‑valued functions. A reduction to a finite combinatorial optimisation problem and a general attainability lemma for weakly connected digraphs underpin the proofs.
- **Key Graph Concepts**:  
  - Finite directed graphs (digraphs)  
  - Outward and inward star graphs (extremal structures)  
  - Fractional Hardy‑Littlewood maximal operator  
  - Sharp norm constants depending on graph size, \(p,q,\alpha\)  
  - Extremal functions (Kronecker delta, two‑value)  

---

### 🚀 54. Almost Invariant Elements in Modular Lattices and Subspaces
- 👤 **Authors**: Alexander Polishchuk, Jack Ryan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00906)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a group acting on a modular lattice, the authors construct invariant elements whose rank distances are bounded linearly (or quadratically) in the orbit’s diameter, achieving sharpness for infinitely many parameters. They extend the method to arbitrary families via multi‑level submodular minimisation, obtaining explicit distance bounds and proving the polynomial conjecture of Kazhdan‑Polishchuk for subspace lattices. Counterexamples show that linear bounds cannot hold in general, and all results are formally verified in Lean 4.
- **Key Graph Concepts**:  
  - Modular lattices and subspace lattices (as combinatorial analogues of graphs)  
  - CAT(0) orthoscheme complex (geometric tool)  
  - Submodular minimisation (optimization technique)  
  - Invariant elements and circumcentres in lattice actions  
  - Formal verification (Lean 4)  

---

### 🚀 55. The inner group order annihilates torsion in the rack homology of a finite connected quandle
- 👤 **Authors**: Amir Saki, Usef Faghihi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00914)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that for any finite connected quandle \(X\) with inner automorphism group \(G\), the integer \(|G|\) kills all torsion in every degree of the integral rack and quandle homology of \(X\). The proof uses a sum of transfer maps associated with the orbit maps \(G\to X\) to show that \(|G|\) annihilates the kernel of the shadow‑rack‑to‑rack homology map, and then proceeds by induction on the homological degree. This settles the conjecture of Przytycki and Yang for all finite connected quandles.
- **Key Graph Concepts**:  
  - Quandle (as a combinatorial structure related to knot diagrams)  
  - Rack homology and quandle homology (homological invariants of algebraic structures)  
  - Inner automorphism group (group action on the quandle)  
  - Transfer maps (technique from algebraic topology)

---

### 🚀 56. Strategyproof Mechanisms Without Money for 2-Exchange Systems
- 👤 **Authors**: Javier Cembrano, Max Klimm, Martin Knaack, Arturo Merino  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01278)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a deterministic, strategyproof mechanism that achieves a \(6.018\)-approximation for any feasibility constraint given by a 2‑exchange system. This class includes \(b\)-matchings in general graphs, intersections of strongly base‑orderable matroids, and unit‑interval scheduling, thereby improving upon previous logarithmic guarantees for matchings. Additional results give a logarithmic‑approximation mechanism for generalized assignment problems and tighter bounds for unit‑weight matching instances, revealing a strict gap between deterministic and randomized mechanisms when only two agents are present.
- **Key Graph Concepts**:  
  - \(b\)-matchings in (general) graphs  
  - 2‑exchange systems (a combinatorial exchange condition)  
  - Strongly base‑orderable matroids (matroid intersection)  
  - Unit‑interval scheduling (interval graphs)  

---

### 🚀 57. Weighted digit sums and generalised Takagi functions
- 👤 **Authors**: Michael Coons, Samuel Coyle, Dylan Wood  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01707)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce weighted digit‑sum functions and use them to define a broad family of generalized Takagi (Blancmange) functions, many of which generate new self‑similar fractal curves, including closed curves arising from complex weightings. They further apply these weighted sums to analyse the zero sets of Littlewood polynomials, demonstrating how the weighting scheme influences the distribution of zeros. The work expands the classical theory of the Takagi function by incorporating a flexible weighting mechanism.
- **Key Graph Concepts**:  
  - Self‑similar fractal curves (Blancmange/Takagi graph)  
  - Weighted digit‑sum graphs (visual representations of digit‑sum functions)  
  - Littlewood polynomial zero loci (complex plane graphs)  

---

### 🚀 58. The regularity of symbolic‑ordinary discrepancy of edge ideals and Minh's conjecture
- 👤 **Authors**: Trung Chau, Amit Roy, Kamalesh Saha  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02034)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish an explicit upper bound for the Castelnuovo‑Mumford regularity of the quotient \(I(G)^{(t)}/I(G)^t\) in terms of ordinary powers of induced subgraphs lying outside the closed neighborhoods of odd cycles.  As a consequence they prove the equality \(\operatorname{reg} I(G)^{(t)}=\operatorname{reg} I(G)^t\) for every graph \(G\) and every integer \(t\ge 1\), thereby confirming Minh’s conjecture.  
- **Key Graph Concepts**: edge ideals, symbolic powers vs. ordinary powers, regularity, induced subgraphs, odd cycles, weighted Hall matching, Gallai‑Edmonds decomposition, maximum‑excess independent sets, colon and sum operations on monomial ideals.  

---  

### 🚀 59. When Does Persistence Determine a Diffusing Signal? A Morse Criterion, Twin Images, and Finite Sampling
- 👤 **Authors**: Santiago Pineda Montoya, Edisson Gallego González, Jaiberth Porras Barrera, Johan Heriberto Rúa Muñoz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02075)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a heat flow on a connected graph, the authors show that lower‑star persistence diagrams observed on a finite regular cell complex uniquely recover any initial signal precisely when no non‑constant Laplacian eigenvector has a single homologically critical vertex of each sign.  They prove that among graphs that “observe their own diffusion,” only paths admit distinct signals with identical persistence diagrams, while uniform grids exhibit abundant “twin” signals and large‑dimensional fibres of the inverse map.  A Morse‑type sampling theorem is also provided, giving explicit numbers of observation times that guarantee a Lipschitz inverse and a polynomial‑time decoder.  
- **Key Graph Concepts**: graph Laplacian eigenvectors, lower‑star persistence, heat diffusion on graphs, Morse criterion, Freudenthal rectangles, uniform cubical grids, twin images, finite sampling, Betti numbers, persistence diagrams in all dimensions.  

---  

### 🚀 60. What random subtree lengths reveal about trees
- 👤 **Authors**: Fangyuan Lin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02091)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that reconstructing a finite tree from the joint distribution of subtree‑length sequences is equivalent to determining the leaf‑attachment numbers of a unit‑length tree, and it resolves this reconstruction for several broad families of trees, including those with symmetric branching.  It also exhibits families of non‑isomorphic binary trees whose length‑sequence distributions agree for the first \(m = \Theta(\sqrt{n})\) leaf selections, showing that partial sequences may be insufficient for identification.  Finally, the author shows that the distribution of a random ultrametric tree is uniquely determined by its observed length‑sequence distribution, yielding a new method for identifying genealogical distributions under the infinite‑sites mutation model.  
- **Key Graph Concepts**: finite trees with edge lengths, subtree‑length (leaf‑selection) sequences, leaf‑attachment numbers, binary trees, ultrametric trees, random tree models, reconstruction problems, infinite‑sites mutation model, isomorphism up to degree‑two suppression.  

---

### 🚀 61. Rigidity phenomena for weighted graphs of commuting-square subfactors
- 👤 **Authors**: Remus Nicoara, Sorin Popa  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02129)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed Jones index and any truncation level \(n\ge 1\), the principal and dual principal graphs of a subfactor arising from a Markov cell admit only finitely many isomorphism classes, and only finitely many possible assignments of the standard vertex weights on each pair. Moreover, when the Jones index is allowed to vary, the collection of full weighted graph pairs is at most countable up to isomorphism.  
- **Key Graph Concepts**: weighted graphs, principal graphs, dual principal graphs, graph truncations, isomorphism classes of weighted graphs, vertex weight assignments, subfactor planar algebras.

---

### 🚀 62. Below 3/4: Kuramoto networks with connectivity 0.717 are globally synchronizing
- 👤 **Authors**: Kevin P. O'Keeffe  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02130)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that for Kuramoto oscillator networks with connectivity \(0.717\), the only local minimum of the synchronization energy is the fully synchronized state, and the remaining flat saddles attract a set of initial conditions of zero volume. Consequently, almost every initial condition leads to global synchronization, establishing that the static and dynamical synchronization thresholds lie in the interval \([0.6929,\,0.717]\).  
- **Key Graph Concepts**: graph connectivity, Kuramoto network, synchronization threshold, energy landscape on graphs, flat saddle points, global synchronization on dense graphs.

---

### 🚀 63. Face-Constraint Independence, a Hall Criterion, and the Combinatorial Immersion \(C_{g-1}\to C_g\) for Hyperelliptic Surfaces of Arbitrary Genus
- 👤 **Authors**: Armando Rodado Amaris  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02288)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work shows that the face inequalities of Springborn’s circle‑pattern system for hyperelliptic surfaces follow from vertex equations and positivity, yielding a Hall‑type criterion: a planar dual graph \(G\) is realizable iff its dual triangulation possesses a strictly positive fractional perfect matching (a strict Hall condition, with a bipartite exception at even‑degree degeneracies). It further constructs a combinatorial immersion \(C_{g-1}\to C_g\) via chord insertion, governed by a demand‑weighted Hall theorem, and provides a parity criterion characterising when one‑step vertex expansions are realizable.  
- **Key Graph Concepts**: planar graph, dual graph, Delaunay decomposition, fractional perfect matching, Hall’s marriage theorem, regularizable graphs, chord insertion, combinatorial immersion, hyperelliptic surface graph models, parity conditions on 4‑regular graphs.

---

### 🚀 64. Exponential Lower Bounds on Semidefinite Programming Relaxations for CSPs
- 👤 **Authors**: Pravesh K. Kothari, Andrew D. Lin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02300)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any semidefinite extended formulation that approximates Max 3‑XOR within a factor \(2-\varepsilon\) must have size at least \(\exp(\sqrt{n})\), improving the prior bound \(\exp(\log^{2}n/\log\log n)\).  This exponential lower bound extends to any CSP whose predicate admits a pairwise‑uniform distribution, by strengthening the positive‑semidefinite rank lower bound of the associated pattern matrix.  
- **Key Graph Concepts**: Semidefinite Programming, Extended Formulations, Constraint Satisfaction Problems (CSPs), Max 3‑XOR, Positive Semidefinite Rank, Fourier‑analytic Techniques, Approximation Hardness.

---

### 🚀 65. Non-primitive combinatorial patchworking of maximal real algebraic plane curves
- 👤 **Authors**: Aloïs Demory  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02308)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper shows that every isotopy type of a maximal real algebraic plane curve of even degree obtainable via combinatorial patchworking can already be realized using a *primitive* (unimodular) triangulation of the Newton polygon.  Hence primitive triangulations are sufficient for the full spectrum of maximal curves.  
- **Key Graph Concepts**: Real Algebraic Plane Curves, Combinatorial Patchworking, Primitive (Unimodular) Triangulations, Isotopy Types, Maximal Curves, Tropical Geometry, Newton Polygons.

---

### 🚀 66. Removing Spanning Trees Better Than Nash‑Williams
- 👤 **Authors**: Nathan Klein, Neil Olver, Zi Song Yeoh  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02321)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give a constructive proof of Pritchard’s conjecture, exhibiting a spanning tree whose removal reduces the edge‑connectivity of a \(k\)-edge‑connected graph by only \(O\!\left(k/\sqrt{\log k}\right)\), dramatically improving the previous bound of \(\lceil k/2\rceil+1\) derived from the Nash‑Williams tree‑packing theorem.  Their approach also yields new consequences for the Bang‑Jensen–Yeo splitting hypothesis.  
- **Key Graph Concepts**: Edge‑Connected Graphs, Spanning Trees, Edge Connectivity Reduction, Nash‑Williams Tree‑Packing, Pritchard’s Conjecture, Thin Tree Conjecture, Cut Structure, Graph Splitting, Connectivity Approximation.  

---

### 🚀 67. Polytope Measure of Genuine Multipartite Entanglement  
- 👤 **Authors**: Masoud Gharahi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02394)  

#### 📝 Executive Summary & Innovations  
- **Main Result**: The paper defines a convex‑polytope measure for genuine multipartite entanglement (GME) of pure \(n\)-partite states, proving that the \((n-1)\)-st root of its volume is strictly positive if and only if the state is GME.  Using Minkowski linearity and the Brunn‑Minkowski inequality, the authors show the measure is monotone on average under LOCC and super‑additive under tensor products grouped by party.  For four‑qubit systems the Higuchi‑Sudbery state is shown to be the unique maximizer (up to local unitaries and party relabeling).  

- **Key Graph Concepts**:  
  - Convex polytope geometry (volume, support values)  
  - Weighted spanning‑tree sums (appearing in the polytope volume)  
  - Entanglement networks interpreted as graphs  

---  

### 🚀 68. Graph Minor Decomposition in Almost‑Linear Time  
- 👤 **Authors**: MohammadTaghi Hajiaghayi, Mahdi JafariRaviz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02453)  

#### 📝 Executive Summary & Innovations  
- **Main Result**: The authors present a deterministic algorithm that, for any fixed forbidden minor \(H\) and an input graph with \(N\) vertices, either finds an \(H\)-minor model or constructs the full Robertson–Seymour decomposition in time \(O_H(N^{1+o(1)})\) with linear‑size output.  The decomposition includes explicit surface embeddings, apex sets, and path decompositions of all vortices, improving the previous quadratic‑time construction.  A second almost‑linear‑time routine is given for locating a prescribed‑size crooked transaction or a cylindrical rendition with depth linear in the transaction size.  

- **Key Graph Concepts**:  
  - Robertson–Seymour structure theorem (minor‑free graphs)  
  - Tree‑decomposition / torso decomposition  
  - Almost‑embeddable graphs, surface embeddings, handles & crosscaps  
  - Vortices and path‑decompositions  
  - Walls, grids, and balanced recursion  

---  

### 🚀 69. Connectedness of Independence Attractors of Graphs with Independence Number Three  
- 👤 **Authors**: Moumita Manna, Tarakanta Nayak  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2508.04083)  

#### 📝 Executive Summary & Innovations  
- **Main Result**: For every graph \(G\) with independence number three, the paper completely characterises the topological nature of its independence attractor \(\mathcal{A}(G)\) in terms of the coefficients \((a_1,a_2,a_3)\) of the independence polynomial \(1+a_1z+a_2z^2+a_3z^3\).  Precise algebraic inequalities on these coefficients determine whether \(\mathcal{A}(G)\) is totally disconnected, connected, or disconnected but not totally disconnected, and the authors exhibit explicit graph families attaining each case.  

- **Key Graph Concepts**:  
  - Independence polynomial and independence number  
  - Lexicographic product of graphs (\(G^m\))  
  - Independence attractor (limit set of zeros)  
  - Hausdorff metric on compact subsets of the complex plane  

---

### 🚀 70. On the spectrum and energy of digraphs with self‑loops
- 👤 **Authors**: Kevin Fung, Johnny Lim  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2508.07004)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the adjacency energy \(E(D_S)\) for digraphs with self‑loops and prove a strict subadditivity property \(E(D_S)<\sum_{i=1}^kE(D_i)\) whenever the loop set \(S\neq\varnothing\), contrasting with the equality that holds for loopless graphs.  They also derive McClelland‑type and Gudiño‑Rada bounds for both the energy and the spectral radius \(\rho(D_S)\), and establish Nordhaus‑Gaddum‑type relations for \(\rho(D_S)\) via a newly defined complement \(\overline{D_S}\).  For regular digraphs a closed formula for \(E(D_S)+E(\overline{D_S})\) in terms of the adjacency spectrum is obtained.
- **Key Graph Concepts**: Digraphs with self‑loops, adjacency energy, spectral radius, strong components, McClelland bound, Gudiño‑Rada bound, Nordhaus‑Gaddum relations, regular digraphs, complement of a digraph with loops.

---

### 🚀 71. Packing subgraphs in regular graphs
- 👤 **Authors**: Shoham Letzter, Abhishek Methuku, Benny Sudakov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2509.26180)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any constant \(c>0\) and any bipartite graph \(H\), every \(\lfloor cn\rfloor\)-regular graph on \(n\) vertices contains an \(H\)-packing that leaves at most a constant number of vertices uncovered, settling a conjecture of Kühn and Osthus (2005).  Moreover, for every integer \(t\ge 2\) and sufficiently large \(n\), the same class of regular graphs can be decomposed into vertex‑disjoint subdivisions of \(K_t\) that cover all vertices, answering a second problem of Kühn–Osthus and a conjecture of Verstraëte (2002).  The proofs combine new balancing techniques for expanders with robust‑expander theory, the regularity lemma, and the blow‑up lemma.
- **Key Graph Concepts**: \(H\)-packing, regular graphs, bipartite graphs, subdivisions of cliques, robust expanders, regularity lemma, blow‑up lemma, balancing expanders, dense regular graphs.

---

### 🚀 72. The Quantum Homomorphism Orders of Graphs Are Universal
- 👤 **Authors**: Yangjing Long  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2605.19543)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that the quasi‑order induced by quantum graph homomorphisms on finite directed and undirected graphs is universal: every countable partial order embeds into it (and into the corresponding quotient orders).  The construction starts from disjoint unions of directed cycles—where classical and quantum homomorphisms coincide—and replaces each arc by a fixed undirected gadget with ordered terminals, ensuring that a quantum homomorphism between the gadget graphs exists exactly when a classical directed homomorphism exists between the original cycles.  This yields explicit undirected representations of arbitrary finite partial orders.
- **Key Graph Concepts**: Quantum graph homomorphism, partial order embedding, directed cycles, undirected gadget constructions, universality of homomorphism orders, quotient partial orders, classical vs. quantum homomorphisms.

### 🚀 73. Perfect matchings, Fano planes, and orthogonal bases of type \(E_8\)
- 👤 **Authors**: R.M. Green, Tianyuan Xu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.17393)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct all \(2025\) orthogonal bases of the positive roots in the \(E_8\) root system by using perfect matchings together with labelled Fano planes.  These bases assemble into a highly structured, Bruhat‑like graded poset \((\Omega,\leq_Q)\) whose rank generating function factorises as the product of the \(q\)-integers \([3]_q[5]_q[9]_q[15]_q\).  Moreover, explicit formulas are given for the rank generating functions of the \(50\) congruence classes of \(\Omega\) under a natural order‑congruence relation.

- **Key Graph Concepts**:  
  - Perfect matchings (as combinatorial objects)  
  - Labelled Fano planes (incidence geometry)  
  - Bruhat‑like graded posets  
  - Generalised Rothe diagrams  
  - Orthogonal bases in the \(E_8\) root system (combinatorial representation theory)

---

### 🚀 74. Peres–Schlag's nonempty‑interior problem and a shifted‑product variant for product sets
- 👤 **Authors**: Guo‑Dong Hong, Chong‑Wei Liang, Chun‑Yen Shen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.00372)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any integer \(n\ge 3\) and a subset \(A\subseteq\mathbb F_p\), the authors prove that if \(|A|\gg_n p^{\frac{3}{2n-1}}\) then there exist coefficients \(t_1,\dots,t_n\in\mathbb F_p\) with  
  \[
  t_1A+\cdots+t_nA=\mathbb F_p,
  \]  
  thereby improving the previously expected exponent \(2/n\).  The same density threshold yields covering results for shifted‑product sets \((t_1+A)(t_2+A)\cdots(t_n+A)\).  In the Euclidean setting, they show that if a Borel set \(A\subset\mathbb R\) satisfies \(\dim_H A>2/n\), then some shifted product of \(n\) copies of \(A\) contains a non‑empty open interval.

- **Key Graph Concepts**:  
  - Product sets in finite fields  
  - Linear covering problems (sum‑set analogues)  
  - Shifted‑product maps  
  - Sum‑product phenomena  
  - Hausdorff dimension and Euclidean covering

---

### 🚀 75. Parity families and signed spectra: averaging identities and a strict separation on signed circulants
- 👤 **Authors**: Vaibhav Suvagiya  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.17343)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every even \(n\ge 10\) the paper determines the minimum spectral radius among all signings of the circulant graph \(C_n(1,2)\) that make every quadrilateral unbalanced, identifying four distinct switching classes.  When \(n\ge 32\) is divisible by eight, a period‑eight signing attains a spectral radius \(r_*\approx2.79360\), strictly below the constrained minimum, and a further reduction is achieved by flipping the three boundary edges.  Additionally, the work provides averaging identities for signed spectra—expressing mean even spectral moments as signed sums of closed‑walk counts—and an averaged Ihara identity for non‑backtracking walks, leading to a near‑Ramanujan existence result for bounded‑codimension families.

- **Key Graph Concepts**:  
  - Signed circulant graphs \(C_n(1,2)\)  
  - Spectral radius of signed adjacency matrices  
  - Quadrilateral unbalance (parity constraints)  
  - Switching classes of signed graphs  
  - Spectral moments and closed‑walk enumeration  
  - Averaged Ihara (zeta) identity  
  - Near‑Ramanujan graphs and non‑backtracking walks

### 🚀 76. The Duval--Reiner Conjecture: Counterexamples and Partial‑Sum Inequalities
- 👤 **Authors**: Jing Huang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.20051)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper disproves the Duval–Reiner majorization conjecture for every index \(r\ge 5\) by constructing explicit counterexamples in suitable uniformities, while proving that the inequality \(s_r(F)\le D_r(F)\) does hold for \(r=2,3,4\) (together with the known case \(r=1\)). Moreover, all equality cases for \(r=2,3,4\) are completely classified, thereby determining exactly which indices satisfy the conjectured bound for any finite uniform family.
- **Key Graph Concepts**:  
  - \(q\)-uniform families / simplicial complexes  
  - Up‑Laplacian eigenvalues and partial sums \(s_r(F)\)  
  - Conjugate degree sequence partial sums \(D_r(F)\)  
  - Shifted families (extremal structures)  
  - Spectral majorization, weighted orthogonal projections, fourth‑moment identity  
  - Complete‑simplex boundary matrices  

---

### 🚀 77. Erdős--Ko--Rado theorems in \(\ell_2\)-norm for three finite spaces
- 👤 **Authors**: Qian Bao, Yaojun Chen, Yanbo Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.23663)

#### 📝 Executive Summary & Innovations
- **Main Result**: By developing spectral methods for incidence matrices, the authors determine the maximum possible codegree‑squared sum \(\mathrm{co}_2(\mathcal F)\) for intersecting \(k\)-uniform hypergraphs in three settings—finite vector spaces, affine spaces, and attenuated spaces—and describe the extremal families achieving these maxima. These results constitute \(\ell_2\)-norm analogues of the classical Erdős–Ko–Rado theorem for the three finite geometries.
- **Key Graph Concepts**:  
  - \(k\)-uniform hypergraphs, intersecting (t‑intersecting) families  
  - Codegree vector, codegree squared sum \(\mathrm{co}_2(\mathcal F)\) (ℓ₂‑norm)  
  - Spectral analysis of incidence matrices  
  - Finite vector spaces, affine spaces, attenuated spaces  
  - Extremal combinatorial structures  

---

### 🚀 78. Sharp bounds for the number of distinct maximal‑clique sizes in uniform hypergraphs
- 👤 **Authors**: Jiabao Yang, Lixiang Yu, Leilei Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.27837)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every fixed uniformity \(k\ge 3\), the authors prove that the deficit function \(f(n,k)=n-g(n,k)\) satisfies  
  \[
  f(n,k)=L_k(n)+k-4\quad\text{or}\quad f(n,k)=L_k(n)+k-3,
  \]  
  where \(L_k\) denotes the \(k\)-fold iterated binary logarithm. Both possibilities are shown to occur for infinitely many values of \(n\), thereby resolving the exact asymptotic behavior asked by Gao.  
- **Key Graph Concepts**:  
  - \(k\)-uniform hypergraphs, maximal cliques, distinct maximal‑clique sizes  
  - Function \(g(n,k)\) and deficit \(f(n,k)=n-g(n,k)\)  
  - Iterated logarithm \(L_k(n)\) (log‑tower depth)  
  - Layered‑tree construction method  
  - Extremal combinatorics, asymptotic bounds  

---

### 🚀 79. Strong Odd Coloring of Planar Graphs: An Improved Bound and Exact Constructions
- 👤 **Authors**: Kamal Santra  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.03522)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that every planar graph admits a strong‑odd coloring with at most **352** colors, improving the previous best bound of 388.  The improvement stems from lowering the proper facially‑odd coloring bound for loopless 2‑connected plane multigraphs from 97 to 88 and handling a delicate exceptional reduced configuration \((3,11)\).  Moreover, the author exhibits infinite families of 3‑connected near‑triangulations whose strong‑odd chromatic number attains the known planar lower bound **20**, showing the bound is tight for those families.
- **Key Graph Concepts**:  
  - Planar graphs  
  - Strong odd coloring / strong odd chromatic number  
  - Proper facially‑odd coloring  
  - Loopless 2‑connected plane multigraphs  
  - Reduced configurations (e.g., \((3,11)\))  
  - 3‑connected plane graphs, near‑triangulations  

---

### 🚀 80. A Loehr‑Remmel bijection in the \(n \times kn\) grid and sandpiles
- 👤 **Authors**: Michele D'Adderio, Alessio Sgubin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.15880)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors extend the \(\mathsf{pmaj}\) statistic of Loehr–Remmel to labelled Dyck paths in the \(n\times kn\) grid and construct a bijection that sends the bistatistic \((\mathsf{dinv},\mathsf{area})\) to \((\mathsf{area},\mathsf{pmaj})\).  This yields a new combinatorial formula for the symmetric‑function expression \(\nabla^{k} e_{n}\) for all \(k\ge 1\).  In addition, they give an explicit description of recurrent configurations of the sandpile model on the graph family \(G_{\mu,\nu}^{(k)}\) and introduce a \(\mathsf{delay}\) statistic that, together with the level statistic, provides a fresh combinatorial interpretation of the scalar products \(\langle \nabla^{k} e_{n}, e_{\mu}h_{\nu}\rangle\) appearing in the \((n,kn)\)-shuffle theorem.
- **Key Graph Concepts**:  
  - Dyck paths in the \(n\times kn\) grid  
  - \(\mathsf{pmaj}\), \(\mathsf{dinv}\), and \(\mathsf{area}\) statistics  
  - Bijections between bistatistics  
  - Symmetric‑function operators \(\nabla^{k}\) and elementary symmetric functions \(e_n\)  
  - Sandpile model and recurrent configurations  
  - Graphs \(G_{\mu,\nu}^{(k)}\) (generalized clique‑independent graphs)  
  - \(\mathsf{delay}\) statistic, level statistic, shuffle theorem  

---

### 🚀 81. Clique Number, Colorings, and Substitution in Tournaments
- 👤 **Authors**: Guantao Chen, Shengze Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.08658)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper constructs, for every \(k\ge 3\), infinite families of regular, vertex‑transitive Cayley tournaments that are simultaneously **\(k\)-critical** for both the clique number and the dichromatic number, with orders covering all \(N>1\) satisfying \(N\equiv 1\pmod{m_k}\).  It also proves that deciding whether a tournament’s clique number is at most two is **NP‑complete** via a reduction that adds four vertices.  Further, the authors analyze how the clique number behaves under substitution, provide exact formulas for cyclic substitutions when \(\omega=\chi\), and exhibit examples (including a tournament whose unique clique‑optimal back‑edge graph is the four‑chromatic Grötzsch graph) that separate various substitution parameters.
- **Key Graph Concepts**:  
  - Tournaments and back‑edge graphs  
  - Clique number \(\omega\) and dichromatic number \(\chi\) of tournaments  
  - Regular, vertex‑transitive Cayley tournaments  
  - \(k\)-criticality for clique and dichromatic numbers  
  - NP‑completeness of clique‑number decision problem  
  - Substitution operations in tournaments (including cyclic substitution)  
  - Poset tournaments, girth of back‑edge graphs, Grötzsch graph  

---

### 🚀 82. Spectral extremes under exact cycle conditioning
- 👤 **Authors**: Zhipeng Lu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.13331)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the asymptotic location of the maximum modulus of the characteristic polynomial of a random permutation matrix conditioned on having \(k\) cycles.  Writing \(\kappa = k/\log n\), the leading term is the minimum of \((\log n + k\lambda(s))/s\) and the second‑order correction is \(-c(\kappa)\log\log n\), where \(c(\kappa)\) is expressed through the quenched persistence exponent of Brownian motion against a Brownian wall.  The error term is \(o_{\mathbb P_{n,k}}(\log\log n)\) uniformly for \(\kappa\) in any compact subset of \((0,\infty)\).

- **Key Graph Concepts**:  
  - Random permutation matrices  
  - Characteristic polynomial (spectral radius)  
  - Cycle structure / Ewens law  
  - Log‑sine cumulant \(\lambda(s)\)  
  - Brownian motion persistence exponent  
  - Superposition of perfect matchings  

---

### 🚀 83. Minimal Resolving Sets in Rectangular Grid Graphs: A Complete Characterization and Enumeration
- 👤 **Authors**: Caroline Huang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.35896)

#### 📝 Executive Summary & Innovations
- **Main Result**: A recursive construction is presented that generates **every** minimal resolving set of cardinality at least four in the rectangular grid graph \(P_m\square P_n\).  From this construction the authors derive closed‑form formulas that enumerate the number of \(k\)-minimal resolving sets for every even \(k\) with \(4\le k\le 2\min(m,n)-2\).  Together with the previously known cases \(k=2,3\), this yields a complete characterization and enumeration of minimal resolving sets for all possible cardinalities in grid graphs.

- **Key Graph Concepts**:  
  - Rectangular grid graphs \(P_m\square P_n\) (Cartesian product of paths)  
  - Metric dimension / resolving sets  
  - Minimal resolving sets / \(k\)-minimal sets  
  - Taxicab (Manhattan) distance vectors  
  - Zigzag sequences (ordering of vertices)  

---

### 🚀 84. 3‑lines and cubic vertices in minimal braces
- 👤 **Authors**: Yipei Zhang, Xing Feng, Jinqiu Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.06933)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a minimal brace \(G\) of order \(n\ge 6\) with \(t\) edges whose ends are both cubic and \(\rho=\sum_{d_G(v)\ge4}(d_G(v)-4)\), the authors prove the lower bound  
  \[
  t \;\ge\; \max\!\Bigl\{4,\;\frac{n+2\rho+18}{10}\Bigr\}.
  \]  
  Using the forest structure induced by the non‑cubic vertices, they further obtain a bound on the number of cubic vertices:  
  \[
  n_3 \;\ge\; \max\!\Bigl\{\frac{n}{2}+1,\;\frac{m-n+5}{2}\Bigr\},
  \]  
  where \(m\) is the size of \(G\).  These results give strong quantitative constraints on the distribution of cubic vertices in minimal braces.

- **Key Graph Concepts**:  
  - Braces and minimal braces (matching‑covered graphs)  
  - Cubic vertices and edges between cubic vertices  
  - Tight‑cut decomposition  
  - Forest structure of non‑cubic vertices  
  - Degree surplus \(\rho\) and edge count \(m\)  

---

### 🚀 85. On the order of elements in extremal minimal zero-sum sequences
- 👤 **Authors**: Alfred Geroldinger, Yongke Qu, Guoqing Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.02063)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors identify new families of finite abelian groups for which every maximal‑length minimal zero‑sum sequence contains an element of full exponent \(n_r\) and all element orders are multiples of the smallest invariant factor \(n_1\). They also construct, for the first time, explicit families where both of these properties fail, thereby disproving long‑standing conjectures in zero‑sum theory.  
- **Key Graph Concepts**: Finite Abelian Groups, Minimal Zero‑Sum Sequences, Exponent of a Group, Invariant Factor Decomposition, Extremal Combinatorial Structures  

---

### 🚀 86. Skew Zero Forcing Matroids
- 👤 **Authors**: Dennis Hall, Simon Pfeil, Jesse Taylor  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.15741)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces the notion of SZF‑realizable matroids—matroids whose elements correspond to vertices under the skew‑zero‑forcing closure operator. It characterizes which matroids arise in this way and proves that the cycle matroids of outerplanar graphs are precisely the SZF‑realizable cycle matroids, while many other graph‑derived matroids are not.  
- **Key Graph Concepts**: Skew Zero Forcing, Closure Operators on Vertices, Cycle Matroids, Outerplanar Graphs, Graph‑Derived Matroids, Realizability Criteria  

---

### 🚀 87. Balanced Simplicial Complexes for the \(γ\)-Vectors of Zig‑Zag Eulerian Polynomials
- 👤 **Authors**: Wenle Shi, Lijie Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.24720)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct a balanced simplicial complex whose face numbers realize the \(\gamma\)-coefficients of the descent polynomial for any canonically labeled rank‑one poset. As a corollary they confirm Petersen and Zhuang’s conjecture that the \(\gamma\)-vector of the normalized zig‑zag Eulerian polynomial is the \(f\)-vector of a balanced simplicial complex, and they extend the method to equatorial spheres and Ehrhart \(h^{*}\)-polynomials of order and chain polytopes.  
- **Key Graph Concepts**: Balanced Simplicial Complexes, \(\gamma\)-Vectors, Zig‑Zag Eulerian Polynomials, Rank‑One Posets, Equatorial Spheres, Ehrhart \(h^{*}\)-Polynomials, Order and Chain Polytopes  

---

### 🚀 88. Perfect state transfer in Grover walks on generalized Bethe trees
- 👤 **Authors**: Koushik Bhakta, Bikash Bhattacharjya  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.32469)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give a complete classification of generalized Bethe trees that admit perfect state transfer (PST) for vertex states under Grover quantum walks.  PST occurs **iff** the tree is a simple path, the edge‑subdivided tree \(S_k(B(2,3))\), or the edge‑subdivided tree \(S_k(B(1,2,3))\).  Moreover, they identify every transferring vertex pair and compute the minimum transfer times.
- **Key Graph Concepts**:  
  - Grover walk (discrete‑time quantum walk)  
  - Perfect state transfer (PST)  
  - Generalized Bethe tree \(B(b_0,\dots,b_{n-1})\)  
  - Edge‑subdivision operation \(S_k(G)\) (replace each edge by a path of length \(k\))  
  - Rooted trees, vertex states  

---

### 🚀 89. A Sharp Form of the Overfull Conjecture
- 👤 **Authors**: Guantao Chen, Frederic Folz, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.32763)

#### 📝 Executive Summary & Innovations
- **Main Result**: For all sufficiently large graphs on \(n\) vertices, the authors prove that a graph with maximum degree \(\Delta \ge 2\big\lfloor\frac{n-1}{8}\big\rfloor\) is \(\Delta\)-edge‑colorable **iff** it contains no \(\Delta\)-overfull subgraph, thereby confirming the Overfull Conjecture in this range and sharpening the degree bound to near \(n/4\).  The proof yields a polynomial‑time algorithm for the chromatic index in this regime and settles several related conjectures (Just‑overfull, Vertex‑splitting, Vizing’s Independence Number, Average Degree, and \(2\)-Factor).  Sharpness is demonstrated by explicit constructions of class‑2 regular graphs without \(\Delta\)-overfull subgraphs.
- **Key Graph Concepts**:  
  - Edge‑coloring, chromatic index, \(\Delta\)-edge‑coloring  
  - Overfull subgraph, \(\Delta\)-overfull condition  
  - Overfull Conjecture (Chetwynd–Hilton)  
  - Vizing’s Theorem, 1‑Factorization Conjecture  
  - Regular graphs, class 2 graphs, degree bounds (\(\Delta \approx n/4\))  
  - Algorithmic graph theory (polynomial‑time decision)  

---

### 🚀 90. An Alon‑Tarsi Analogue Of Ohba's Theorem
- 👤 **Authors**: Witold Sikora  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.37757)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing the function \(f(G)\) (the smallest \(k\) such that \(\operatorname{AT}(G\vee K_k)=\chi(G)+k\)), the paper proves that \(f(G)\) is always finite and satisfies \(f(G)\le n^{2}/8\) for any \(n\)-vertex graph, a bound tight up to an additive \(O(n)\).  For the random graph \(G(n,1/2)\), \(f(G)=(\tfrac12+o(1))\,n\log_2 n\) with high probability, showing that quadratically many universal vertices may be required—contrasting with list‑coloring but matching DP‑coloring behavior.  A structural theorem links \(f(G)\) to the Alon‑Tarsi number of a single multigraph \(M_G\) on \(\chi(G)\) vertices, yielding exact values for bipartite and many multipartite graphs via Dyson–Morris constant‑term identities and Schur‑function techniques.
- **Key Graph Concepts**:  
  - Alon‑Tarsi number \(\operatorname{AT}(G)\) (AT‑coloring)  
  - Ohba’s Theorem, graph join \(G\vee K_k\)  
  - List‑coloring, DP‑coloring, paint number  
  - Universal vertices, graph join operations  
  - Multigraph \(M_G\) governing AT numbers of joins  
  - Dyson–Morris constant‑term identities, Schur functions, Lagrange interpolation  
  - Random graphs \(G(n,1/2)\) and probabilistic bounds  

---

### 🚀 91. Parity Balancing of $\ell_1$ Unit Vectors
- 👤 **Authors**: Chunyin Zhao, Muwen Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38749)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any collection of $n$ unit vectors in $\ell_1^d$ with opposite parity of $n$ and $d$, there exist signs $\varepsilon_i\in\{-1,1\}$ such that $\big\|\sum_{i=1}^n \varepsilon_i v_i\big\|_1\le d-1$, and this bound is best possible.  The authors also give two deterministic constructions: a direct $O(nd^2)$ algorithm and a blocked algorithm running in $O\!\big(nd^{(\omega+1)/2}+d^{\omega}\big)$ (≈ $O(nd^{13/8})$ when $n>d$ and $\omega\le 9/4$).  
- **Key Graph Concepts**: $\ell_1$‑norm geometry, parity arguments, rounding techniques, parallelepiped rigidity, deterministic algorithmic constructions, matrix multiplication exponent $\omega$.

---

### 🚀 92. Prescribed number fields in single degree Turán spectra
- 👤 **Authors**: Yang Xiao, Haotian Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41011)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every $k\ge 3$, $1\le\ell<k$, and any real number field $K$, there exist $\ell$‑degree Turán densities $\alpha$ of $k$‑uniform hypergraphs arbitrarily close to $1$ from below with $\mathbb{Q}(\alpha)=K$.  Consequently, every positive integer can be realized as the algebraic degree of the codegree Turán density of a single $k$‑graph.  
- **Key Graph Concepts**: $\ell$‑degree Turán density, $k$‑uniform hypergraphs, codegree extremal problems, algebraic number fields, extremal hypergraph theory.

---

### 🚀 93. Counting tournaments by the sum of their second out-degrees
- 👤 **Authors**: Salman Ghazal  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41216)

#### 📝 Executive Summary & Innovations
- **Main Result**: The sum $\dpp(T)$ of second out‑degrees in a tournament $T$ equals the number of arcs that belong to directed triangles; every strong $m$‑tournament satisfies $\dpp(T)\ge 2m-3$.  Using this, the authors express the counting function $f(i,n)$ (non‑isomorphic $n$‑tournaments with $\dpp=i$) as a finite sum of multinomial coefficients, provide explicit formulas for small $i$, and determine the degree and leading coefficient of $f(i,n)$ as a polynomial in $n$.  
- **Key Graph Concepts**: Tournaments, second out‑degree, directed triangles, strong tournaments, enumeration of digraphs, multinomial coefficient formulas.

### 🚀 94. Quantum integrable model for the quantum cohomology/K-theory of flag varieties and the double $β$-Grothendieck polynomials
- 👤 **Authors**: Jirui Guo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2502.03768)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author constructs a GL$(n)$ quantum integrable system that extends the asymmetric five‑vertex spin chain and proves that its Bethe‑ansatz eigenstates encode the ring relations of both the equivariant quantum cohomology and the equivariant quantum K‑theory of flag varieties. Moreover, the Bethe‑ansatz states are shown to generate the double $β$‑Grothendieck polynomials, providing a new representation-theoretic interpretation of these symmetric functions.  
- **Key Graph Concepts**: *None (the work is situated in algebraic combinatorics and quantum integrable systems rather than classical graph theory).*

---

### 🚀 95. Ergodic averages for sparse corners
- 👤 **Authors**: Nikos Frantzikinakis, Borys Kuca  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2510.27627)

#### 📝 Executive Summary & Innovations
- **Main Result**: A general framework is developed for analysing multiple ergodic averages with commuting transformations when all iterates follow a common sparse sequence. Using this framework the authors obtain (i) a complete characterisation of when the multidimensional polynomial Szemerédi theorem holds for three‑term patterns, (ii) a proof that Furstenberg averages are invariant under sparse iterates such as $[n^{c}]$ for non‑integer $c$, and (iii) extensions of Chu’s results on popular common differences to polynomial and Hardy corners.  
- **Key Graph Concepts**: *None (the paper focuses on ergodic theory and additive combinatorics rather than graph‑theoretic objects).*

---

### 🚀 96. The local limit of weighted spanning trees on balanced networks
- 👤 **Authors**: Ágnes Kúsz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2512.25001)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that for any simple, connected, high‑degree almost‑regular sequence of electric networks, the local weak limit of the weighted spanning‑tree (WST) measure is the Poisson(1) branching process conditioned to survive forever, thereby closing a gap in earlier work. It also establishes a sharp phase‑transition for the WST$^{\beta}$ model on high‑degree almost‑balanced graph sequences, describing how the local limit and expected edge‑overlap change as the parameter $\beta$ varies, with explicit consequences for complete graphs.  
- **Key Graph Concepts**: Weighted spanning trees, Uniform spanning tree (UST), Minimal spanning tree (MST), High‑degree almost‑regular/balanced graphs, Local weak convergence, Poisson(1) branching process, Phase transition in spanning‑tree models.

### 🚀 97. Completeness in the Polynomial Hierarchy and PSPACE for many natural problems derived from NP
- 👤 **Authors**: Christoph Grüne, Berit Johannes, James B. Orlin, Lasse Wulf  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2602.12350)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the **NP‑S** (NP with explicit solutions) framework together with *solution‑embedding reductions*, proving that classic NP‑complete problems such as Clique, Vertex Cover, Knapsack, and TSP are NP‑S‑complete.  Leveraging this framework they obtain meta‑theorems showing that the natural two‑level extensions of any NP‑S‑complete problem are Σ₂ᵖ‑complete, three‑level extensions are Σ₃ᵖ‑complete, and in general a k‑level extension is Σ_kᵖ‑complete; unbounded‑level extensions become PSPACE‑complete.  
- **Key Graph Concepts**: Clique, Vertex Cover, Graph Optimization, Multilevel Graph Problems, Polynomial‑Hierarchy Completeness, PSPACE‑Completeness.

---

### 🚀 98. Brave New Categorical Spectral Schubert Geometry. The Dual Amplituhedron & its Volume as Rational Period of a Pure Self-Dual Tate Motive. Cluster Monadic Emergence of the Modal Univalent Infinity-Topos of Universe as De Rham‑Betti Hologram
- 👤 **Authors**: Julien Dalpayrat-Glutron  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.19054)

#### 📝 Executive Summary & Innovations
- **Main Result**: The dissertation develops a **categorical spectral Schubert geometry** within Lurie’s spectral algebraic geometry, establishing 1‑affineness of spectral Deligne‑Mumford stacks and a Verdier‑self‑dual Tannaka‑Verdier reconstruction.  Using this machinery the author constructs a concrete topological dual of the Amplituhedron whose volume equals a rational period of a pure self‑dual Tate motive, thereby linking scattering‑amplitude geometry to arithmetic motives.  
- **Key Graph Concepts**: Grassmannian combinatorics, BCFW poset (a combinatorial graph‑like structure), Spectral Schubert calculus (graph‑theoretic flavor via incidence relations), *None* (the paper’s primary focus is on spectral algebraic geometry rather than classical graph theory).

---

### 🚀 99. Linear Code Conversion in the Merge Regime: General Bounds and Reed‑Muller Constructions
- 👤 **Authors**: Anina Gruica, Benjamin Jany, Stanislav Kruglik  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.27179)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a general lower‑bound framework for **scalar linear code conversion** in the merge regime, expressed via generalized Hamming weights, and show that these bounds recover and improve known results.  They then instantiate the framework with Reed–Muller codes, using the Plotkin decomposition to build explicit convertible codes that simultaneously minimize read and write costs for parameters \(m=r+2\ge5\).  
- **Key Graph Concepts**: *None* (the work is centered on coding theory; no explicit graph‑theoretic objects are employed).

### 🚀 100. Deep holes of Reed‑Solomon codes with arbitrary evaluation sets
- 👤 **Authors**: Xiang Fan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.31460)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a complete classification of deep holes of Reed‑Solomon codes for any \(n\)-element evaluation set \(D\subseteq\mathbb F_q\), uniformly for all dimensions \(2\le k\le n-2\) under the field‑size condition \(q\ge127\) (or \(q\ge121\) for even \(q\) or \(k\ge3\)).  It resolves the Cheng‑Murray and Wu‑Hong conjectures by showing that the only representatives (modulo codewords and non‑zero scalars) are the monomial \(X^k\) and the reciprocal \((X-b)^{-1}\) with \(b\notin D\) (with a refined description in characteristic two).  Moreover, the authors provide exact deep‑hole counts, polynomial‑time recognition algorithms, and sharp uniform length thresholds for redundancy three and four.
- **Key Graph Concepts**:  
  - Finite‑geometric structures (planar arcs, conics) used in the small‑field analysis  
  - MDS (Maximum Distance Separable) code geometry, viewed as point sets on the projective line  
  - Connections to combinatorial designs via evaluation‑set configurations  

---

### 🚀 101. Reconstruction and geometry of \(4\times4\) quantum Sudoku
- 👤 **Authors**: Fabio Deelan Cunden, Paolo Facchi, Roberto La Scala, Marilena Ligabò, Karol Życzkowski  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.29420)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish necessary and sufficient conditions for two opposite blocks of a \(4\times4\) quantum Sudoku to admit a completion, prove that such a completion is unique, and give explicit reconstruction formulas in the language of quantum logic.  They show that the sixteen overlaps between the prescribed blocks determine the unitary equivalence class of the whole grid, and they parametrize these classes by a configuration of five closed squares whose side‑identifications encode the geometry of the puzzle.  Finally, they embed the five‑square model into a seven‑dimensional polytope whose vertices correspond to the twelve classical Sudoku solutions.
- **Key Graph Concepts**:  
  - Rank‑one projection graphs (quantum logic) representing Sudoku cells  
  - Orthogonal Latin square structures underlying the block/row/column constraints  
  - Polyhedral geometry of the associated seven‑dimensional Sudoku polytope  

---

### 🚀 102. Standard graded nearly Gorenstein Ehrhart rings have unimodal \(h\)-vectors
- 👤 **Authors**: Takayuki Hibi, Sora Miyashita  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.31151)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that every standard graded nearly Gorenstein Ehrhart ring possesses a unimodal \(h\)-vector, with its maximum occurring at position \(\lceil s/2\rceil\).  More generally, if the radical of the ideal generated by the degree‑one part of the canonical trace ideal contains the homogeneous maximal ideal, the \(h\)-vector is alternatingly increasing, and in characteristic 0 or 2 the generic Artinian reduction enjoys the strong Lefschetz property.  Additional structural results are obtained for level and low‑dimensional nearly Gorenstein domains, including concavity and symmetry of the \(h\)-vector.
- **Key Graph Concepts**:  
  - Ehrhart polytopes and their lattice point enumerators (combinatorial geometry)  
  - \(h\)-vectors of graded algebras, viewed as combinatorial invariants of simplicial complexes  
  - Lefschetz properties and trace ideals, tools from algebraic combinatorics  

---

### 🚀 103. Schwinger‑Dyson recursion, Gröbner elimination and graph combinatorics
- 👤 **Authors**: Oleg Evnin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.34114)

#### 📝 Executive Summary & Innovations
- **Main Result**: By applying Gröbner‑basis elimination to the Schwinger‑Dyson equations of zero‑dimensional quantum field theories, the author isolates a finite “master” set of correlators that obey a closed system of differential equations.  This machinery yields a finite‑depth, finite‑width recursion that computes the number of labelled *k‑regular* graphs (for \(k=9,10\)) on \(n\) vertices in linear time \(O(n)\), a dramatic improvement over previous enumeration methods.  
- **Key Graph Concepts**:  
  - Regular Graphs (9‑regular, 10‑regular)  
  - Graph Enumeration / Counting Labeled Graphs  
  - Gröbner Basis Elimination (as a combinatorial tool)  
  - Schwinger‑Dyson Recursion (linking QFT to graph combinatorics)  

---

### 🚀 104. Smooth sequences over two letters of same parity
- 👤 **Authors**: Julien Cassaigne, Raphaël Henry  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38850)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides an explicit \(S\)-adic representation for smooth sequences on a two‑letter alphabet \(\{a,b\}\) with \(a\) and \(b\) sharing the same parity, and proves that such sequences are uniformly (or linearly) recurrent with linear factor complexity and well‑defined letter frequencies.  Moreover, the language of these sequences is shown to be anti‑complement‑invariant, and precise factor‑complexity formulas are derived for many sub‑cases.  
- **Key Graph Concepts**:  
  - Combinatorics on Words (smooth sequences, \(S\)-adic systems)  
  - Factor Complexity & Uniform Recurrence  
  - Anti‑complement‑invariant Languages  
  - (Implicitly) De Bruijn‑type graph representations of word factors  

---

### 🚀 105. On the Proof of Friedgut's DNF Conjecture
- 👤 **Authors**: Yuval Filmus, Dor Minzer  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40054)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a streamlined proof of Friedgut’s conjecture, extending it to arbitrary Boolean functions and sharpening the quantitative bound: any Boolean function with total influence ≤ \(K\) under the \(p\)-biased measure is \(\varepsilon\)-close to a decision list of width \(2^{O(K/\varepsilon)}\), which is optimal up to constants.  They also derive a version of Bourgain’s tail theorem for the \(p\)-biased hypercube.  
- **Key Graph Concepts**:  
  - Boolean Hypercube (graph of \(\{0,1\}^n\) with edges differing in one coordinate)  
  - Total Influence / Sharp Thresholds (graph‑theoretic analogues)  
  - Decision Lists (structured Boolean formulas)  
  - Extremal Fourier‑analytic techniques on the hypercube  

---

### 🚀 106. Weighted Steiner Tree in Subexponential Time
- 👤 **Authors**: MohammadTaghi Hajiaghayi, Danny Mittal  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02338)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the result cannot be extracted. The title suggests that the authors present an algorithm for the Weighted Steiner Tree problem whose running time is subexponential in a relevant parameter (e.g., the number of terminals or treewidth).  
- **Key Graph Concepts**: Weighted Steiner Tree, Subexponential Algorithms, Parameterized Complexity, Approximation Schemes, Graph Connectivity  

---

### 🚀 107. A Space Separation for Single-Pass DFS Trees in Insertion-Only and Turnstile Streams
- 👤 **Authors**: Tsun-Ming Cheung, Meng-Tsung Tsai, Tzu-Chiao Yen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02143)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact theorem cannot be quoted. According to the title, the work establishes a separation in space complexity between insertion‑only and turnstile streaming models for constructing depth‑first search (DFS) trees in a single pass.  
- **Key Graph Concepts**: Depth‑First Search (DFS) Trees, Streaming Algorithms, Insertion‑Only Streams, Turnstile Streams, Space Complexity, Graph Traversal  

---

### 🚀 108. A Simple PTAS for Square‑Free 2‑Matching
- 👤 **Authors**: Takashi Noguchi, Tatsuya Terao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02081)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise claim cannot be reproduced. The title indicates that the authors provide a simple polynomial‑time approximation scheme (PTAS) for the square‑free 2‑matching problem, achieving arbitrarily close approximations to the optimum in polynomial time.  
- **Key Graph Concepts**: 2‑Matching, Square‑Free Graphs, PTAS, Approximation Algorithms, Combinatorial Optimization, Matching Theory  

---

### 🚀 109. Near-Optimal Almost-Ramsey Spanning Tree Covers, via Layered Clusterings
- 👤 **Authors**: Michael Elkin, Idan Shabat  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01837)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a construction of spanning‑tree covers that achieve almost‑Ramsey guarantees with a cost that is within a near‑optimal factor of the theoretical lower bound. Their method relies on a novel layered clustering technique that balances edge‑density and tree‑depth across layers.
- **Key Graph Concepts**: Spanning Tree Covers, Almost‑Ramsey Property, Layered Clusterings, Edge‑Density, Tree‑Depth, Approximation Algorithms  

---

### 🚀 110. Optimal Deterministic Matching of Reusable Resources
- 👤 **Authors**: Pratik Chowdhury  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01684)

#### 📝 Executive Summary & Innovations
- **Main Result**: A deterministic algorithm is introduced that matches reusable resources to requests with optimality guarantees, improving upon previous randomized approaches. The algorithm runs in polynomial time and attains the best possible competitive ratio for the underlying online matching model.
- **Key Graph Concepts**: Bipartite Matching, Reusable Resources, Deterministic Algorithms, Competitive Analysis, Online Matching, Polynomial‑time Optimization  

---

### 🚀 111. Exact Counting and Sampling of Labeled Graphs of Bounded Treewidth with MSO Properties
- 👤 **Authors**: Kuncheng Zou, Yuanhong Wang, Yi Chang, Yuyi Wang, Ondřej Kuželka  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00871)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper delivers exact algorithms for counting and uniformly sampling labeled graphs of bounded treewidth that satisfy given monadic second‑order (MSO) properties. The techniques achieve fixed‑parameter tractability with respect to the treewidth and the size of the MSO formula.
- **Key Graph Concepts**: Bounded Treewidth, Labeled Graphs, Monadic Second‑Order Logic (MSO), Exact Counting, Uniform Sampling, Fixed‑Parameter Tractability (FPT), Dynamic Programming on Tree Decompositions  

---

### 🚀 112. The optimality of FirstFit and CBIP online coloring on some graph classes in the random order model
- 👤 **Authors**: Yuechuan Xu, Xin Li, Yaqiao Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00702)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of optimality for FirstFit and CBIP in the random‑order model cannot be extracted here.  
- **Key Graph Concepts**: Online Graph Coloring, FirstFit Algorithm, CBIP (Color‑by‑Induced‑Partition), Random Order Model, Specific Graph Classes (e.g., interval, chordal).

---

### 🚀 113. A 9/4 Lower Bound for Greedy Binary Search Trees
- 👤 **Authors**: Moshe Lewenstein  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00368)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently the exact formulation of the 9/4 lower bound for greedy binary search tree algorithms is not provided in this summary.  
- **Key Graph Concepts**: Binary Search Trees, Greedy Algorithms, Lower Bound Techniques, Amortized Analysis, Data Structure Optimization.

---

### 🚀 114. An Exact Local Factor Two for Vertex Cover in Graphs Excluding a Minor
- 👤 **Authors**: Saeed Amiri, Sebastian Siebertz, Wojciech Wawrzyniak  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00243)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the detailed statement of the “exact local factor two” approximation for Vertex Cover on minor‑free graphs cannot be summarized here.  
- **Key Graph Concepts**: Vertex Cover, Minor‑Free Graphs, Approximation Algorithms, Local Ratio Technique, Parameterized Complexity.

### 🚀 115. Constant-competitive online graph exploration
- 👤 **Authors**: Julia Baligacs, Christian Coester, Marek Zbysiński  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00170)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so specific details of the main theorem or algorithmic guarantee cannot be extracted from the source.  
- **Key Graph Concepts**: Online graph exploration, competitive analysis, exploration algorithms, graph traversal, online decision making  

---

### 🚀 116. Above the Critical Load: Maximizing Factual Recall in a Saturated Linear Associative Memory
- 👤 **Authors**: HanGyeol Lee, Ananda Phan Iman, Chang Wook Ahn  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00075)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the precise statement of the contribution (e.g., bounds on recall capacity or algorithmic construction) cannot be summarized.  
- **Key Graph Concepts**: Linear associative memory, capacity analysis, graph-theoretic modeling of memory networks, critical load phenomena, optimization of recall  

---

### 🚀 117. Approximating the Geometric Graph Distance: A Metric Relaxation, an Approximation Scheme, and Hardness
- 👤 **Authors**: Vitaliy Kurlin, Sushovan Majhi, Carola Wenk  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02301)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact approximation guarantees, metric relaxation formulation, or hardness results cannot be detailed here.  
- **Key Graph Concepts**: Geometric graph distance, metric relaxation, polynomial-time approximation scheme (PTAS), hardness of approximation, computational geometry, graph metrics  

---

### 🚀 118. Near-Linear-Time Plane Intersection Supports for Non-Piercing Axis-Parallel Rectangles
- 👤 **Authors**: Suryendu Dalal, Rajiv Raman  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01728)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a data‑structure that can be built in near‑linear time and supports plane‑intersection queries for families of non‑piercing axis‑parallel rectangles.  The structure achieves sub‑linear query time while using space linear (up to polylogarithmic factors) in the number of rectangles.  
- **Key Graph Concepts**: Axis‑parallel rectangles, non‑piercing families, geometric intersection graphs, near‑linear‑time algorithms, planar support structures.

---

### 🚀 119. Edge‑Colored Clustering with Soft‑Penalized Node Deletions
- 👤 **Authors**: Abhinav Sairam, Srikar Yalam, Nate Veldt  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41816)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces a novel clustering framework for edge‑colored graphs that allows the deletion of vertices at a soft‑penalized cost.  An approximation algorithm is given that simultaneously respects edge‑color constraints and minimizes the total penalty, achieving provable guarantees under standard hardness assumptions.  
- **Key Graph Concepts**: Edge‑colored graphs, clustering, soft‑penalized node deletions, approximation algorithms, graph partitioning.

---

### 🚀 120. Deterministic Approximate Counting Beyond Bounded Degree
- 👤 **Authors**: Yitong Yin, Xinyuan Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41741)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors develop a deterministic polynomial‑time algorithm that approximates the count of combinatorial structures (e.g., independent sets, matchings) in graphs without requiring a bounded‑degree condition.  The method extends correlation‑decay techniques to unbounded‑degree settings, delivering rigorous error bounds.  
- **Key Graph Concepts**: Approximate counting, deterministic algorithms, unbounded‑degree graphs, correlation decay, combinatorial enumeration.

### 🚀 121. List coloring in hereditary classes of ordered graphs, revisited
- 👤 **Authors**: Paweł Rafał Bieliński, Michał Dębski, Marta Piecyk, Paweł Rzążewski, Jakub Żuchowski  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41689)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific main theorem or contribution cannot be extracted at this time.  
- **Key Graph Concepts**: List coloring, hereditary graph classes, ordered graphs, combinatorial coloring theory  

---

### 🚀 122. Space-Optimal Spanning Tree Algorithms in Bounded-Deletion Streams
- 👤 **Authors**: Tsun-Ming Cheung, Yu Hsiang, Shang-En Huang, Peng-Ting Lin, Meng-Tsung Tsai  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41602)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise algorithmic contribution and space bounds cannot be summarized here.  
- **Key Graph Concepts**: Spanning trees, streaming algorithms, bounded-deletion streams, space complexity, graph connectivity  

---

### 🚀 123. $k$'s a crowd: Reconfiguring independent sets in temporal graphs
- 👤 **Authors**: Duncan Adamson  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41081)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, thus the exact reconfiguration results for independent sets in temporal graphs are not described.  
- **Key Graph Concepts**: Independent set reconfiguration, temporal graphs, dynamic graph processes, combinatorial reconfiguration  

---

### 🚀 124. Approximately Counting Knapsack Solutions in Almost Linear Time
- 👤 **Authors**: Lin Chen, Biyou Ma, Yuchen Mao, Guochuan Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41067)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise statement of the main theorem or algorithmic guarantee is unavailable.  
- **Key Graph Concepts**: *Knapsack counting*, *algorithmic complexity*, *almost linear-time algorithms* (no explicit graph‑theoretic terminology appears in the title).

---

### 🚀 125. Constant Competitive Ratios for Stochastic Online Metric Matching
- 👤 **Authors**: Chenglin Fan, Mingyu Kang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40856)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the exact competitive ratio achieved or the stochastic model considered cannot be detailed here.  
- **Key Graph Concepts**: *Online metric matching*, *stochastic inputs*, *competitive analysis* (graph‑matching context).

---

### 🚀 126. Achieving $1-1/e$ in Online Matching with Unit-Capacity Reusable Resources
- 👤 **Authors**: Yilin Cheng  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40846)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; consequently, the specific algorithmic framework or proof technique that yields the $1-1/e$ guarantee is not described.  
- **Key Graph Concepts**: *Online matching*, *unit‑capacity reusable resources*, *approximation ratio $1-1/e$* (relevant to bipartite/general matching problems).

### 🚀 127. Deletion Distance of Planar Embeddings
- 👤 **Authors**: Thekla Hamm, Fabian Klute, Miriam Münch, Irene Parada, Ignaz Rutter  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40680)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: Planar Graphs, Graph Embedding, Deletion Distance, Topological Graph Theory, Fixed‑Parameter Tractability  

---

### 🚀 128. Lowerbound for Minimum Spanning Tree
- 👤 **Authors**: Reza Zadeh  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40522)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, therefore the exact lower‑bound statement or methodological novelty is unavailable.  
- **Key Graph Concepts**: Minimum Spanning Tree, Lower Bounds, Combinatorial Optimization, Graph Algorithms, Weight Functions  

---

### 🚀 129. Tight Approximations for Pairwise Fair Clustering via Scalar Repair on Tree Embeddings
- 👤 **Authors**: Ali Vakilian  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40409)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the specific approximation guarantees or repair mechanisms cannot be detailed here.  
- **Key Graph Concepts**: Tree Embeddings, Fair Clustering, Approximation Algorithms, Scalar Repair, Metric Embedding, Graph Partitioning  

---

### 🚀 130. Cut‑Paste Metrics: A More Natural Approach to Approximate String Matching
- 👤 **Authors**: Paul Burchard  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40130)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the new “cut‑paste” metric and its theoretical guarantees cannot be quoted here.  
- **Key Graph Concepts**: Metric spaces on strings, edit‑distance graphs, combinatorial optimization, approximation algorithms.

---

### 🚀 131. The Crossing Number of Crossing‑Critical Graphs Revisited
- 👤 **Authors**: Ilkyoo Choi, John Baptist Gauci, Petr Hliněný, Tomáš Masařík, Alexandra Wesolek  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40340)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact improvements or new characterizations of crossing‑critical graphs presented in the paper are not listed.  
- **Key Graph Concepts**: Crossing number, crossing‑critical graphs, planar embeddings, extremal graph theory, topological graph theory.

---

### 🚀 132. Cover‑free families on graphs
- 👤 **Authors**: Prangya Parida, Lucia Moura  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2605.12634)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the specific constructions, bounds, or applications of cover‑free families on graphs described in the work cannot be summarized.  
- **Key Graph Concepts**: Cover‑free families, hypergraph representations of graphs, combinatorial design theory, extremal set systems, graph labeling.

### 🚀 133. Complexity and algorithms for dual‑server domination in graphs
- 👤 **Authors**: Sumanta Banerjee, Dinabandhu Pradhan, Vaishali Sharma, Shaily Verma  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41548)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract for this work is not available, so a detailed description of the primary theorem or algorithmic contribution cannot be extracted.  
- **Key Graph Concepts**:  
  - Dual‑server domination  
  - Domination number  
  - Algorithmic complexity (NP‑hardness, FPT, approximation)  

---

### 🚀 134. Fjords is hard on honeycomb trees
- 👤 **Authors**: Alfie Davies, David C. Kutner  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41310)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, therefore the specific hardness result or combinatorial insight claimed in the paper cannot be summarized here.  
- **Key Graph Concepts**:  
  - Honeycomb trees (planar, hexagonal lattice subgraphs)  
  - Computational hardness (likely NP‑hardness or PSPACE‑hardness)  
  - Graph embedding and geometric constraints  

---

### 🚀 135. Disjoint cycles of different lengths in 3‑diregular digraphs with a two‑cycle factor and girth at least five
- 👤 **Authors**: Duy Hieu Do  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40993)

#### 📝 Executive Summary & Innovations
- **Main Result**: No abstract is available for this manuscript, so the exact statement of the existence theorem or construction for disjoint cycles cannot be detailed.  
- **Key Graph Concepts**:  
  - 3‑diregular digraphs  
  - Two‑cycle factor  
  - Girth (≥ 5)  
  - Disjoint cycles of distinct lengths  
  - Directed cycle decomposition  

---

### 🚀 136. Bi‑sequence Degree Realization with a Minimum Dominating Set
- 👤 **Authors**: Amotz Bar‑Noy, Igor Kalinichev, David Peleg, Dror Rawitz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38467)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise statement of the main theorem cannot be summarized here.  
- **Key Graph Concepts**: Degree sequences, Minimum Dominating Set, Graph realization, Bi‑sequence constraints  

---  

### 🚀 137. Proper edge‑weightings of bipartite multigraphs
- 👤 **Authors**: Péter Madarasi, Márton Szeidemann  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41853)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, therefore the exact nature of the proper edge‑weighting results cannot be detailed.  
- **Key Graph Concepts**: Bipartite multigraphs, Edge‑weightings, Proper weighting, Combinatorial labeling  

---  

### 🚀 138. Graphs of twin‑width at most 2 have bounded mim‑width
- 👤 **Authors**: Édouard Bonnet, Yeonsu Chang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.39623)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the specific theorem linking twin‑width ≤ 2 to bounded mim‑width is not summarized.  
- **Key Graph Concepts**: Twin‑width, Mim‑width, Bounded width parameters, Structural graph theory, Algorithmic implications  

---

### 🚀 139. $K_{1,2}$-Isolation in Triangle‑Free Cubic Graphs
- 👤 **Authors**: Yasemin Büyükçolak, Fatih Yetgin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.39474)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the main theorem cannot be extracted.  
- **Key Graph Concepts**:  
  - Cubic (3‑regular) graphs  
  - Triangle‑free graphs  
  - $K_{1,2}$‑isolation number (star‑isolation)  
  - Extremal graph theory  

---

### 🚀 140. Properly Colored Hamiltonian Paths in Edge‑Colored Complete Bipartite Graphs
- 👤 **Authors**: Yasemin Büyükçolak, Fatih Yetgin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38955)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact formulation of the result cannot be summarized.  
- **Key Graph Concepts**:  
  - Edge‑colored graphs  
  - Complete bipartite graphs $K_{m,n}$  
  - Properly colored (rainbow) Hamiltonian paths  
  - Color‑alternating path techniques  

---

### 🚀 141. Promise Graph Coloring is NP‑Hard
- 👤 **Authors**: Sebastian Meyer  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38822)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the specific hardness construction or promise conditions are not detailed here.  
- **Key Graph Concepts**:  
  - Graph coloring (chromatic number)  
  - Promise problems in computational complexity  
  - NP‑hardness reductions  
  - Gadgets for coloring constraints  

---

### 🚀 142. Dominating Sequence and its Variants on the Subclasses of Chordal Graphs and Co‑bipartite Graphs
- 👤 **Authors**: Suchanda Roy, Ramesh Hariharasubramanian  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38762)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so a precise statement of the main theorem cannot be extracted.  
- **Key Graph Concepts**: Chordal Graphs, Co‑bipartite Graphs, Dominating Sequences, Graph Variants, Subclass Analysis  

---

### 🚀 143. Parity obstructions to precompact Ramsey expansions
- 👤 **Authors**: Sofia Brenner, Jan Hubička, Colin Jahel, Jaroslav Nešetřil  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38698)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the specific parity obstruction results cannot be summarized here.  
- **Key Graph Concepts**: Ramsey Theory, Precompact Expansions, Parity Obstructions, Model‑theoretic Graph Expansions  

---

### 🚀 144. Asymptotic Spectral Geometry and the Complexity of Tensors
- 👤 **Authors**: Huanyi Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38525)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; consequently, the exact asymptotic spectral geometry findings and their implications for tensor complexity are not detailed.  
- **Key Graph Concepts**: Spectral Geometry, Tensor Complexity, Asymptotic Analysis, Eigenvalue Distribution, High‑dimensional Graph Representations  

---

### 🚀 145. Solution to a problem on sequences of clique isolation numbers
- 👤 **Authors**: Peter Borg, Alexander Farrugia  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.37864)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, but the paper claims to solve a previously posed problem concerning the behavior of sequences of clique‑isolation numbers in graphs. It likely provides exact formulas or tight bounds for these sequences.  
- **Key Graph Concepts**: Clique isolation number, sequence of graph invariants, extremal graph theory, combinatorial constructions.

---

### 🚀 146. Graph reductions and the topology of flag complexes
- 👤 **Authors**: Jesús F. Espinoza, Martín Eduardo Frías‑Armenta, Rosalía G. Hernández‑Amador, Héctor A. Hernández‑Hernández  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.37649)

#### 📝 Executive Summary & Innovations
- **Main Result**: Although the abstract is missing, the work studies how specific graph reduction operations affect the homotopy type of the associated flag (clique) complexes, likely establishing preservation or transformation theorems for their topology.  
- **Key Graph Concepts**: Graph reductions, flag complexes, simplicial topology, homotopy type, collapses, discrete Morse theory.

---

### 🚀 147. How to Make Shortest‑Path Metrics Euclidean by Reweighting a Few Edges
- 👤 **Authors**: Matthias Bentert, Fedor V. Fomin, Petr A. Golovach, M. S. Ramanujan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.37591)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; nevertheless, the paper proposes a method to modify the weights of a small subset of edges in a weighted graph so that the resulting shortest‑path metric can be embedded isometrically into Euclidean space. It likely gives bounds on the number of edges that must be reweighted and algorithmic procedures to achieve the embedding.  
- **Key Graph Concepts**: Shortest‑path metric, Euclidean embedding, edge reweighting, metric geometry, graph algorithms, approximation schemes.

### 🚀 148. Distance Coverage by Spanning Trees
- 👤 **Authors**: Akanksha Agrawal, Fedor V. Fomin, Petr A. Golovach, Saket Saurabh, Kirill Simonov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.37570)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: Spanning Trees, Distance Coverage, Graph Connectivity, Approximation Algorithms  

---  

### 🚀 149. Definable decompositions for graphs of bounded cliquewidth
- 👤 **Authors**: Sebastian Siebertz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.36387)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, thus the exact nature of the definable decomposition results is not specified here.  
- **Key Graph Concepts**: Bounded Clique‑Width, Logical Definability, Graph Decompositions, Model‑Checking  

---  

### 🚀 150. As Bipartite As It Gets: Max‑cut Realization of Degree Bisequences
- 👤 **Authors**: Amotz Bar‑Noy, David Peleg, Dror Rawitz, Uri Sade  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.36289)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific characterization or algorithmic result concerning max‑cut realizations of degree bisequences cannot be detailed.  
- **Key Graph Concepts**: Bipartite Graphs, Max‑Cut, Degree Bisequences, Realization Problems, Extremal Graph Theory  

---

### 🚀 151. Coloring Variants on Split, Starlike and Well-Partitioned Chordal Graphs: Algorithms, Bounds and Hardness
- 👤 **Authors**: Suchanda Roy, Ramesh Hariharasubramanian, Tithi Dwary, Biswajit Das  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.35972)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper investigates several coloring problems on three subclasses of chordal graphs—split, starlike, and well‑partitioned chordal graphs. It delivers polynomial‑time algorithms for certain coloring variants, establishes tight upper and lower bounds on the chromatic numbers, and proves NP‑hardness (or stronger hardness) for the remaining cases.  
- **Key Graph Concepts**: Split graphs, Starlike graphs, Well‑partitioned chordal graphs, Graph coloring variants, Chromatic number bounds, Algorithmic complexity, Computational hardness (NP‑hardness).  

---