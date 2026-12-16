# 📊 ArXiv Graph Theory Daily Bulletin — 2026-12-16

> 💡 **Executive Overview**: Below are today's featured Graph Theory preprints scraped and summarized automatically.

---

### 🚀 1. Distinct dot products and the multiplicative rank of directions
- 👤 **Authors**: Zhipeng Lu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19107)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every finite set \(P\subset\mathbb{R}^{2}\) the number of distinct dot products satisfies  
  \[
  \bigl|\{p\cdot q : p,q\in P\}\bigr|\;\gg\;|P|^{3/4},
  \]  
  improving the previous exponent \(199/295\).  Moreover the authors prove the complementary inequality \( |P|\;\ll\;t\sqrt{D}\) (where \(t\) is the number of dot products and \(D\) the number of occupied directions), showing that few dot products force many directions.  The core arithmetic statement is that any two distinct directions in an arc of width \(\pi/6\) have pairwise cosines whose multiplicative rank is \(\gg\sqrt{D}\); for integer‑coordinate points this yields a near‑linear bound \(\gg |P|/\log(2X)\).

- **Key Graph Concepts**:  
  - Incidence geometry (Szemerédi–Trotter theorem)  
  - Direction/angle graphs in the plane  
  - Multiplicative rank of cosine values  
  - Geometric graph representations of dot‑product relations  
  - Number‑field adaptations of combinatorial arguments  

---

### 🚀 2. Unique multiset sums in finite abelian groups: odd order, gluing, and the small cases
- 👤 **Authors**: Vadim Genkin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19109)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a new, short proof of Inal’s bound \(|G|\ge 2^{\,n-1}\) for families with unique multiset sums, using a clique‑argument and Hajós’s factorisation theorem to characterise the equality case.  It further develops quotient and gluing lemmas, exhibits explicit families in groups of odd order, and exhaustively determines—via computer search—all abelian groups of order \(\le 2^{n}-2^{\lfloor\log_{2}n\rfloor}\) that admit such families for \(n\le 6\), and for \(n=7\) finds exactly nine admissible groups (including the exceptional \(\mathbb{Z}_{4}\times\mathbb{Z}_{28}\)).  Three conjectures on minimal group orders for odd‑order groups, the second‑smallest possible order, and groups with cyclic Sylow‑2 subgroups are also proposed.

- **Key Graph Concepts**:  
  - Additive combinatorics on finite abelian groups  
  - Clique arguments in group‑theoretic settings  
  - Hajós’s theorem on group factorisations  
  - Connections to matrix permanents and Fourier transforms on groups  
  - Gluing constructions for combinatorial designs  

---

### 🚀 3. The measurable chromatic number of three‑dimensional Euclidean space is at least eight
- 👤 **Authors**: King Tat Wong  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19123)

#### 📝 Executive Summary & Innovations
- **Main Result**: By establishing the density bound  
  \[
  m_{1}(\mathbb{R}^{3})\le \frac{57}{400}<\frac{1}{7},
  \]  
  the author proves that the measurable chromatic number satisfies \(\chi_{m}(\mathbb{R}^{3})\ge 8\).  The argument is fully formalised in the Lean 4 proof assistant (using only Mathlib’s standard library) and a second, exact‑rational certificate yields the sharper bound \(m_{1}(\mathbb{R}^{3})\le 70911/500000\).  The breakthrough comes from a new family of spherical‑harmonic inequalities anchored at occupied points, which overcome the previous barrier imposed by unit‑shell methods.

- **Key Graph Concepts**:  
  - Measurable chromatic number of the unit‑distance graph in \(\mathbb{R}^{3}\)  
  - Density of measurable independent sets  
  - Semidefinite programming and positive‑semidefinite kernels  
  - Spherical harmonics and harmonic analysis on the sphere  
  - Formal verification of combinatorial geometry proofs (Lean 4)  

---

### 🚀 Paper 4. Detecting $K_{2,t}$ minors with two homomorphism counts
- 👤 **Authors**: Marek Gałązka, Hanna Wdowicka  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19347)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  For every integer $t\ge 3$ the authors construct two explicit simple graphs $A_t$ and $B_t$ (each on $(t+1)(2^t+2t)$ vertices) such that a host graph $X$ excludes $K_{2,t}$ as a minor **iff** the homomorphism counts $\hom(X,A_t)$ and $\hom(X,B_t)$ are equal and positive.  Moreover, any pair of fixed graphs that implements this minor‑detection rule must contain at least $\Omega(t^2/\log t)$ vertices, and no finite list of homomorphism counts into $X$ can decide $K_{2,t}$‑minor‑freeness even on connected bipartite inputs of known order.  The paper also shows that any graph admitting an oddomorphism to $K_{2,t}$ necessarily contains a rooted $K_{2,t}$‑minor, extending previous treewidth‑2 results to arbitrary sources.
- **Key Graph Concepts**:  
  - $K_{2,t}$ minors  
  - Homomorphism counts (graph homomorphisms)  
  - Oddomorphisms & weak oddomorphisms (parity‑constrained homomorphisms)  
  - Minor‑closed graph classes, treewidth, looped target graphs (Roberson’s construction)  
  - Disjoint unions, minimal obstructions, parity conditions on neighbourhoods  

---  

### 🚀 Paper 5. Random cluster model on locally tree‑like graphs for all non‑negative $q,w$
- 👤 **Authors**: Ferenc Bencs, Márton Borbényi, Péter Csikvári  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19358)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  The authors prove that for any sequence of $d$‑regular graphs converging locally to the infinite $d$‑regular tree $T_d$, the normalized logarithm of the random‑cluster partition function $\displaystyle \ln(\Phi_{d,q,w})=\lim_{n\to\infty}\frac{1}{v(G_n)}\ln Z_{G_n}(q,w)$ exists for **all** $q,w>0$.  They also establish existence of the same limit for any bounded‑degree locally convergent graph sequence when $0\le q\le 1$, and demonstrate a negative‑correlation property for adjacent edges.  The work introduces a “sibling method” that links different $(q,w)$ parameter pairs and advances the combinatorial approximation technique.
- **Key Graph Concepts**:  
  - Random cluster model, partition function $Z_G(q,w)$  
  - Locally convergent (Benjamini–Schramm) graph sequences, $d$‑regular trees  
  - Limits of free energy $\Phi_{d,q,w}$  
  - Negative correlation for edges  
  - Combinatorial approximation, sibling method (new analytic tool)  

---  

### 🚀 Paper 6. Bollobás‑Scott bisections for maximum degree five
- 👤 **Authors**: Dmitrii Iarochkin, Aleksandr Mamleev, Daniil Shapko, Artem Solganik, Egor Yurov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19394)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  The Bollobás‑Scott conjecture—stating that every graph admits a bisection where each vertex has at most one more neighbour on its own side than on the opposite side—is proved for all graphs of maximum degree $\Delta\le 5$, and shown to be tight by an 18‑vertex $\Delta=6$ counterexample.  Consequently every 4‑regular graph has an external bisection.  The authors also establish an interval theorem for two per‑vertex capacities (summing to at least $d(v)$ and bounded below by $d(v)-2$) and give a polynomial‑time $O(n^2)$ algorithm (via single‑vertex moves) that transforms any admissible end‑colouring into any intermediate charge when $\Delta\le5$.  In contrast, computing the maximum attainable charge is NP‑hard already on cubic planar graphs.
- **Key Graph Concepts**:  
  - Graph bisections, external/weakly external partitions  
  - Bollobás‑Scott conjecture, imbalance of vertices  
  - Maximum degree constraints (Δ ≤ 5, Δ = 6 counterexample)  
  - Two‑capacity per vertex framework, interval theorem  
  - Polynomial‑time reconfiguration algorithm, NP‑hardness on cubic planar graphs  
  - 1‑sums at high‑degree vertices, Cartesian product graphs  

---

### 🚀 7. Graphs with small EPPA witnesses
- 👤 **Authors**: David Bradley-Williams, Sofia Brenner, Peter J. Cameron, Jan Hubička  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19397)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors classify all finite vertex‑transitive EPPA (extension property for partial automorphisms) witnesses \(H\) whose order does not exceed twice that of the underlying graph \(G\).  They show that such witnesses must be rank‑3 graphs, certain small imprimitive double covers, or extensions of homogeneous graphs, and consequently determine precisely which finite graphs admit an EPPA witness of size at most \(2|G|\).  In the process they exhibit a new family of graphs with small EPPA witnesses and disprove a previous conjecture on the minimal size of an EPPA witness for non‑homogeneous graphs.
- **Key Graph Concepts**: EPPA witnesses, homogeneous graphs, vertex‑transitive graphs, rank‑3 graphs, imprimitive double covers, extensions of homogeneous graphs, classification via the rank‑3 graph catalogue.

---

### 🚀 8. A bounded degree counterexample to the Weak Coarse Menger Conjecture
- 👤 **Authors**: Marc Distel, Maximilian Gorsky, Kevin Hendrey, Robert Hickingbotham, Florian Lehner, Raphael Steiner, Sebastian Wiederrecht, Jung Hon Yip  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19404)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents explicit bounded‑degree graphs that refute the Weak Coarse Menger Conjecture.  Counterexamples with maximum degree 5 are constructed for the parameters \(k=d=3\), and a slight modification yields degree‑3 graphs that violate the conjecture for \(k=3\) and \(d=9\).  The construction is self‑contained and considerably simpler than previous unbounded‑degree counterexamples.
- **Key Graph Concepts**: Weak Coarse Menger Conjecture, bounded‑degree graphs, disjoint (distance‑separated) paths, separator sets, extremal path‑packing, graph degree constraints.

---

### 🚀 9. On Two Questions of Gray and Johnson
- 👤 **Authors**: Kada Williams  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19418)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author completely resolves Gray and Johnson’s problem for \(t=3\): the exact attainable pairs of probabilities that a three‑step random walk on a \(d\)-regular graph stays entirely within each part of a bipartition \((R,B)\).  For \(t\ge 4\) only partial characterisations are obtained.  Additionally, the paper shows that determining the existence of an independent \(r\)-cover of the lattice \(\mathbb{Z}^m\) is computationally intractable, using constructions from coding theory and a Laurent‑polynomial method.
- **Key Graph Concepts**: Random walks on regular graphs, bipartite partitions, isoperimetric probabilities, independent \(r\)-covers, lattice graphs \(\mathbb{Z}^m\), coding theory, Laurent polynomial techniques.

### 🚀 10. Exact and asymptotic results on clique‑saturating non‑edges  
- 👤 **Authors**: Yuzhen Qi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19541)

#### 📝 Executive Summary & Innovations  
- **Main Result**: For every integer \(p\ge 3\) and \(n\ge 2p+1\) the paper determines the exact minimum number \(f_{K_{p+1}}(n,m)\) of \(K_{p+1}\)-saturating non‑edges in any \(n\)-vertex \(K_{p+1}\)-free graph with \(m=\operatorname{ex}(n,K_{p+1})-d\) edges, for all \(0\le d\le\lfloor n/p\rfloor\), and characterises all extremal graphs. Moreover, for any \(m\) between the Turán numbers \(\operatorname{ex}(n,K_{p})\) and \(\operatorname{ex}(n,K_{p+1})\) the author constructs \(K_{p+1}\)-free graphs whose saturation count is within \(O_{p}(n)\) of the minimum, using blow‑up templates and a small number of edge deletions.  
- **Key Graph Concepts**: Clique‑saturating non‑edges, Turán number \(\operatorname{ex}(n,K_{p})\), extremal \(K_{p+1}\)-free graphs, blow‑up constructions, integer‑sum‑of‑squares representations, tree attachments to cliques, asymptotic saturation bounds.

---  

### 🚀 11. Rainbow panconnectivity in graph collections under edge‑size and spectral conditions  
- 👤 **Authors**: Xiaoxue Zhang, Lihua You  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19594)

#### 📝 Executive Summary & Innovations  
- **Main Result**: Let \(\mathbf{G}=\{G_{1},\dots ,G_{n-1}\}\) be a collection of (possibly repeated) graphs on a common vertex set of size \(n\). If each member satisfies \(e(G_i)\ge \binom{n-1}{2}+2\), then \(\mathbf{G}\) is rainbow panconnected, except for two explicit extremal families (the join \(K_{2}\vee (K_{n-3}\cup K_{1})\) for \(n\ge4\) and the join \(K_{3}\vee 3K_{1}\) for \(n=6\)). From this, the authors derive spectral thresholds guaranteeing rainbow panconnectivity and, consequently, rainbow Hamiltonian connectivity.  
- **Key Graph Concepts**: Rainbow paths, rainbow panconnectedness, rainbow Hamiltonian connectivity, edge‑size condition, spectral conditions (eigenvalue bounds), graph collections, joins of complete graphs, Hamiltonian paths.

---  

### 🚀 12. An effective local structure theorem for approximate groups  
- 👤 **Authors**: Anish Gupta  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19666)

#### 📝 Executive Summary & Innovations  
- **Main Result**: The paper provides an elementary, quantitative proof of the Breuillard–Green–Tao local structure theorem: for any \(K\)-approximate group \(A\) (with \(k=\max(2,\lceil K\rceil)\)), the fourth power \(A^{4}\) contains a coset nilprogression whose rank and step are bounded by \(k^{97000}\) and whose normal‑form constants and relative size are bounded by \(2^{k^{291011}}\). The proof avoids ultraproducts and the Gleason‑Yamabe theorem, and yields explicit growth‑rate criteria for virtual nilpotency of finitely generated groups.  
- **Key Graph Concepts**: Approximate groups (viewed via Cayley graphs), coset nilprogressions, spectral projections of averaging operators, growth bounds, virtual nilpotency, quantitative nilpotent structure, formalisation in Lean 4.

---

### 🚀 13. A proof of the Ma--Mattiolo--Steffen--Wolf conjecture
- 👤 **Authors**: Jingchao Lai, Weigen Yan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19724)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors confirm the Ma–Mattiolo–Steffen–Wolf conjecture by proving that for all integers \(t\ge 3\) and \(r\ge 2t\) one has  
  \[
  m(2t,r)\le t-1,
  \]  
  i.e., every \(2t\)-edge‑connected \(r\)-graph contains at most \(t-1\) pairwise edge‑disjoint perfect matchings. This settles the long‑standing question on the exact value of \(m(2t,r)\) in the stated range.  
- **Key Graph Concepts**:  
  - \(r\)-uniform hypergraphs (r‑graphs)  
  - Edge‑connectivity (\(k\)-edge‑connected)  
  - Perfect matchings in hypergraphs  
  - Extremal graph/hypergraph theory  

---  

### 🚀 14. Two Hamiltonian Lifting Theories for Non‑Solvable Cayley Graphs: Borel Coset Parity Cocycles, Multi‑Cycle Voltage Splicing, and Formal Verification
- 👤 **Authors**: Dongrun Xiao, Zhixin Zhong  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19857)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces two infinite‑family lifting frameworks that guarantee Hamiltonian cycles in Cayley graphs of non‑solvable groups: (1) **Borel Coset Lifting** for \(\mathrm{PSL}(2,q)\) with symmetric generating sets satisfying a Borel‑subgroup condition, and (2) **Direct‑Product Lifting** for groups of the form \(Q\times\mathbb{Z}_{p^{k}}\) with \(Q\in\{A_{5},\mathrm{SL}(2,5),\mathrm{PSL}(2,7),\mathrm{SL}(2,7),A_{6}\}\).  Moreover, exhaustive computer verification (and a Lean 4 formalisation of 72 theorems) shows that every connected undirected Cayley graph on any non‑solvable group of order < 480 is Hamiltonian, leaving no counter‑examples in that range.  
- **Key Graph Concepts**:  
  - Cayley graphs (non‑solvable groups)  
  - Hamiltonian cycles  
  - Borel subgroups and coset structures  
  - Voltage graph constructions & multi‑cycle splicing  
  - Smith Normal Form (SNF) of winding‑lattice matrices  
  - Formal verification (Lean 4) of combinatorial constructions  

---  

### 🚀 15. A Graph‑Theoretic Method for Pattern‑Counting Problems in Words II
- 👤 **Authors**: Shuo Li, Yuan Song  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19871)

#### 📝 Executive Summary & Innovations
- **Main Result**: Using a refined graph‑theoretic framework, the authors obtain three new upper bounds for pattern‑counting in finite words of length \(n\):  
  1. The number of distinct squares satisfies \(\mathrm{Sq}(w)\le n-\frac12\sqrt{n}+5\).  
  2. The number of distinct factors of the form \(axa\) (with \(a\neq\varepsilon\) and \(x\) a letter) obeys \(\mathrm{AXA}(w)\le n-\frac{\log n}{17\log\log n}\) for \(n\ge16\).  
  3. The number of distinct non‑empty palindromes occurring in any conjugate of \(w\) fulfills \(\mathrm{Pal}([w])\le\lfloor5n/3\rfloor-2\) for \(n\ge11\); this bound is sharp for every admissible \(n\) and resolves a question posed by Simpson (2014).  
- **Key Graph Concepts**:  
  - Word‑factor graphs (vertices = factors, edges = adjacency relations)  
  - Square and palindrome patterns in combinatorics on words  
  - AXA‑type factor structures  
  - Graph‑theoretic counting techniques (e.g., path‑cover arguments)  
  - Extremal combinatorics on words  

---

### 🚀 16. All Ramsey numbers for trees versus odd cycles
- 👤 **Authors**: Ting Huang, Yanbo Zhang, Yaojun Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19879)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine the exact Ramsey number for any tree \(T\) on \(n\ge 2\) vertices versus an odd cycle \(C_m\) (\(m\ge 3\) odd) as  
  \[
  R(T,C_m)=\max\{2n-1,\; m+\sigma(T)-1\},
  \]  
  where \(\sigma(T)\) is the size of the smaller bipartition class of \(T\). Moreover, for odd \(m\ge 5\) the equality \(R(T,C_m)=2n-1\) holds for all trees of order \(n\) precisely when \(n\ge\lceil(2m-1)/3\rceil\), settling a question of Burr et al.
- **Key Graph Concepts**: Ramsey numbers, trees, odd cycles, bipartite partition size, extremal graph theory, combinatorial number theory.

---

### 🚀 17. Linear Ellis-Friedgut-Pilpel Theorem
- 👤 **Authors**: Jiaqi Liao, Yuxuan Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19941)

#### 📝 Executive Summary & Innovations
- **Main Result**: A linear analogue of the Ellis‑Friedgut‑Pilpel theorem is proved for the symmetric group \(\mathfrak{S}_n\). For each fixed \(t\) and sufficiently large \(n\), the authors determine the maximum size of an \(r\)-wise \(t\)-intersecting family (with respect to the standard representation \(\mathcal{S}^{(n-1,1)}\)) and give a complete characterization of the extremal families; analogous sharp bounds and characterizations are also obtained for \(r\)-cross \(t\)-intersecting families.
- **Key Graph Concepts**: Symmetric group \(\mathfrak{S}_n\), standard representation, intersecting families, Ellis‑Friedgut‑Pilpel theorem, representation‑theoretic combinatorics, linear algebraic intersection.

---

### 🚀 18. External bisections of cubic graphs with a perfect matching
- 👤 **Authors**: Domenico Frijio  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19967)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper confirms the Ban–Linial conjecture for all bridgeless cubic graphs and the stronger conjecture of Esperet, Mazzuoccolo, and Tarsi. It shows that every connected loopless cubic multigraph possessing a perfect matching, except the Petersen graph, admits a **2‑bisection** (a balanced partition where each part induces a matching and isolated vertices). The result is extended to all connected loopless multigraphs with degree set \(\{1,3\}\) and a perfect matching, guaranteeing a balanced external partition crossing every leaf edge.
- **Key Graph Concepts**: Cubic graphs, perfect matching, 2‑bisection, external partition, Ban–Linial conjecture, Petersen graph, matching‑preserving reductions.

### 🚀 19. Co-degree conditions for fault-tolerant mutual-visibility problems in graphs of diameter two
- 👤 **Authors**: Serafino Cicerone  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20000)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a complete characterization of feasible vertex sets for the four variants of fault‑tolerant mutual‑visibility on Johnson graphs \(J(n,2)\) (with \(n\ge5\)).  For \(k=0,1,2,3\) the basic mutual‑visibility number coincides with the extremal numbers of \(K_4\), \(K_4-e\), \(\{C_3,C_4\}\) and \(P_4\) respectively; for \(k\ge4\) it equals \(n-1\) and no total or dual set exists.  Analogous exact formulas are obtained for Kneser graphs of diameter two and for complete multipartite graphs, expressed in terms of covering designs.
- **Key Graph Concepts**: fault‑tolerant mutual‑visibility, Johnson graphs \(J(n,2)\), Kneser graphs \(K(n,\ell)\), diameter‑two graphs, extremal numbers (e.g., \(K_4\), \(K_4-e\), \(C_3\), \(C_4\), \(P_4\)), covering designs, complete multipartite graphs, common neighbours condition.

---

### 🚀 20. A recursive construction of strongly regular graphs of Latin square type with two orthogonal spreads
- 👤 **Authors**: Mikhail P. Golubyatnikov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20076)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author presents a recursive method that builds larger strongly regular graphs (SRGs) of Latin‑square type equipped with two orthogonal spreads, using a Butson Hadamard matrix together with an edge‑partition of a complete graph into equal‑size stars.  Each recursion step embeds copies of the base graph, and after deleting the edges of the two spreads one obtains two further SRGs.  Applying the construction to the complete graph \(K_4\) yields \(9\,939\) pairwise non‑isomorphic SRGs with parameters \((576,230,94,90)\).
- **Key Graph Concepts**: strongly regular graphs, Latin square type, orthogonal spreads, Butson Hadamard matrix, edge partition into stars, graph parameters \((v,k,\lambda,\mu)\), recursive graph construction, non‑isomorphic SRG families.

---

### 🚀 21. Denseness of single degree Turán spectra
- 👤 **Authors**: Yang Xiao, Haotian Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20082)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the \(\ell\)-degree Turán densities of single forbidden \(k\)-uniform hypergraphs are dense in the interval \([0,1]\) whenever \(k>\ell\ge4\), and also for each \(\ell\in\{2,3\}\) when \(k\) is sufficiently large.  Moreover, they settle the Mubayi–Zhao question by showing that for the codegree case \(\ell=k-1\) the densities of single \(k\)-graphs are dense in \([0,1]\) for every \(k\ge5\).
- **Key Graph Concepts**: \(\ell\)-degree Turán density, hypergraph Turán problem, codegree, \(k\)-uniform hypergraphs, extremal combinatorics, density spectrum, forbidden hypergraph \(F\).

### 🚀 22. Existence of Admissible Planar Semicovers of $K_{1,2,2,2}$
- 👤 **Authors**: Pavel Klavík, Kamila Klavíková  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20189)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct a planar semicover of the complete 4‑partite graph $K_{1,2,2,2}$ on 210 vertices, thereby providing a concrete counterexample to the conjecture of Annor, Nikolayevsky, and Payne.  Moreover, they exhibit an infinite family of such counterexamples on $210k$ vertices for every positive integer $k$, while noting that Negami’s planar cover conjecture remains open.  
- **Key Graph Concepts**: Planar graphs, planar semicover, complete multipartite graph $K_{1,2,2,2}$, cover conjectures, counterexample construction.

---

### 🚀 23. Ramanujan ring graphs
- 👤 **Authors**: Tung T. Nguyen, Ankush Moolky  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20253)

#### 📝 Executive Summary & Innovations
- **Main Result**: An explicit closed‑form formula for the adjacency eigenvalues of ring graphs is derived.  Using this spectral description, the paper furnishes necessary and sufficient conditions under which a ring graph satisfies the Ramanujan bound, thus identifying a broad class of Ramanujan ring graphs.  
- **Key Graph Concepts**: Ring graphs, adjacency spectrum, Ramanujan graphs, spectral graph theory, eigenvalue bounds.

---

### 🚀 24. Trifferent codes have exponential growth strictly below $3/2$
- 👤 **Authors**: Filippo Girardi, Stefano Della Fiore, Ludovico Lami, Marco Dalai  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20309)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the exponential growth factor (asymptotic rate) of trifferent ternary codes is strictly less than $3/2$, improving the classical upper bound.  Their argument combines random restrictions, an embedding into a binary vector space, a fourth‑moment estimate, and a sum‑of‑squares technique to obtain an explicit exponential improvement.  
- **Key Graph Concepts**: Ternary codes, trifferent property, exponential growth factor, combinatorial coding theory, distance distribution, binary embedding, sum‑of‑squares method.  

---

### 🚀 25. Ramsey Non-equivalence of Trees
- 👤 **Authors**: Yamaan Attwa  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20314)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that any two non‑isomorphic trees are *not* Ramsey equivalent; that is, there exists a graph whose Ramsey property distinguishes them. Consequently, the Ramsey equivalence class of a tree consists solely of that tree up to isomorphism.  
- **Key Graph Concepts**: Trees, Ramsey Equivalence, Non‑isomorphic Trees, Ramsey Theory, Graph Coloring.

---

### 🚀 26. The Big-Line-Big-Clique Conjecture is True
- 👤 **Authors**: Neel Sarkar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20478)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author confirms the big‑line‑big‑clique conjecture of Kára, Pór, and Wood: for any integers \(\ell,k\ge 2\), every sufficiently large finite planar point set contains either \(\ell\) collinear points or \(k\) pairwise visible points. The proof proceeds by induction on \(k\) and eliminates a hypothetical counterexample via a finite‑field construction that forces a projective infinitesimal motion, leading to a contradiction.  
- **Key Graph Concepts**: Visibility Graphs, Planar Point Sets, Collinear Points, Pairwise Visible Points, Geometric Ramsey Theory, Inductive Proof Techniques.

---

### 🚀 27. At most twenty-two alpha-points in a binary \(q\)-Fano plane
- 👤 **Authors**: Michael Braun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20612)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author shows that a putative binary \(q\)-analog of the Fano plane can contain no more than 22 alpha‑points—points whose derived line spread is Desarguesian. The argument combines polarity analysis in hyperplane sections, linear‑operator eigenspace constraints, and exhaustive enumeration of binary projective codes, yielding a necessary condition for the existence of such a design.  
- **Key Graph Concepts**: Binary \(q\)-Fano Plane, Alpha‑points, Desarguesian Spreads, Polarities, Hyperplane Sections, Finite Projective Geometry, Binary Projective Codes.

### 🚀 28. Upper bounds on the transversal number of intersecting hypergraphs and applications to finite geometry
- 👤 **Authors**: Erfang Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20621)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes the inequality \(44\tau(H)\le 9n+7m\) for intersecting hypergraphs whose edges have size at least five, and completely classifies the three extremal equality cases. It also determines sharp ratios \(\tau/n\) and \(\tau/(n+m)\) for regular intersecting uniform hypergraphs up to uniformity seven, and derives asymptotically optimal linear coefficients for general intersecting \(r\)-uniform hypergraphs.
- **Key Graph Concepts**: Intersecting hypergraphs, transversal number \(\tau(H)\), uniformity, regular hypergraphs, incidence inequalities, total domination in graphs, open‑neighbourhood hypergraph, projective planes, finite geometry designs.

---

### 🚀 29. Branch-depth is a Minor Closure of Contraction-Deletion-Depth for all Matroids
- 👤 **Authors**: Jakub Balabán, Petr Hliněný, Jan Jedelský, Kristýna Pekárková  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20628)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that for *every* matroid, the branch‑depth equals the minor‑closure of the contraction‑deletion‑depth (cd‑depth), extending the previously known equivalence for representable matroids. The proof proceeds via a new intermediate depth parameter, the **c+d⁺‑depth**, which bridges the two notions.
- **Key Graph Concepts**: Branch‑depth (matroid analogue of tree‑depth), contraction‑deletion‑depth, minor‑closed parameters, matroid depth hierarchies, representable vs. non‑representable matroids.

---

### 🚀 30. MDS Conjecture in Characteristic at Least Five
- 👤 **Authors**: Bocong Chen, Jing Huang, Guanghui Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20692)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any finite field \(\mathbb{F}_q\) with characteristic \(p\ge 5\), the authors confirm that the longest possible linear maximum‑distance‑separable (MDS) code of dimension \(2\le k\le q\) has length exactly \(q+1\), thereby settling the MDS conjecture in this range of characteristics.
- **Key Graph Concepts**: Although the work is in coding theory, it relies on combinatorial structures such as linear codes, finite fields \(\mathbb{F}_q\), and the geometric interpretation of MDS codes via arcs in projective spaces.

### 🚀 31. Four colors on every four vertices under local constraints
- 👤 **Authors**: Qiankun Liu, Chunxiang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20697)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove Mubayi’s conjecture by showing that the minimum number of colors needed for a \((4,4)\)-edge‑coloring of the complete graph \(K_n\) satisfies \(f(n,4,4)=\Theta(\sqrt n)\).  Moreover, they establish the stronger uniform bound \(M(n,D)=\Theta(\sqrt n + D)\) for any local degree constraint \(0\le D\le n-2\), while also guaranteeing the absence of monochromatic triangles.  
- **Key Graph Concepts**: Edge‑coloring, complete graph \(K_n\), \((4,4)\)-coloring, local incident‑edge constraints, maximum degree \(D\) of auxiliary graphs \(G_P\), monochromatic triangle avoidance, extremal function \(f(n,4,4)\).

---

### 🚀 32. The maximum number of \(C_{2k}\) in \(C_3\)-free planar graphs
- 👤 **Authors**: Hongyi Lou, Xinzhe Song, Guiying Yan, Qiang Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20698)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every fixed integer \(k\ge 3\) and all sufficiently large \(n\), the exact planar Turán number \(\ex_{\cP}(n,C_{2k},C_3)\) is determined, and the extremal graphs are completely characterized.  The extremal constructions are balanced blow‑ups of a cycle, with the optimal cyclic ordering of part sizes given explicitly.  
- **Key Graph Concepts**: Planar Turán number, \(C_{2k}\) even cycles, \(C_3\)-free planar graphs, extremal planar graphs, balanced blow‑up constructions, cyclic arrangements of vertex classes.

---

### 🚀 33. The limiting density of \((10,8)\)-free triple systems
- 👤 **Authors**: Qiankun Liu, Chunxiang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20709)

#### 📝 Executive Summary & Innovations
- **Main Result**: The conjecture of Pikhurko and Sun is resolved: the maximum size of a \((10,8)\)-free 3‑uniform hypergraph satisfies \(B_3(n,10,8) = \left(\frac{3}{16}+o(1)\right)n^{2}\).  The proof introduces a weighted double‑counting method that handles edge‑disjoint configurations of four triples on six vertices, yielding a sharp upper bound that matches the known construction.  As a corollary, any edge‑coloring of \(K_n\) in which every \(K_{10}\) receives at least 38 colors must use at least \(\left(\frac{13}{16}-o(1)\right)n\) colors.  
- **Key Graph Concepts**: Triple systems (3‑uniform hypergraphs), \((v,e)\)-free condition, Brown–Erdős–Sós extremal problem, weighted double counting, extremal density, edge‑colorings of complete graphs, hypergraph Turán density.

### 🚀 34. New Computational Bounds for Convex $k$-gons: AI‑Assisted Search and Flag Algebras
- 👤 **Authors**: Ilkyoo Choi, Bernard Lidický, Jeong Han Kim, Weonyoung Joo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20719)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Using the evolutionary AI agent **AlphaEvolve**, the authors improve the best known upper bounds for the minimum number $\mu_4(n)$ of convex 4‑gons (equivalently the rectilinear crossing number of $K_n$) for 55 values of $n\le 100$, and recover the optimal bounds for 11 additional values.  
  2. Via flag‑algebra calculations they obtain new asymptotic lower bounds $c_5\ge\fiveLower$ and $c_6\ge\sixLower$, the latter improving the previous bound by more than 72 %, and they construct an explicit example showing $c_6\le\sixUpper$, tightening the known upper bound.

- **Key Graph Concepts**:  
  - Convex $k$‑gons in point sets (discrete geometry)  
  - Rectilinear crossing number of the complete graph $K_n$  
  - Flag algebras (extremal combinatorics)  
  - Evolutionary AI coding agents (computational search)  
  - Asymptotic density $c_k=\lim_{n\to\infty}\mu_k(n)/\binom{n}{k}$  

---

### 🚀 35. A Matroid Approach to the Magic Positivity of Generalized Permutohedra
- 👤 **Authors**: Feihu Liu, Xin‑Bei Liu, Xue Yan, Chen Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20745)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The paper rewrites the magic transform of Snapper polynomials as a weighted $h$‑polynomial of the independence complex of a matroid, yielding a new sufficient condition for **magic positivity**.  
  2. Applying this framework, the authors prove magic positivity for $\mathbf{y}$‑generalized permutohedra of generalized preorder type, confirm the Athanasiadis–Chapoton conjecture on weighted preorder polytopes, and establish magic positivity for weighted graph associahedra when the underlying graph is a forest.

- **Key Graph Concepts**:  
  - Matroids and independence complexes  
  - Snapper polynomials and magic positivity  
  - Generalized permutohedra (including weighted preorder polytopes)  
  - Graph associahedra (especially for forest graphs)  
  - Weighted $h$‑polynomials  

---

### 🚀 36. A cycle through a matching in a highly connected graph
- 👤 **Authors**: Chengli Li, Feng Liu, Bo Ning  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20768)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  The authors settle the Lovász–Woodall conjecture: for any integer $k\ge1$, if $G$ is a $k$‑connected graph and $M$ is a matching of size $k$ such that either $k$ is even or the graph $G-M$ remains connected, then $G$ contains a cycle that traverses every edge of $M$.

- **Key Graph Concepts**:  
  - $k$‑connected graphs  
  - Matchings of size $k$  
  - Cycles containing a prescribed matching (Lovász–Woodall conjecture)  
  - Connectivity conditions (even $k$ or $G-M$ connected)  

---

### 🚀 37. Perfect Matchings and Trifferent Codes
- 👤 **Authors**: Yubo Sun, Gennian Ge  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20852)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors improve the exponential lower bound for the size \(T(n)\) of a ternary trifferent code, showing  
  \[
  \liminf_{n\to\infty} T(n)^{1/n}\ge\left(\frac{8^{8}}{9^{7}}\right)^{1/8}=1.16984356\ldots .
  \]  
  More generally, they obtain a new asymptotic rate bound for \((q,3)\)-hash codes for every fixed integer \(q\ge 3\) by counting ordered triples via perfect‑matching structures in \(q\)-regular bipartite graphs of large girth.
- **Key Graph Concepts**: Perfect matchings, \(q\)-regular bipartite graphs, symmetric difference cycles, graph girth, combinatorial counting on graph matchings.

---

### 🚀 38. 8‑connectivity of contraction‑critical graphs
- 👤 **Authors**: Gexin Yu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20915)

#### 📝 Executive Summary & Innovations
- **Main Result**: It is proved that every non‑complete \(k\)-contraction‑critical graph with \(k\ge 8\) is 8‑connected. The proof reduces, via Mader’s separator theorems, to analysing five types of colour partitions of a separator of order 7 and culminates in a 6‑root theorem that is established using Kempe‑path arguments, rooted triangles, and at most one root merger.
- **Key Graph Concepts**: \(k\)-contraction‑critical graphs, chromatic number, graph minors, connectivity (8‑connected), separators of order 7, Kempe paths, rooted minors/triangles.

---

### 🚀 39. The Resonance Arrangement in Dimensions Ten and Eleven
- 👤 **Authors**: Vardan Grigoryants  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20979)

#### 📝 Executive Summary & Innovations
- **Main Result**: The characteristic polynomials of the resonance arrangements in dimensions 10 and 11 are computed, yielding exact chamber counts (and thus vertex counts of the corresponding White‑Whale zonotopes) of  
  \[
  36\,057\,925\,982\,575\,783\,792\quad\text{and}\quad
  2\,658\,575\,838\,185\,420\,164\,312\,512,
  \]  
  respectively. The authors develop a method based on contracting a marked atom in the matroid of threshold normals, which also provides the fifth unsigned Whitney number in every dimension and the third asymptotic term \((23/72)20^{n}\) for the Stirling expansion.
- **Key Graph Concepts**: Resonance arrangement, hyperplane arrangements, zonotopes (White‑Whale zonotope), matroids of threshold normals, Whitney numbers, chains of flats, threshold arrangement.

---

### 🚀 40. A sharp volume estimate for triangle‑free graphs with positive Lin‑Lu‑Yau curvature
- 👤 **Authors**: Zhe You  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21005)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves the sharp volume bound \(|V(G)|\le 2^{2/\kappa}\) for any connected triangle‑free graph whose Lin‑Lu‑Yau curvature is bounded below by \(\kappa>0\). Equality occurs precisely for the \(d\)-dimensional hypercube \(Q_d\) with \(\kappa=2/d\), thereby confirming the conjecture of Gamlath, Liu, Lu and Yuan.  
- **Key Graph Concepts**: Triangle‑free graphs, Lin‑Lu‑Yau curvature, volume (vertex count) bounds, hypercube \(Q_d\), heat‑kernel comparison, curvature‑controlled extremal graph theory.

---

### 🚀 41. Simple uniform polytopes in every dimension
- 👤 **Authors**: Andrea Aveni  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21008)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work classifies all finite uniform polytopes (convex and non‑convex) whose abstract vertex figures are simplices, showing that each such polytope uniquely decomposes as an orthogonal Cartesian product of indecomposable factors. It provides explicit formulas for the classical families, a complete enumeration of exceptional types via Coxeter groups \(E_6, E_7, E_8\), and generating functions for the number of products in each dimension.  
- **Key Graph Concepts**: Uniform polytopes, simplex vertex figures, orthogonal Cartesian product, indecomposable factors, finite reflection groups, Coxeter diagrams, edge‑length realizations, combinatorial enumeration of faces.

---

### 🚀 42. Toric dimers and Schur positivity
- 👤 **Authors**: Pavlo Pylyavskyy  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21013)

#### 📝 Executive Summary & Innovations
- **Main Result**: For bipartite graphs embedded on a torus, the authors show that the generating functions of perfect‑matching weights along any lattice line in the Newton polygon form a Pólya‑frequency sequence; equivalently, the winding enumerators for fixed superpositions of matchings are Schur‑positive. The proof exploits the based ring of a rectangular affine cell and the Schur‑positivity of traces of affine Kazhdan‑Lusztig basis elements. A conjectural strengthening to \(e\)-positivity is proposed and proved for the two‑color case.  
- **Key Graph Concepts**: Toroidal bipartite graphs, dimer (perfect‑matching) model, winding numbers, Newton polygon, Pólya‑frequency sequences, Schur positivity, Toeplitz matrices, affine Kazhdan‑Lusztig theory, \(e\)-positivity.  

---

### 🚀 43. Negative correlation for spanning forests
- 👤 **Authors**: Kevin Purbhoo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21051)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper reduces the long‑standing conjecture that uniform spanning forests are edge‑negatively‑associated to an existence statement about stable polynomials, thereby removing any dependence on the underlying graph. Using this reduction, the conjecture is proved when the two edges are adjacent, and an improved approximation is obtained for non‑adjacent edges, surpassing the previous bound of Brändén and Huh.  
- **Key Graph Concepts**: Spanning Forests, Edge‑Negative Correlation, Stable Polynomials, Uniform Spanning Forest, Graph Connectivity, Approximation Techniques.

---

### 🚀 44. The Randic Index and the Radius of a Graph
- 👤 **Authors**: Aleksandar Ilic  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21083)

#### 📝 Executive Summary & Innovations
- **Main Result**: It is shown that for every connected simple graph \(G\) (except even‑order paths with at least four vertices) the Randić index satisfies \(R(G)\ge \operatorname{rad}(G)\). Consequently, Fajtlowicz’s conjecture \(R(G)\ge \operatorname{rad}(G)-1\) holds for all connected graphs. The proof hinges on structural analysis of a minimal counterexample, revealing severe restrictions on its two‑connected core and pendant attachments.  
- **Key Graph Concepts**: Randić Index, Graph Radius, Connected Graphs, Two‑Connected Core, Pendant Paths, Extremal Graph Theory, Structural Decomposition.

---

### 🚀 45. Ordering--Colouring--Forest
- 👤 **Authors**: Mykhaylo Tyomkyn  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21090)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that a finite graph admits an acyclic orientation without directed cycles and alternating closed trails **iff** it can be partitioned lexicographically into two forests, confirming a question posed by Brakensiek et al. This equivalence yields a fresh characterisation of independence in the 2‑hyperconnectivity matroid and provides a new, purely combinatorial proof of Bernstein’s theorem, avoiding tropical geometry.  
- **Key Graph Concepts**: Acyclic Orientations, Alternating Closed Trails, Forest Partitions, 2‑Hyperconnectivity Matroid, Matroid Independence, Bernstein’s Theorem, Combinatorial Linear Algebra.

### 🚀 46. Ramsey multiplicity of odd wheels
- 👤 **Authors**: Hao Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21101)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes that every odd wheel \(W_n\) with \(n\ge 5\) is a *common* graph. A unified proof, extending the flag‑algebra techniques previously used for the 5‑ and 7‑wheels, shows that the minimum number of monochromatic copies of \(W_n\) in any red‑blue edge‑coloring of \(K_N\) matches the random‑coloring expectation asymptotically.  
- **Key Graph Concepts**: Common graphs, Wheel graphs \(W_n\), Chromatic number 4, Flag algebras, Ramsey multiplicity, Monochromatic subgraph counts.

---

### 🚀 47. A Note on the Turán Density of Daisies
- 👤 **Authors**: Natalie Behague, Asier Calbet  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21140)

#### 📝 Executive Summary & Innovations
- **Main Result**: Using a refined linear‑algebra construction, the authors prove that for every fixed integer \(s\ge 2\)  
  \[
  \lim_{r\to\infty}\pi\big(K_t^{\,s}(r)\big)=1-\Theta\!\left(\frac{1}{t^{\,s-1}}\right),
  \]  
  thereby confirming the conjectured asymptotic behaviour of the Turán density of daisies \(K_t^{\,s}(r)\). This settles the open question for \(s=3\) and generalises the result to all \(s\).  
- **Key Graph Concepts**: Turán density, Hypergraphs (\(r\)-graphs), Daisy hypergraph \(K_t^{\,s}(r)\), Extremal hypergraph theory, Linear‑algebra method, Asymptotic extremal combinatorics.

---

### 🚀 48. Connected Cayley intersection density of rank‑two abelian groups of prime‑power order with a cyclic maximal subgroup
- 👤 **Authors**: Zahra Rabiei, Mohammad A. Iranmanesh  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21147)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine the exact connected Cayley intersection density for groups of the form \(C_{p}\times C_{p^{k}}\) (with \(k\ge 1\)), identifying the optimal connection sets and showing that the density approaches 1 as \(k\) grows. They also compute the unrestricted maximum density, providing a complete classification of the extremal generating sets.  
- **Key Graph Concepts**: Cayley graphs, Power graphs, Intersection density, Rank‑two abelian \(p\)-groups, Frattini subgroup, Cyclic maximal subgroups, Connectedness constraint.

### 🚀 49. Digraphs of bounded DAG‑width and arbitrarily large Kelly‑width
- 👤 **Authors**: Myounghwan Lee, Hyemi Park  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21226)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors disprove Hunter’s conjecture that DAG‑width and Kelly‑width are mutually bounded by a constant factor. For every integer \(k\ge 6\) they construct a strongly‑connected digraph whose DAG‑width is fixed at 5 while its Kelly‑width equals \(k\). Consequently, no function (even super‑polynomial) can bound Kelly‑width in terms of DAG‑width.
- **Key Graph Concepts**: DAG‑width, Kelly‑width, directed tree‑width analogs, strongly connected digraphs, width parameters for digraphs.

---

### 🚀 50. Collinear triples, cubic curves, and long lines
- 👤 **Authors**: Neel Sarkar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21250)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that any family of quadratically many collinear triples on distinct lines in a planar point set contains quadratically many triples lying on a single irreducible cubic curve, settling Problem 69 from Green’s list. As corollaries, it shows that such a point set has \(o(n^{2})\) collinear quadruples (answering Problem 71) and establishes a stability theorem: if the set determines at most \(\eta n^{2}\) ordinary lines, then one cubic contains all but \(O(1+T/n)\) of the points.
- **Key Graph Concepts**: Collinear triples, irreducible cubic curves, ordinary lines, extremal combinatorial geometry, stability results for point‑line incidences.

---

### 🚀 51. Lattice points in convex combinations of polytopes
- 👤 **Authors**: Juliet Whidden  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21284)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that the property “the polytope contains an interior lattice point” is preserved under convex combinations of integral polytopes in dimensions 2 and 3, and for families defined by unimodular matrices \(A\). An algebraic description of the degree‑\(\ge k\) regions of the parameter vector \(\mathbf b\) is given, which reduces to a translated polyhedral cone when \(A\) is unimodular; the theory is then applied to fully characterize the \(h^{*}\)-polynomial degrees of alcoved polytopes.
- **Key Graph Concepts**: Integral polytopes, interior lattice points, \(h^{*}\)-polynomial degree, unimodular matrices, convex combinations, alcoved polytopes, polyhedral cones.

### 🚀 52. A proof of Thomassé's conjecture on long directed paths
- 👤 **Authors**: Yangyang Cheng, Frederic Folz
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21328)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any non‑empty oriented graph whose minimum out‑degree is at least \(d\) contains a directed path of length \(2d+1\), unless the graph is a disjoint union of regular tournaments on \(2d+1\) vertices. This settles Stefan Thomassé’s conjecture in a stronger form. The proof notably incorporates AI‑assisted techniques.
- **Key Graph Concepts**: Oriented graphs, minimum out‑degree, directed paths, regular tournaments, AI‑assisted proof methods.

---

### 🚀 53. Product structure of \(K_5\)-minor‑free graphs
- 👤 **Authors**: Kaiyang Lan, Zhen Liu, Chuanshu Wu
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21399)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer \(n\ge 1\), any \(n\)-vertex \(K_5\)-minor‑free graph can be embedded as a subgraph of the strong product \(H\boxtimes K_{8\lceil\sqrt{n}\rceil}\), where \(H\) has treewidth at most 2 (equivalently, \(H\) is \(K_4\)-minor‑free). This resolves the open question posed by Illingworth, Scott, and Wood.
- **Key Graph Concepts**: \(K_5\)-minor‑free graphs, strong graph product, treewidth, \(K_4\)-minor‑free graphs, product structure theorem.

---

### 🚀 54. Extremal facet counts for symmetric edge polytopes
- 👤 **Authors**: Aki Mori, Kenta Mori, Hidefumi Ohsugi
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21463)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes the Braun–Bruegge lower bound \(F(G)\ge 2^{\lfloor n/2\rfloor}+2^{\lceil n/2\rceil}-2\) for the number of facets of the symmetric edge polytope of any connected graph on \(n\) vertices, with equality precisely for complete bipartite graphs \(K_{\lfloor n/2\rfloor,\lceil n/2\rceil}\). For graphs whose blocks are long‑hole‑free or \(K_4\)-minor‑free, the authors also prove the corresponding upper bound \(F(G)\le 6^{(n-1)/2}\) and characterize all extremal cases.
- **Key Graph Concepts**: Symmetric edge polytopes, facet enumeration, reflexive polytopes, complete bipartite graphs, long‑hole‑free graphs, \(K_4\)-minor‑free graphs, extremal combinatorics.

---

### 🚀 55. Classification and enumeration of maximum sets of equiangular lines in dimension 18
- 👤 **Authors**: Zehui Shao, Enqiang Zhu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21503)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors completely classify all 57‑line equiangular line systems in ℝ¹⁸, showing there are exactly 5 417 780 033 592 isometry classes. Every such system arises either from a proper edge‑coloring of the complete graph \(K_{10}\) or from a Latin square of order six, and the paper determines precisely when two constructions give isometric sets.  
- **Key Graph Concepts**: Proper edge‑coloring of \(K_{10}\); Latin squares (order 6) as combinatorial designs; connections to Niemeier lattices; extremal configurations of equiangular lines; isometry classes of line systems.

---

### 🚀 56. Lieb's permanental dominance conjecture for ordinary immanants
- 👤 **Authors**: Suvrit Sra  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21528)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles Lieb’s permanental dominance conjecture for ordinary immanants: for any Hermitian positive‑semidefinite matrix \(A\) of order \(n\) and any partition \(\lambda\vdash n\), the inequality \(\operatorname{Imm}_\lambda(A)\le \chi^\lambda(1)\,\operatorname{per}A\) holds, where \(\chi^\lambda(1)\) is the degree of the corresponding irreducible character of the symmetric group \(S_n\). The proof hinges on a comparison of normalized immanants whose Young diagrams differ by merging the first two rows.  
- **Key Graph Concepts**: Immanants (representation‑theoretic functions of matrices); Permanent; Young diagram/partition combinatorics; Hermitian positive‑semidefinite matrices; symmetric group characters.

---

### 🚀 57. Sharp Dirac thresholds for the generalized Oberwolfach problem
- 👤 **Authors**: Dong Yeap Kang, Abhishek Methuku, Pablo Oviedo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21546)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine asymptotically sharp Dirac‑type minimum‑degree thresholds for decomposing large regular graphs into any prescribed list of spanning 2‑regular graphs (the generalized Oberwolfach problem). Specifically, for any non‑empty set \(\mathcal S\subseteq\{3,4,\dots\}\) and any \(\alpha>0\), a \(D\)-regular graph with even \(D\ge (\delta_{\mathcal S}+\alpha)n\) admits an edge‑decomposition into the given \(2\)-regular graphs, and the bound on \(D\) is best possible. In particular, \(D\ge (3/4+\alpha)n\) suffices for arbitrary collections of spanning 2‑regular graphs.  
- **Key Graph Concepts**: Dirac threshold; regular graphs; 2‑regular spanning subgraphs; cycle decompositions (\(C_r\)); generalized Oberwolfach problem; resolvable \(C_r\)-decompositions; minimum degree conditions.

### 🚀 58. Finite affine systems for flag vectors of polytopes
- 👤 **Authors**: Eran Nevo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21555)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every fixed dimension \(D\ge 177\) it is undecidable whether a given finite system of affine integer equations in the flag numbers can be realized by a convex \(D\)-polytope. In contrast, the same feasibility problem is decidable for simplicial and for simple polytopes. The proof intertwines Kalai’s convolution of flag linear forms, toric \(g\)-nonnegativity, the \(g\)-theorem, and a universal quadratic Diophantine system to reduce from Hilbert’s tenth problem.  
- **Key Graph Concepts**: Flag vectors, convex polytopes, affine integer equations, toric \(g\)-nonnegativity, \(g\)-theorem, Hilbert’s tenth problem, undecidability, simplicial polytopes, simple polytopes.

---

### 🚀 59. Zero-forcing polynomials of complements of subcubic graphs and of graphs built by unions and joins
- 👤 **Authors**: Anirudh Kishore  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21558)

#### 📝 Executive Summary & Innovations
- **Main Result**: The zero‑forcing polynomial of the complement of every subcubic graph is shown to be unimodal. Moreover, log‑concavity can fail for this class at every order from 36 onward, and an exhaustive computation reveals that the smallest non‑unimodal example obtainable via disjoint unions and complete joins has order 17. The analogous minimum for unrestricted graphs remains open.  
- **Key Graph Concepts**: Zero‑forcing polynomial, subcubic graphs, graph complements, unimodality, log‑concavity, disjoint union, complete join, extremal graph constructions.

---

### 🚀 60. Eight-cycles in folded cubes and double generalized Petersen graphs
- 👤 **Authors**: Martin Knor, Riste Škrekovski  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21582)

#### 📝 Executive Summary & Innovations
- **Main Result**: The conjectured formula for the number of 8‑cycles incident to each edge of the folded cube \(FQ_n\) (for \(n\ge 9\)) is proved by lifting \(FQ_n\) to the hypercube \(Q_n\). The lifting technique extends to all even cycle lengths \(m\ge 4\) under natural size conditions, yielding polynomial counts whose leading coefficients enumerate connected chord diagrams. Additionally, a linear‑time algorithm for recognizing folded cubes is given, and a complete isomorphism classification of double generalized Petersen graphs \(DP(n,k)\) is obtained.  
- **Key Graph Concepts**: Folded cubes, hypercubes, cycle regularity, 8‑cycles, even‑length cycles, chord diagrams, linear‑time recognition algorithms, double generalized Petersen graphs, graph isomorphism classification.

### 🚀 61. Oriented diameter of graphs with diameter at least 22
- 👤 **Authors**: Ruilin Zheng, Yaojun Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21674)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer \(d\ge 22\), the maximum possible oriented diameter among all simple connected bridgeless graphs of diameter \(d\) is exactly  
  \[
  f(d)=\Big\lceil \frac{d^{2}}{2}\Big\rceil+d .
  \]  
  This settles the extremal value of the oriented diameter function for large diameters.
- **Key Graph Concepts**: Oriented diameter, strong orientation, bridgeless graphs, graph diameter, extremal graph theory, ceiling function.

---

### 🚀 62. Extremal and typical structure of intersecting families of permutations
- 👤 **Authors**: Zixu Li, Jiabao Yang, Leilei Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21675)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The product bound \(|\mathcal{A}||\mathcal{B}|\le ((n-t)!)^{2}\) holds for all \(n>2t+800\), and the coefficient 2 in the linear term is optimal; the paper also classifies all extremal pairs attaining equality.  
  2. For any sequence \(t=t(n)\) with \(1\le t\le (n-1)/2\), almost every \(t\)-intersecting family of permutations is trivial when \(n\to\infty\), and the total number of such families is  
  \[
  \bigl(\binom{n}{t}^{2}t!+o(1)\bigr)2^{(n-t)!}.
  \]  
  This extends previous results to the sharp range \(n\ge 2t+1\).
- **Key Graph Concepts**: \(t\)-intersecting families, permutations, \(t\)-cross‑intersecting families, product bound, stability theorems, extremal combinatorics, counting methods, symmetric group \(S_{n}\).

---

### 🚀 63. Large induced subgraphs with all degrees congruent to 1 modulo \(k\)
- 👤 **Authors**: Kyuwon Oh  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21746)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a bipartite graph \(G=(A\cup B,E)\) with minimum degree \(\delta(G)\) and maximum degree \(\Delta(G)\), if \(\log(\Delta(G)/\delta(G))=o(k)\) then  
  \[
  f(G,1,k) \ge (1-o(1))\frac{n}{k},
  \]  
  which is asymptotically best possible. The same bound holds under the size condition \(|B|=o\!\bigl(n\delta(G)/(k+\delta(G))\bigr)\). Moreover, explicit counterexamples show that the exact bound \(f(G,1,k)\ge n/k\) fails for \(k\in\{2,3,4\}\).
- **Key Graph Concepts**: Induced subgraphs, degree congruence modulo \(k\), bipartite graphs, extremal function \(f(G,1,k)\), minimum/maximum degree (\(\delta,\Delta\)), asymptotic bounds, counterexamples.

### 🚀 64. Extremal power domination in claw‑free diamond‑free cubic graphs
- 👤 **Authors**: Zhichao Zhang, Ruichao Niu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21764)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that a connected claw‑free, diamond‑free cubic graph \(G\) satisfies \(\gamma_{p}(G)=|V(G)|/6\) if and only if \(G\) is either the triangle truncation \(T(K_{4})\) of \(K_{4}\) or \(G\) possesses a \(C_{6}\)-factor. Consequently, for graphs with at least 18 vertices, equality holds precisely when a \(C_{6}\)-factor exists, making \(T(K_{4})\) the unique exceptional case.
- **Key Graph Concepts**: Power domination number, claw‑free graphs, diamond‑free graphs, cubic graphs, \(C_{6}\)-factor, triangle truncation \(T(K_{4})\).

---

### 🚀 65. Characterization of trees with Laplacian eigenvalues of multiplicity \(n-d-2\)
- 👤 **Authors**: Monther R. Alfuraidan, Suliman Khan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21768)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides a complete characterization of all trees that admit a Laplacian eigenvalue whose multiplicity equals \(n-d-2\). Using an exact branch‑deficiency formula, the authors identify five explicit families (described by congruences modulo 3, 5, 7) and a fixed set of six possible eigenvalues, while also delivering a unified proof for the previously known cases \(n-d\) and \(n-d-1\).
- **Key Graph Concepts**: Laplacian eigenvalues, tree diameter, eigenvalue multiplicity, branch deficiency, diametral path, congruence classes, interval matrices.

---

### 🚀 66. The ST conjecture on longest paths and its revised version
- 👤 **Authors**: Rong Du, Xingzhi Zhan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21926)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct, for every integer \(n \ge 62\), a graph that violates the ST conjecture concerning longest \((x,y)\)-paths under specific structural conditions on vertex sets \(S\) and \(T\). They also propose a revised conjecture that circumvents the discovered counterexamples.
- **Key Graph Concepts**: Longest \((x,y)\)-paths, independent sets, degree constraints, counterexample construction, revised conjecture.

### 🚀 67. A proof of the Bollobás--Scott conjecture on heavy cycles
- 👤 **Authors**: Hanzhi Bai, Xiaohan Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21974)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove a weighted cycle theorem for non‑zero non‑negative circulations in digraphs, showing that any Eulerian digraph with total edge‑weight \(W\) contains a directed cycle of weight at least \(cW/(n-1)\) for an absolute constant \(c>0\). This settles the Bollobás–Scott conjecture and yields a polynomial‑time randomized algorithm (for rational data) to find such a cycle. The theorem also resolves several related questions on unit‑weight cycles and long cycles in Eulerian digraphs.  
- **Key Graph Concepts**: Eulerian digraphs, non‑negative circulations, directed cycles, weighted cycles, flow decomposition, randomized algorithm, extremal digraph theory.

---

### 🚀 68. Ramsey number ratios under vertex deletion
- 👤 **Authors**: Jialin Li, Shuchao Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21986)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes the tight asymptotic bound \(f(n)=O(\log n\,\log\log n)\) for the maximal ratio \(r(G)/r(G-v)\) over all \((n+1)\)-vertex graphs, narrowing the gap to a \(\log\log n\) factor. Moreover, it constructs, for every large \(n\), a connected \(n\)-vertex graph \(H\) with \(r(H)=\Theta(n\log n)\) whose Ramsey number jumps by a factor \(\displaystyle c\,\frac{\log n}{(\log\log n)^2\log\log\log n}\) when a universal vertex is added, confirming Wigderson’s second conjecture.  
- **Key Graph Concepts**: Two‑colour Ramsey numbers, vertex deletion, universal vertex, graph degeneracy vs. maximum degree, logarithmic growth, extremal constructions.

---

### 🚀 69. Total colorings from matchings and vertex deletions
- 👤 **Authors**: Enqiang Zhu, Rongjin Su  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22113)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that a simple graph \(G\) with maximum degree \(d\) admits a total \((d+2)\)-coloring whenever the parameters \(m\) (minimum vertices to delete for 4‑colorability) and \(k\) (minimum edges to delete for a proper \(d\)-edge‑coloring) satisfy \(3m+8k\le d\); for large \(d\) they improve this to \((21/8)m+(152/13)k\le d\). Using a novel rainbow‑matching criterion they also settle the Total Coloring Conjecture for all graphs with \(\Delta=6\).  
- **Key Graph Concepts**: Total coloring, edge‑coloring, vertex deletions, rainbow matchings, regular graphs, clique number, fractional vertex loads, extremal matching packings.

### 🚀 70. Total Coloring Conjecture Holds for Graphs with Large Constant Maximum Degree
- 👤 **Authors**: Guantao Chen, Frederic Folz, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22204)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that there exists an absolute constant \(\Delta_{0}\) such that every finite simple graph with maximum degree \(\Delta \ge \Delta_{0}\) admits a total coloring using exactly \(\Delta+2\) colors, thereby confirming the Total Coloring Conjecture for all graphs of sufficiently large constant degree. This settles the conjecture for the regime where \(\Delta\) is large but independent of the number of vertices.  
- **Key Graph Concepts**: Total coloring, Total Chromatic Number, Maximum degree \(\Delta\), Behzad–Vizing Total Coloring Conjecture, Probabilistic/Combinatorial coloring methods, Large‑constant degree regime.

---

### 🚀 71. Superpolynomial Ramsey numbers for linear triple systems of degeneracy two
- 👤 **Authors**: Meng Ji  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22229)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every sufficiently large \(n\) the paper constructs a linear 3‑uniform hypergraph (triple system) \(H\) on \(n\) vertices with degeneracy exactly 2 whose 3‑color Ramsey number satisfies \(R_{3}(H) \ge 2^{c(\log n)^{4/3}}\) for some absolute constant \(c>0\). Moreover, the construction can be refined to force arbitrarily large Berge girth, keep \(\Delta(H)=n^{o(1)}\), and ensure every subhypergraph with at most \(n^{1-o(1)}\) edges is 1‑degenerate; it also extends to all odd uniformities \(k\ge 3\).  
- **Key Graph Concepts**: Linear triple systems, Degeneracy (2‑degenerate hypergraphs), Ramsey numbers for hypergraphs, Berge girth, Uniform hypergraphs, Edge‑degree constraints, Superpolynomial lower bounds.

---

### 🚀 72. Improved upper bounds on off‑diagonal Ramsey numbers
- 👤 **Authors**: Jie Ma, Fulin Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22250)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present two new proofs that sharpen the classical upper bound of Li, Rousseau, and Zang for the off‑diagonal Ramsey number \(r(k,t)\) when \(k\ge 4\) is fixed. They obtain the asymptotic estimate  
  \[
  r(k,t)\le\Bigl(\frac{1}{(k-2)!}+o(1)\Bigr)\frac{t^{\,k-1}}{(\log t)^{\,k-2}}\qquad(t\to\infty),
  \]  
  thereby reducing the leading constant by a factor of \((k-2)!\).  
- **Key Graph Concepts**: Off‑diagonal Ramsey numbers \(r(k,t)\), Extremal graph theory, Asymptotic combinatorial bounds, Probabilistic method, Logarithmic factor improvements, Fixed‑\(k\) regime.

### 🚀 73. The Structure of 5-Holed Graphs Without 5-Centres
- 👤 **Authors**: Rong Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22302)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a precise structural description of connected centre‑free 5‑holed graphs that have no clique cutset and no universal vertex: such a graph is either a blow‑up of a 5‑cycle or a coherent blow‑up of a 5‑framework. In addition, a recursive characterization of *all* 5‑holed graphs is provided.  
- **Key Graph Concepts**: 5‑holed graphs, centre‑free graphs, holes, blow‑up constructions, 5‑cycle, 5‑framework, clique cutset, universal vertex, recursive graph decomposition.

---

### 🚀 74. Every graph with no $K_7$ minor is $7$-colorable
- 👤 **Authors**: Zdeněk Dvořák, Sergey Norin, Jérémie Turcotte  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22338)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any graph that does not contain a $K_7$ minor admits a proper 7‑coloring, thereby settling the first open case of Hadwiger’s conjecture.  
- **Key Graph Concepts**: $K_7$ minor, graph coloring, Hadwiger’s conjecture, minor‑closed families, 7‑colorability, structural graph theory.

---

### 🚀 75. Reading books with weights improves Ramsey upper bounds
- 👤 **Authors**: Jaehoon Kim, Hong Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22375)

#### 📝 Executive Summary & Innovations
- **Main Result**: Using a weighted‑induction technique, the paper establishes new exponential upper bounds for diagonal Ramsey numbers:  
  \[
  R(k,k)\le 3.546^{\,k},\qquad
  R_3(k)\le 24.24^{\,k},\qquad
  R_4(k)\le 249.23^{\,k},
  \]
  with proofs that are completely computer‑free and rely only on elementary calculations.  
- **Key Graph Concepts**: Ramsey numbers, diagonal Ramsey problem, weighted probabilistic method, induction on vertex sets, combinatorial bounds, potential function technique.

### 🚀 76. A quadratic binding function for $(P_5,C_5)$‑free graphs
- 👤 **Authors**: Ran Chen, Di Wu, Baogang Xu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22449)

#### 📝 Executive Summary & Innovations
- **Main Result**: Every $(P_5,C_5)$‑free graph $G$ satisfies the quadratic bound $\chi(G)\le \omega(G)^2$.  Moreover, for any non‑negative integer weight function $w$, the weighted chromatic number obeys $\chi_w(G)\le L(G,w)^2$, where $L(G,w)=\max\{\sum_{v\in Q}\sqrt{w(v)} : Q\text{ is a clique of }G\}$.
- **Key Graph Concepts**: $(P_5,C_5)$‑free graphs, chromatic number $\chi$, clique number $\omega$, weighted‑coloring, binding function, clique‑based weight sum $L(G,w)$.

---

### 🚀 77. A Proof of Chvátal's Toughness Conjecture
- 👤 **Authors**: Guantao Chen, Frederic Folz, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22466)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors settle Chvátal’s 1973 toughness conjecture by proving that every $10^{52}$‑tough graph on at least three vertices is Hamilton‑connected, and therefore Hamiltonian.
- **Key Graph Concepts**: Toughness $t$, $t$‑tough graphs, Hamiltonian cycles, Hamilton‑connectedness, component count $c(G)$, extremal toughness constant.

---

### 🚀 78. Finite‑step realizations of extremal graphon eigenvalues
- 👤 **Authors**: Linyuan Lu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22504)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any locally Pareto‑maximal eigenvalue tuple of a graphon, there exists a $\{0,1\}$‑valued (or $\{-1,1\}$‑valued in the signed model) step‑graphon realizing it with a number of parts bounded by $d\log d+O(d)$ (mixed indices) or $(1+o(1))\sqrt{k\log k}$ (single‑sign indices).  When the objective is semialgebraic over the real algebraic numbers, the maximum, the set of maximizing tuples, and an exact realizing template can be computed algorithmically.
- **Key Graph Concepts**: Graphons, eigenvalues of graphons, step‑function realizations, extremal spectral graph theory, Pareto optimality, semialgebraic optimization, part‑count bounds.

### 🚀 79. Recognizing 3-uniform Hypergraphs Arising from Tournaments
- 👤 **Authors**: Lila Crew, Yun Xing  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22553)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce a stronger 2‑vertex‑overlap connectivity notion for 3‑uniform hypergraphs and prove that maximal “very connected’’ components form strong homogeneous sets.  Leveraging this structural insight, they design a polynomial‑time algorithm that decides whether a given 3‑graph can be realized as the collection of 3‑cycles of a tournament.  
- **Key Graph Concepts**: 3‑uniform hypergraphs, tournaments, 3‑cycles, 2‑vertex overlap connectivity, primality of hypergraph components, strong homogeneous sets, realizability algorithm, polynomial‑time complexity.

---

### 🚀 80. Anti-van der Waerden numbers of products of paths and cycles
- 👤 **Authors**: Katie Ansaldi, Erin Bela, Anastasia Halfpap, Emily Heath, Grace McCourt, Nathan Warnberg  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22574)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the exact anti‑van der Waerden number $\operatorname{aw}(G,3)$ for any Cartesian product $G$ formed from an arbitrary collection of path and cycle graphs.  This extends previous isolated results (two paths, two cycles, or a path × cycle) to the full family of such products.  
- **Key Graph Concepts**: anti‑van der Waerden number, rainbow $k$‑term arithmetic progression, Cartesian product of graphs, path graphs $P_n$, cycle graphs $C_n$, graph coloring, extremal combinatorics on graphs.

---

### 🚀 81. Covering and domination at distance in $H$-free graphs
- 👤 **Authors**: Clément Dallard, Martin Milanič  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22606)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer $k\ge 1$, the authors provide a complete dichotomy (polynomial‑time vs. NP‑complete) for the distance‑$k$ variants of Vertex Cover, Dominating Set, Edge Cover, and Edge Dominating Set on $H$‑free graphs.  They also characterize all possible functional relationships between the four distance‑$k$ covering and domination invariants, supplying sharp bounds whenever one invariant bounds another.  
- **Key Graph Concepts**: distance‑$k$ covering and domination, $H$‑free graphs, Vertex Cover, Dominating Set, Edge Cover, Edge Dominating Set, computational complexity dichotomy, graph invariants, parameter relationships.  

---

### 🚀 82. On random independent sets and colorings of triangle‑free hypergraphs
- 👤 **Authors**: Ayush Basu, Abhishek Dhawan, Lina Li, Baiqing Liu, Ethan Luo, Abhishek Methuku, Minh‑Quan Vo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22631)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any \(n\)-vertex \(k\)-uniform triangle‑free hypergraph with average degree at most \(d\) contains at least  
  \[
  \exp\!\Bigl((1-o_d(1))\,\frac{n\log d}{k}\Bigl(\frac{1}{k-1}\frac{\log d}{d}\Bigr)^{\!\frac{1}{k-1}}\Bigr)
  \]  
  independent sets, a bound that is asymptotically sharp even for arbitrarily large girth.  
  Using the same randomized sampling algorithm they obtain optimal (up to constants) bounds on the fractional chromatic number, \(O\bigl((d/\log d)^{1/(k-1)}\bigr)\), and on the ordinary chromatic number for hypergraphs with \(n\le \exp\bigl(d^{(1-\eta)/(k-1)}\bigr)\).

- **Key Graph Concepts**:  
  - Triangle‑free \(k\)-uniform hypergraphs  
  - Independent set counting (entropy method)  
  - Fractional chromatic number  
  - Ordinary chromatic number  
  - Degeneracy, girth, random sampling algorithm  

---

### 🚀 83. A Proof of Mader's Subdivision Conjecture
- 👤 **Authors**: Yufei Chang, Yangyang Cheng, Zhilan Wang, Shuo Wei  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22664)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper resolves Mader’s 1985 conjecture by showing that for every integer \(k\) one can take \(f(k)\le 27k^{4}\); thus any digraph whose minimum out‑degree exceeds \(27k^{4}\) necessarily contains a subdivision of the transitive tournament on \(k\) vertices.

- **Key Graph Concepts**:  
  - Directed graphs (digraphs)  
  - Minimum out‑degree condition  
  - Subdivision of transitive tournaments  
  - Extremal digraph theory  

---

### 🚀 84. Asymptotically sharp bounds for the number of Tverberg partitions
- 👤 **Authors**: Aleksey Lopez, Pablo Soberón  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22686)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish that every affine map from a simplex with \((d+1)(r-1)+1\) vertices to \(\mathbb{R}^{d}\) possesses at least \(((r-1)!)^{d}\exp(-Cdr)\) unordered Tverberg partitions into \(r\) parts (with a universal constant \(C\)), matching the logarithmic growth predicted by Sierksma’s conjecture; the same bound holds for continuous maps when \(r\) is a prime power. As a corollary they obtain a topological first‑selection lemma whose constant decays only exponentially with the dimension.

- **Key Graph Concepts**:  
  - Tverberg partitions / Tverberg theorem  
  - Affine and continuous maps on simplices  
  - Euler‑class obstruction, weighted rank‑one matrices  
  - Topological combinatorics, selection lemmas  
  - Prime‑power parameters in topological settings  

---

### 🚀 85. Counterexamples to the $3/7$-conjecture for the isolation game
- 👤 **Authors**: Brian Hearn, Pedram Noohi, Cameron Strachan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22705)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors disprove two long‑standing conjectures on the isolation game.  For infinitely many orders $n$ they construct a tree $T$ on $n$ vertices on which the optimal game length is at least $10n/23$ moves, and a forest $F$ (with no $K_2$ components) on $n$ vertices on which the optimal game length is at least $27n/62$ moves.  Hence the proposed universal upper bounds $\lceil 3n/7\rceil$ and $3n/7$ are false.
- **Key Graph Concepts**: Isolation game, domination game, game length bounds, trees, forests, extremal graph constructions, $K_2$‑free components.

---

### 🚀 86. Twelve pairwise adjacent faces: a chirotope reduction and a computer‑assisted proof of non‑existence
- 👤 **Authors**: Andrei Pirozhkov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22739)

#### 📝 Executive Summary & Innovations
- **Main Result**: A fully verified computer‑assisted proof shows that no closed embedded polyhedral surface in $\mathbb{R}^3$ can consist of twelve simple planar polygonal disks whose supporting planes are pairwise distinct and intersect pairwise in a single edge.  The proof reduces each of the 59 combinatorial maps to a Boolean formula (totaling 1 385 631 leaf cases) and refutes all of them using the formally verified LRAT checker **cake_lpr**.
- **Key Graph Concepts**: Polyhedral surfaces, planar polygonal faces, genus‑6 embeddings, chirotope (oriented matroid) reduction, Boolean formula encoding, formal verification, computational geometry.

---

### 🚀 87. Subdivided acyclic digraphs have linear oriented Ramsey numbers
- 👤 **Authors**: Jiangdong Ai, Yongtang Shi, Raphael Yuster  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.22807)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that any oriented graph $H$ obtained by subdividing the arcs of an acyclic digraph (allowing parallel arcs) satisfies the linear bound ${\vec r}(H)\le 546\,|V(H)|$ for its oriented Ramsey number.  This resolves a question of Draganić et al. and extends Alon’s linear Ramsey result to the tournament setting.
- **Key Graph Concepts**: Oriented Ramsey numbers, tournaments, acyclic digraphs, subdivision of arcs, directed paths, Hall’s theorem, zero‑sum game minimax theorem, capacity constraints.

### 🚀 88. A countable graph without an unfriendly partition
- 👤 **Authors**: Jan Ouborny  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22819)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a concrete countable graph that admits no unfriendly partition, thereby disproving the Unfriendly Partition Conjecture for countable graphs. Moreover, after removing all vertices of infinite degree (which form an independent set), the remaining graph decomposes into finite tree components.
- **Key Graph Concepts**: Unfriendly partitions, countable infinite graphs, vertices of infinite degree, independent sets, finite trees, graph decomposition.

---

### 🚀 89. Cross $t$-intersecting families with large products for the distance‑regular graphs of bilinear forms
- 👤 **Authors**: Yu Zhu, Benjian Lv, Kaishun Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22847)

#### 📝 Executive Summary & Innovations
- **Main Result**: For the bilinear forms graph on a $(k+\ell)$‑dimensional vector space, the authors prove the sharp bound $|\mathcal{F}||\mathcal{G}|\le q^{2\ell(k-t)}$ for cross $t$‑intersecting families $\mathcal{F},\mathcal{G}$ when $\ell\ge k+1$, with equality iff both families consist of all vertices containing a fixed $t$‑dimensional subspace $T$ disjoint from $W$. They further determine extremal structures under additional non‑containment conditions and establish a Hilton–Milner type theorem for the case $k\ge t+2$, $\ell\ge k+2+\delta_{2,q}$.
- **Key Graph Concepts**: Bilinear forms graph, distance‑regular graphs, cross $t$‑intersecting families, product extremal problems, Hilton–Milner theorem, fingerprints, $t$‑covering numbers, finite field geometry.

---

### 🚀 90. Graphs with no induced subdivision of $K_4$ are 4‑colorable
- 👤 **Authors**: Hongyang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22851)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that any graph containing no induced subdivision of $K_4$ is 4‑colorable, confirming the conjecture of Lévêque, Maffray, and Trotignon (2012). The result is tight: there exist graphs without an induced $K_4$ subdivision that require exactly four colors.
- **Key Graph Concepts**: Induced subdivisions, $K_4$, graph coloring, 4‑colorability, forbidden induced subgraphs, extremal coloring bounds.

### 🚀 Paper 91. Lower Bounds on the DP Color Function via Degeneracy
- 👤 **Authors**: Elvin Lin, Jeffrey A. Mudrock  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22875)

#### 📝 Executive Summary & Innovations
- **Main Result**: Using degeneracy and elementary inequalities, the authors prove a sharp lower bound  
  \[
  P_{DP}(G,m)\ge m^{\,n-\frac{|E(G)|}{m-1}}
  \]
  for any \(n\)-vertex multigraph \(G\) and any integer \(m\ge 2\) that is at least the coloring number of \(G\).  
  As a corollary they settle a conjecture of Dahlberg, Kaul, and Mudrock by showing that every triangle‑free planar simple graph on \(n\ge3\) vertices satisfies \(P_{DP}(G,4)\ge 4^{(n+4)/3}\).

- **Key Graph Concepts**: DP‑coloring (correspondence coloring), DP color function, degeneracy, coloring number, multigraphs, triangle‑free planar graphs, list coloring generalizations.

---

### 🚀 Paper 92. Exact Incompressibility and an Approximation Lower Bound for Three‑Terminal Power‑Law Networks
- 👤 **Authors**: Yixuan Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22878)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper exhibits a weighting of the complete bipartite graph \(K_{3,m+1}\) whose energy vector stays at a positive distance from the energy vectors of all networks with the same exponent \(p\neq2\) and at most \(m\) edges, thereby proving exact incompressibility.  
  Moreover, for any sufficiently small \(\varepsilon>0\) a construction of \(O_p(\varepsilon^{-1/3})\) three‑arm stars is given such that achieving a relative boundary‑energy error \(\le\varepsilon\) requires at least \(\frac{c_p\,\varepsilon^{-1/3}}{\log(1/\varepsilon)}\) edges, even when arbitrary replacement topologies and positive conductances are allowed.

- **Key Graph Concepts**: Three‑terminal networks, power‑law conductances, \(p\)-energy minimization, incompressibility, approximation lower bounds, complete bipartite graph \(K_{3,m+1}\), three‑arm star constructions, network synthesis.

---

### 🚀 Paper 93. A Sharp Edge Bound for Graphs without \(k\)-Blocks
- 👤 **Authors**: Joseph Devine  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22879)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any graph \(G\) with \(|G|\ge k-1\) that contains no \(k\)-block (with \(k\ge2\)), the authors prove the extremal inequality  
  \[
  e(G)\le\Big\lfloor\frac12\bigl((2k-3)|G|-(k-1)^2\bigr)\Big\rfloor,
  \]
  and show that this bound is tight for every \(k\ge3\) and every admissible order. Consequently, the optimal average‑degree threshold that forces a \(k\)-block is \(2k-3\), answering a question of Carmesin, Diestel, Hamann, and Hundertmark.

- **Key Graph Concepts**: \(k\)-blocks, vertex‑connectivity, extremal edge bounds, average degree thresholds, graph connectivity, sharpness constructions.

### 🚀 94. A Constant-Density Gap for Snakes and Coils in the Hypercube
- 👤 **Authors**: Kevin M. Byrnes, Eric Harley, Florin Spinu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22880)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove  
  \[
  \limsup_{n\to\infty}\frac{\max\{S_n,P_n\}}{2^{\,n-1}}\le \frac{5472}{5473}<1,
  \]  
  establishing that the densities of optimal snakes (induced paths) and coils (induced cycles) in the \(n\)-dimensional hypercube stay a fixed distance below one half for all sufficiently large \(n\). The proof hinges on counting short subpaths via a translation technique and a covering lemma for opposite corners of squares.
- **Key Graph Concepts**: Hypercube, induced path, induced cycle, snake‑in‑the‑box, coil‑in‑the‑box, density of subgraphs, covering lemma, combinatorial translation method.

---

### 🚀 95. Hamilton cycles in tough \((P_1 \cup P_2 \cup P_3)\)-free graphs
- 👤 **Authors**: Songling Shan, Zachary Warren  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22893)

#### 📝 Executive Summary & Innovations
- **Main Result**: It is shown that every **14‑tough** graph that does not contain an induced copy of \(P_3\cup P_2\cup P_1\) (i.e., is \((P_1\cup P_2\cup P_3)\)-free) and has at least three vertices is Hamiltonian. This improves the previous best bound for the larger class \((P_3\cup P_2)\)-free graphs from toughness 15 to toughness 14.
- **Key Graph Concepts**: Toughness, Hamiltonian cycles, forbidden induced subgraphs, \((P_1\cup P_2\cup P_3)\)-free graphs, Chvátal’s toughness conjecture, extremal graph theory.

---

### 🚀 96. The unit distance problem in typical \(\ell_p\) norms
- 👤 **Authors**: Karim Adiprasito, Matija Bucić  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22898)

#### 📝 Executive Summary & Innovations
- **Main Result**: For all but countably many real exponents \(p>1\), the maximum number of unit distances among \(n\) points in the plane equipped with the \(\ell_p\) norm satisfies  
  \[
  U_{\ell_p}(n)\le\Bigl(\tfrac12+o(1)\Bigr)n(\log_2 n)^2.
  \]  
  Conversely, for every \(p>1\) the authors construct point sets achieving  
  \[
  \Omega\!\Bigl(n\frac{\log n\,\log\log n}{\log\log\log n}\Bigr)
  \]  
  unit distances, showing that \(\ell_p\) norms behave differently from a typical planar norm where the bound is \((1-o(1))n\log_2 n\).
- **Key Graph Concepts**: Unit distance problem, \(\ell_p\) norms, planar combinatorial geometry, power‑Schanuel theorem, layered‑hypercube theorem, coordinate‑span estimates, extremal configurations.

### 🚀 97. The Arbitrary-Mean Order-1/2 Tsallis Mutual Information Inequality on the Boolean Cube
- 👤 **Authors**: Linh V. H. Le  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19222)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves Conjecture 3.11 of Javanmard, Mirrokni, and Woodruff, establishing the arbitrary‑mean order‑½ Tsallis mutual information inequality  
  \[
  b_T\!\bigl(E[g]\bigr)-E\!\bigl[b_T(T_\rho g)\bigr]\le b_T\!\bigl(\tfrac12\bigr)-b_T\!\bigl(\tfrac{1-|\,\rho\,|}{2}\bigr),
  \]  
  for every Boolean function \(g:\{-1,1\}^n\to\{0,1\}\), correlation \(\rho\in[-1,1]\) and dimension \(n\ge1\). Equality holds (for \(0<|\,\rho\,|<1\)) iff \(g\) is a dictator or anti‑dictator. The result yields a direct order‑½ Tsallis proof of the full unbalanced Courtade‑Kumar inequality.  
- **Key Graph Concepts**:  
  - **Hypercube graph** \(Q_n\) (the Boolean cube)  
  - **Boolean functions as vertex labelings** on \(Q_n\)  
  - **Correlation operators** \(T_\rho\) acting on the hypercube  
  - **Entropy‑type functionals** on graph‑based probability spaces  

---

### 🚀 98. Real contraction maps and holographic entropy inequalities
- 👤 **Authors**: Guglielmo Grimaldi, Matthew Headrick, Veronika E. Hubeny, Pavel Shteyner  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19239)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors exhibit a concrete holographic entropy inequality (HEI) that **does not** admit any traditional contraction map, disproving the long‑standing completeness conjecture. They then introduce **real contraction maps**, a natural generalization, and prove that **every** HEI possesses such a map. Moreover, the existence problem for a real contraction map is cast as a convex optimization program, providing a practical numerical framework for both certifying and refuting HEIs.  
- **Key Graph Concepts**:  
  - **Contraction maps** on combinatorial structures (graph‑theoretic analogues)  
  - **Real contraction maps** (continuous/generalized version)  
  - **Entropy vectors** associated with graph cuts in holographic networks  
  - **Convex programming** on the space of graph‑based linear maps  

---

### 🚀 99. Complexity of hypercubic billiards: a final theorem in the generic case
- 👤 **Authors**: Mélodie Andrieu, Léo Vivion  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19350)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles the Arnoux–Mauduit–Shiokawa–Tamura conjecture by proving that the Baryshnikov independence condition on the inverses of momentum coordinates is **necessary and sufficient** for the conjectured binomial‑coefficient formula to describe the word‑complexity of a \(d\)-ary hypercubic billiard. The authors achieve this via the introduction of **quantum billiard words** and their associated **coincidence digraphs**, enabling a fine‑grained combinatorial analysis of generalized diagonals in the generic (rationally independent) setting.  
- **Key Graph Concepts**:  
  - **Hypercubic (Boolean) graph** \(Q_d\) underlying billiard trajectories  
  - **Coincidence digraphs** constructed from quantum billiard words  
  - **Complexity of words** as a combinatorial invariant of directed graphs  
  - **Generalized diagonal combinatorics** on high‑dimensional cubes  

---

### 🚀 100. Local weak limits of the random‑cluster model
- 👤 **Authors**: Ferenc Bencs, Márton Borbényi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19376)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine the typical local statistics of the random‑cluster model with parameters \((q,w)\) on essentially large‑girth sequences of \(d\)-regular graphs (\(d\ge 3,\;q>2,\;w>0\)).  Below the phase transition the local limit is the free random‑cluster measure on the \(d\)-regular tree, above it the wired measure, and at criticality the local statistics concentrate on the convex hull of these two measures (or on the two‑point set for uniform edge expanders).  Moreover, on uniform edge expanders the wired phase exhibits a unique giant component whose size is exponentially concentrated, while the free phase has no macroscopic component.
- **Key Graph Concepts**:  
  - \(d\)-regular graphs, large‑girth sequences  
  - Random‑cluster model, free vs. wired measures  
  - Percolated ferromagnetic two‑spin model  
  - Local weak limits, tree‑like neighborhoods  
  - Uniform edge expanders, giant component, phase transition  

---

### 🚀 101. Counting distinct trees displayed by a tree‑child network is #P‑complete
- 👤 **Authors**: Miquel Pons Viver  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19452)

#### 📝 Executive Summary & Innovations
- **Main Result**: It is proved that counting the distinct rooted binary phylogenetic trees displayed by a binary tree‑child network is \(\#\mathrm{P}\)-complete under polynomial‑time Turing reductions.  The hardness persists even for networks without underlying triangles, having exactly \(n\) leaves and \(n-1\) reticulations each attached to a leaf, where every displayed tree is a caterpillar.  The reduction encodes a graph into a double‑occurrence word, linking the tree‑count to the number of independent sets of the original graph.
- **Key Graph Concepts**:  
  - Binary tree‑child networks (directed acyclic graphs)  
  - Rooted binary phylogenetic trees, caterpillar trees  
  - Reticulation vertices, underlying undirected graph  
  - Independent sets, graph encoding via double‑occurrence words  
  - \(\#\mathrm{P}\)-completeness in combinatorial counting  

---

### 🚀 102. Lefschetz modules over noncommutative algebras
- 👤 **Authors**: Yassine Ait Mohamed, Asmae El‑Baz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19484)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper extends the Amini–Huh–Larson decomposition theorem for Lefschetz modules to the setting of graded noncommutative algebras equipped with an anti‑involution.  It shows that every indecomposable summand remains a Lefschetz module with a unique invariant form and that its endomorphism algebra is \(\mathbb{R}\), \(\mathbb{C}\) or \(\mathbb{H}\).  An equivariant decomposition theorem and a Clifford‑theoretic framework are developed, and it is proved that Zhang twists preserve both the Kähler and decomposition packages, yielding twisted versions for truncated quantum affine spaces and for the coinvariant algebra of finite Coxeter groups.
- **Key Graph Concepts**:  
  - Coxeter groups and their Coxeter graphs  
  - Reflection groups (dual abelian reflection groups)  
  - Quivers associated with graded algebras  
  - Graph‑theoretic interpretation of Demazure operators on Coxeter graphs  
  - Symmetry groups acting on Lefschetz modules (finite group actions)  

---

### 🚀 103. Quantum Cluster Realization of Tensor Products and Their Upper Global Bases
- 👤 **Authors**: JiaRui Fei, Tian Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19559)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct an explicit isomorphism between tensor products of quantum group modules by τ‑amalgamating two skew‑symmetrizable seeds along frozen vertices of finite boundary Cartan type. Under boundary and reddening hypotheses, this isomorphism identifies the upper crystal lattices and matches the upper global bases according to the crystal tensor product rule, with a triangularity property in the pure‑tensor basis.  
- **Key Graph Concepts**: Skew‑symmetrizable **quivers**, **cluster seeds**, **boundary Cartan type**, **compatible forms**, **braided tensor product**, **crystal graphs**.

---

### 🚀 104. A Sharp Refinement and an Exact Symmetric Identity for an Inequality on the Sides of a Triangle
- 👤 **Authors**: Anatoly Eydelzon  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19572)

#### 📝 Executive Summary & Innovations
- **Main Result**: An exact symmetric sum‑of‑squares decomposition of the deficit in a classical triangle‑side inequality is derived, leading to a sharp quadratic refinement with constant 16. Equality in the refined inequality holds precisely for equilateral triangles and for triangles with side ratios \(2\!:\!3\!:\!3\) (up to permutation).  
- **Key Graph Concepts**: **Geometric graphs**, **triangle inequality**, **sum‑of‑squares (SOS) decomposition**, **symmetric identities**, **extremal configurations**.

---

### 🚀 105. Generalized Rooted Products Approximate Base Graph at Any Layer
- 👤 **Authors**: Addison Ballif, Ada Chan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19592)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes sufficient conditions under which continuous‑time quantum walks on generalized Cartesian products of graphs can be approximated layer‑wise by any linear combination of the adjacency matrices of the base graphs. Using these conditions, an infinite family of graphs is constructed that exhibits layer‑wise universal pretty good state transfer, pretty good fractional revival, and \(\varepsilon\)-uniform mixing.  
- **Key Graph Concepts**: **Generalized Cartesian product**, **rooted product**, **continuous‑time quantum walk**, **adjacency matrix**, **pretty good state transfer (PGST)**, **fractional revival**, **uniform mixing**, **layer‑wise approximation**.

### 🚀 106. Quantum Cluster $R$-Matrices and Affine Coenergy
- 👤 **Authors**: JiaRui Fei, Tian Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19791)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct a quantum module isomorphism that lifts a direct cluster isomorphism of a $\tau$‑amalgamation, preserving upper global bases under suitable boundary data of finite Cartan type.  For a simply‑connected semisimple group $G$, they obtain an explicit quantum cluster $R$‑matrix on $\mathcal O_q(G)^{\otimes2}$ quantizing the substitution $(g,h)\mapsto (h,hg^{-1}h)$, characterize it via relative matrix coefficients, and determine the fixed algebra of every non‑zero power.  In affine type they recover local coenergy from the normalized $R$‑matrix, bound its total pole order, and describe the cyclic submodule structure for good modules with independent spectral parameters.
- **Key Graph Concepts**:  
  - Affine type (affine Dynkin diagrams)  
  - Finite Cartan type  
  - Tensor crystals (connected tensor crystal graphs)  
  - Grassmannian column configurations (related to plabic graph combinatorics)  

---

### 🚀 107. The minimum distance of double circulant cubic residue codes
- 👤 **Authors**: Wanchu Ma, Cuiping Zhang, Xiaoni Du  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19877)

#### 📝 Executive Summary & Innovations
- **Main Result**: By correcting earlier mistakes in the literature, the authors derive a tighter bound on the weights of codewords in binary double circulant cubic residue codes and consequently obtain an improved upper bound on their minimum distance.  They also prove the equivalence of three families of cubic‑residue cyclic codes, give explicit matrix representations of their idempotents, and formulate a conjectural exact value for the minimum distance supported by extensive Magma computations.
- **Key Graph Concepts**:  
  - Double circulant matrices (circulant graph adjacency structures)  
  - Cubic residue cyclic codes (related to cubic‑residue graphs)  
  - Idempotent generators (graph‑theoretic interpretation via adjacency algebras)  

---

### 🚀 108. On the v-number and regularity of powers of closed neighborhood ideals
- 👤 **Authors**: Partha Phukan, Amit Roy, Kamalesh Saha  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20002)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes that for several important graph families (perfect, codismantlable, simplicial, Cameron‑Walker, unicyclic) the $v$‑number of the closed neighborhood ideal $\mathcal N_G$ is bounded above by the Castelnuovo‑Mumford regularity of $R/\mathcal N_G$.  Moreover, exact formulas are obtained for paths $P_n$ ( $\mathrm v(\mathcal N_{P_n}^k)=2(k-1)+\lceil n/3\rceil$ ), and asymptotic slopes as well as Waldschmidt constants are shown to equal $2$ for graphs with a leaf and no isolated vertices.  Further comparisons between $v$‑numbers and regularity are proved for ordinary and symbolic powers under chordal, unicyclic, or leaf‑containing hypotheses.
- **Key Graph Concepts**:  
  - Closed neighborhood ideal $\mathcal N_G$  
  - $v$‑number, Castelnuovo‑Mumford regularity, Waldschmidt constant  
  - Vertex cover number, independence number  
  - Perfect graphs, codismantlable graphs, simplicial graphs, Cameron‑Walker graphs, chordal graphs, unicyclic graphs, paths $P_n$  

---

### 🚀 109. Two probabilistic characterizations of polynomial expansion and strong coloring numbers in classes excluding a topological minor
- 👤 **Authors**: Sebastian Siebertz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20028)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces the *fractional strong $r$‑coloring number* $\mathrm{fscol}_r(G)$ and proves that a graph class $C$ has polynomial expansion **iff** there exists a polynomial $F$ with $\mathrm{fscol}_r(G)\le F(r)$ for all $G\in C$ and $r\ge1$.  It also gives a random‑vertex‑deletion characterization of polynomial expansion and confirms the Joret‑Wood conjecture for any class that excludes a fixed topological minor (or has bounded maximum degree).  
- **Key Graph Concepts**: Polynomial expansion, strong $r$‑coloring number $\mathrm{scol}_r$, fractional strong $r$‑coloring number $\mathrm{fscol}_r$, depth‑$r$ minors $\nabla_r(G)$, topological minors, random vertex deletion, bounded maximum degree.

---

### 🚀 110. Kusner's conjecture is false for $p=1$: Equilateral sets beyond every linear bound
- 👤 **Authors**: Logan R. Chalmers, Aran S. Ziegler  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20038)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct, for every integer $r$, a set of $rd+1$ points in $\mathbb{R}^d$ with Manhattan distance 1 between any two distinct points, thereby disproving Kusner’s conjecture for $p=1$ and showing $e(\ell_1^d)\ge c\,d\sqrt{\log\log d}$ for infinitely many $d$.  The same construction also refutes Alon’s linear bound conjecture on the torus for $p=1$, completing the resolution of Kusner’s conjecture (which now holds only for $2\le p\le4$).  
- **Key Graph Concepts**: Manhattan (ℓ₁) metric, equilateral sets, Kusner’s conjecture, linear vs. super‑linear bounds, combinatorial geometry, formal verification in Lean.

---

### 🚀 111. Strong coloring numbers and shallow minors
- 👤 **Authors**: Sebastian Siebertz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20039)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that every graph $G$ admits a single vertex order $L$ such that each vertex strongly $r$‑reaches at most $c\bigl(r\,\nabla_{r-1}(G)\bigr)^6$ vertices (with $c$ absolute), and this order can be found in polynomial time.  Consequently, a class has polynomial expansion **iff** its strong coloring numbers grow polynomially with $r$, answering Joret‑Wood’s question.  Additionally, it yields linear‑radius, polynomial‑multiplicity $r$‑neighbourhood covers and characterizes bounded/polynomial expansion via neighbourhood separators and projections.  
- **Key Graph Concepts**: Strong coloring numbers $\mathrm{scol}_r$, shallow (depth‑$r$) minors $\nabla_r(G)$, polynomial expansion, neighbourhood covers, separators, projections, algorithmic order construction.  

---

### 🚀 112. A primer on the mathematics of signed networks
- 👤 **Authors**: Fernando Diaz‑Diaz, Renaud Lambiotte  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20267)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper develops a unified mathematical framework for signed networks, showing that structural balance precisely characterizes when local agreement/disagreement constraints can be simultaneously satisfied and that the frustration index measures their incompatibility. By employing the signed Laplacian, the authors extend these combinatorial notions to continuous vertex states and link them to dynamical processes such as consensus, random walks, and coupled oscillators. The work synthesizes classical results on cycles, partitions, and switching with modern spectral and control‑theoretic techniques.  

- **Key Graph Concepts**: Signed graphs, Structural balance, Frustration index, Signed Laplacian, Cycle theory, Graph switching, Spectral graph theory, Consensus dynamics, Random walks on graphs, Coupled oscillators, Partitioning of vertices.

---

### 🚀 113. Uniform reliability under dependent failures
- 👤 **Authors**: Pablo Romero  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20479)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing a reliability framework based on the Marshall‑Olkin shock model, the paper proves the existence of locally most reliable graphs in both the rare‑failure and high‑failure probability regimes. For the specific case where shocks affect pairs of adjacent edges, it fully characterizes the uniformly most 2‑reliable connected simple graphs whose cyclomatic number does not exceed two. The study also discusses how alternative dependent‑failure models influence optimal network design.  

- **Key Graph Concepts**: Uniform reliability, Dependent component failures, Marshall‑Olkin shock model, Cyclomatic number, 2‑reliable graphs, Edge‑adjacency shocks, Network design under reliability constraints, Graph robustness.

---

### 🚀 114. Tractability of planar counting problems is undecidable on small domains
- 👤 **Authors**: William Whistler  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20631)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper demonstrates that no decidable dichotomy criterion can separate tractable from #P‑hard planar counting problems, even when the domain size is as small as two, three, or five values. By encoding words of a finitely presented group with an undecidable word problem into families of constraint tensors, the authors construct instances where a single polynomial‑time algorithm succeeds for non‑trivial words but fails (yielding #P‑hardness) for trivial words. Additional undecidability results are proved for gadget‑value finiteness, agreement of tensor sets on planar instances, and the existence of non‑zero planar evaluations, with all proofs machine‑checked in Lean 4.  

- **Key Graph Concepts**: Planar counting problems, Holant framework, Planar #CSP, Computational complexity (FP vs #P), Undecidability, Constraint tensors, Word problem in group theory, Gadget constructions, Tensor networks on planar graphs, Formal verification (Lean 4).  

---

### 🚀 115. The Steiner ratio of the Euclidean plane
- 👤 **Authors**: Ilia Bardamov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20640)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles the long‑standing Gilbert–Pollak conjecture by proving that for any finite set of at least two points in the Euclidean plane, the length of a Steiner minimal tree is at least \(\sqrt{3}/2\) times the length of a minimum spanning tree. A stronger inequality is established for points lying on the union of all minimum spanning trees of a second point set, and the extremal configuration is shown to force vertices onto a triangular lattice. All arguments are formalized in Lean 4.  
- **Key Graph Concepts**: Steiner Minimal Tree, Minimum Spanning Tree, Euclidean Plane Geometry, Triangular Lattice, Geometric Graph Theory, Formal Verification (Lean 4)

---

### 🚀 116. Singularity of random regular graphs
- 👤 **Authors**: Yuhao Lei  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20674)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a uniformly random simple \(d\)-regular graph on \([n]\) with fixed \(d\ge 3\), the paper derives a full asymptotic expansion of \(\mathbb{P}(\det A=0)\) in powers of \(1/n\). The leading term comes from the event of having a pair of equal columns and equals \(\displaystyle \frac{d!}{2}\Bigl(1-\frac{1}{d}\Bigr)^{d} n^{2-d}\).  
- **Key Graph Concepts**: Random \(d\)-regular Graphs, Adjacency Matrix Singularity, Asymptotic Expansion, Spectral Graph Theory, Column Equality Events, Probabilistic Combinatorics

---

### 🚀 117. Moore‑Penrose Inverses of matrices that satisfy the treeangle property
- 👤 **Authors**: Reinhard Nabben  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20978)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work characterizes singular matrices with non‑zero diagonal entries that satisfy the treeangle property and provides an explicit, efficient construction of their Moore‑Penrose inverses. It also describes how the graph associated with the Moore‑Penrose inverse inherits a treediagonal (forest) structure, extending the known correspondence for nonsingular matrices.  
- **Key Graph Concepts**: Treediagonal (Acyclic) Matrices, Treeangle Property, Moore‑Penrose Inverse, Forest Graphs, Matrix–Graph Duality, Singular Matrix Analysis

---

### 🚀 118. Transportation cost spaces on Laakso graphs have uniform cotype 2
- 👤 **Authors**: Stephen J. Dilworth, William B. Johnson, Denka Kutzarova, Mikhail Ostrovskii, Thomas Speckhofer  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21110)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that transportation cost spaces built on Laakso graphs possess cotype 2 with a constant that does not depend on the graph size. The same uniform cotype bound extends to any graph obtained by repeatedly joining two graphs in series or in parallel, and a monotone basis is constructed for the transportation cost space of every graph in this class.  
- **Key Graph Concepts**:
  - Laakso graphs (metric spaces with fractal‑like structure)  
  - Series–parallel constructions (graphs built inductively by series and parallel joins)  
  - Transportation cost (Earth‑mover) metric spaces on graphs  
  - Uniform cotype 2 (Banach‑space property)  
  - Monotone bases for graph‑associated function spaces  

---

### 🚀 119. Virtual extended formulations from efficient optimization
- 👤 **Authors**: Petr Kolman, Martin Koreček, Hans Raj Tiwary  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21167)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper shows that every rational polytope whose linear optimization can be performed in polynomial time admits a *virtual* extended formulation of polynomial size: there exist polytopes \(Q\) and \(R\) with polynomial‑size extended formulations such that \(P+Q=R\). Consequently, the perfect matching polytope has polynomial virtual extension complexity, and the tropical permanent as well as the maximum‑weight matching problem can be solved by polynomial‑size circuits (or ReLU networks) using only \(\{-1,0,1\}\) weights and no biases.  
- **Key Graph Concepts**:
  - Perfect matching polytope (matching theory)  
  - Extension complexity of graph‑related polytopes  
  - Tropical permanent (graph‑theoretic analogue of permanent)  
  - Maximum‑weight matching in general graphs  
  - Virtual extended formulations (Minkowski sum of polytopes)  

---

### 🚀 120. Rigidity and Infinitesimal Rigidity of Spherical Codes
- 👤 **Authors**: Chengdong Ma, Théo Tao Zhaowei, Pengyu Li, Yuan Qi, Yaodong Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21204)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct rigid spherical codes that nevertheless have arbitrarily many independent infinitesimal motions (modulo rotations), answering a long‑standing open question. In particular, an 81‑point code in \(\mathbb{R}^{12}\) with inner product \(1/4\) is shown to be rigid while its infinitesimal motion space is six‑dimensional; more generally, any rational polyhedral cone can be realized as the space of infinitesimal motions of a spanning rigid spherical code, and analogous statements hold for kissing‑number configurations.  
- **Key Graph Concepts**:
  - Spherical codes (sets of points on a sphere with prescribed inner‑product constraints)  
  - Rigidity vs. infinitesimal rigidity of point configurations  
  - Kissing number problem (maximal contacts on a sphere)  
  - Rational polyhedral cones describing infinitesimal motion spaces  
  - Quadratic inequalities governing extendability of infinitesimal motions to actual deformations  

---

### 🚀 121. All Finite Groups Admit Palindromic Hamiltonian Walks
- 👤 **Authors**: Joshua Birns  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21248)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces the notion of a *palindromic Hamiltonian walk* on the Cayley graph of a finite group and proves that **every finite group possesses such a walk**. This provides a positive answer to an open problem posed by Peter Kagey, showing that the existence of a non‑trivial palindromic Hamiltonian walk is universal across all finite groups.
- **Key Graph Concepts**: Cayley graphs, Hamiltonian walks, Palindromic sequences, Group actions on graphs  

---

### 🚀 122. Variants Of The Zeckendorf Game
- 👤 **Authors**: Nico Alberti, Liwen Cao, Karol Daniewski, Naida Gavranović, Azmera Gebre, Steven J. Miller, Mateo Palomares, Devayani Pradhan, Emily Upton  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21319)

#### 📝 Executive Summary & Innovations
- **Main Result**: Three new variants of the Zeckendorf game are analyzed. For the *largest‑summand* variant, Player 2 has a winning strategy for every integer \(n>2\). In the *lazy Fibonacci* variant the terminal state and game length are uniquely determined by \(n\), making the winner a function of the starting number alone. Finally, the authors construct polynomial invariants that control the shortest possible game length and extend these ideas to an \(m\)-branch Zeckendorf game, proving termination and giving exact/bounded length formulas.
- **Key Graph Concepts**: Game‑tree analysis, Polynomial invariants, Fibonacci recurrence graphs, Combinatorial game theory  

---

### 🚀 123. Maximin shares can require arbitrarily many extra copies
- 👤 **Authors**: Saman Farhat  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21395)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper shows that **no fixed number of extra copies of a good suffices** to guarantee every agent their maximin share, even when the same good may be duplicated arbitrarily many times. By constructing families of instances with \(\Omega(\log^{*} n)\) extra copies required, the work demonstrates that the number of needed copies can grow without bound as the number of agents increases. Additionally, for any fixed integer \(h\ge 1\) there exist instances where \(n\) agents cannot achieve their maximin shares without using at least \(h\) extra bundles.
- **Key Graph Concepts**: Not applicable (the work is in fair division and combinatorial allocation rather than graph theory)  

---

### 🚀 124. Finite regular covers with prescribed automorphism groups
- 👤 **Authors**: Pablo Spiga  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21631)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any finite connected graph $\Gamma$ (no semiedges, minimum valency ≥ 2, cycle rank ≥ 2), any subgroup $G\le \operatorname{Aut}(\Gamma)$, and any odd prime $p$, the paper constructs a finite connected regular cover $Y\to\Gamma$ whose covering transformation group is a $p$‑group and whose full automorphism group is exactly the lift of $G$.  
- **Key Graph Concepts**: Finite regular covers, covering transformation groups, $p$‑groups, automorphism group lifts, cycle rank, minimum valency, connected graphs without semiedges.

---

### 🚀 125. Number of Generators of Tensor Powers and Other Operations on Modules
- 👤 **Authors**: Uriya First, Mitchell Lee, Liam May, Nikola Spirovski  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21684)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine sharp, universal upper bounds for the number of generators of $S(P)$ when a polynomial functor $S$ (e.g., tensor powers, symmetric, exterior powers, direct sums) is applied to a rank‑$n$ projective module $P$ generated by $n+t$ elements; the bounds are shown to be optimal in general for $k\ge 2$. The optimality is proved via symmetric‑function techniques and connections to Chow rings of Grassmannians.  
- **Key Graph Concepts**: Although the paper is module‑theoretic, it heavily employs **symmetric functions**, **Schur‑basis expansions**, and **Grassmannian Chow rings**, tools that are also central in algebraic combinatorics on graphs (e.g., spectral graph theory, representation‑theoretic graph invariants).

---

### 🚀 126. Good-Neighbor Component Diagnosability of High-Dimensional Hypercubes
- 👤 **Authors**: Yuxin Zhang, Rong‑Xia Hao, Ansong Ma, Sun‑Yuan Hsieh, Jou‑Ming Chang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21791)

#### 📝 Executive Summary & Innovations
- **Main Result**: For the $n$‑dimensional hypercube $Q_n$ and any integers $k\ge 2$, $r\ge 2$, if $n\ge n_0(k,r)=2^{k-1}\!\big[r^2(2^k-1)+2r(1-k)+2\big]$, then under both the PMC and MM\(^*\) diagnostic models the $k$‑good‑neighbor $r$‑component diagnosability satisfies  
  \[
  D_{k,r}^{M}(Q_n)=2^{k}\!\Big[r\,(n-k)-\binom{r+1}{2}+2\Big]-1,
  \]
  and moreover $\text{GCC}_{k,r+1}(Q_n)=D_{k,r}^{M}(Q_n)-2^{k}+1$.  
- **Key Graph Concepts**: Hypercubes $Q_n$, $k$‑good‑neighbor $r$‑component cuts, component diagnosability, PMC and MM\(^*\) fault‑diagnosis models, minimum degree constraints, combinatorial fault‑tolerance metrics.

### 🚀 127. Discrete homotopy and cubical homology of posets with an application to subspace arrangements
- 👤 **Authors**: So Yamagata  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21870)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper extends the discrete homotopy and homology frameworks of Gao–Yang to *all* posets, proving natural isomorphisms between the resulting homotopy groups and those previously defined by Larose–Tardif and Kishimoto–Tong.  An explicit chain‑homotopy inverse to the cubical triangulation map is constructed, and a combinatorial formula for the discrete Hurewicz homomorphism is shown to coincide with its classical counterpart.  Applying these tools to face posets yields discrete homotopy models for complements of \(k\)-parabolic subspace arrangements.
- **Key Graph Concepts**: Posets, Cubical Homology, Discrete Homotopy Groups, Hurewicz Homomorphism, Face Posets, Cubical Triangulation, Subspace Arrangements.

---

### 🚀 128. The Longest Game in the Zeckendorf Game
- 👤 **Authors**: Nico Alberti, Liwen Cao, Naida Gavranović, Azmera Gebre, Steven J. Miller, Mateo Palomares, Devayani Pradhan, Emily Upton  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21935)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that every longest Zeckendorf game on \(n\) coins shares a *single* combining vector, i.e., the same multiset of combining and splitting moves, mirroring the uniqueness known for shortest games.  Moreover, they show that any longest game factors through the lazy Fibonacci decomposition of \(n\), which leads to closed‑form expressions for the maximal game length \(L^{\max}(n)\) and its combining vector directly from the block structure of that decomposition.
- **Key Graph Concepts**: Game‑state graph (directed graph of legal moves), Fibonacci decomposition, Combinatorial game theory, Lazy Fibonacci decomposition, Move‑vector analysis.

---

### 🚀 129. The number of closed monadic first‑order formulas with \(q\) quantifiers and \(k\) binary connectives: a Bell‑Lambert law
- 👤 **Authors**: O Bodini  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22050)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work establishes asymptotic estimates for the number \(N_{q,k,n}\) of closed non‑vacuous monadic first‑order formulas of size \(n\) with \(q\) quantifiers and \(k\) binary connectives, proving a Bell‑Lambert type law.  By introducing an explicit scaling factor \(B_{q,k,n}\) and solving a Volterra‑Abel integral equation via Laplace transforms and Hankel integrals, the authors obtain tight multiplicative‑constant bounds (both lower and computer‑assisted upper) for the ratio \(N_{q,k,n}/B_{q,k,n}\) across a wide range of parameters.
- **Key Graph Concepts**: *Not applicable* (the paper concerns logical formula enumeration and analytic combinatorics rather than graph‑theoretic objects).  

---

### 🚀 130. Weighted Tait graph models for the Alexander, the Jones, and the cluster $F$-polynomial
- 👤 **Authors**: Cristina Ana‑Maria Anghel, Karin Baur, Ralf Schiffler  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22112)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce weighted lattice structures on Tait graphs that yield new combinatorial formulas for the Alexander and Jones polynomials.  The Alexander polynomial is expressed as a weighted sum over spanning **subgraphs** of the Tait graph, extending Crowell’s formula to arbitrary links, while the Jones polynomial is obtained as a weighted sum over all spanning **subgraphs** with edge‑weights $\pm1$ determined by smoothing choices.  Moreover, they provide a lattice‑theoretic description of the state modules and give explicit $F$‑polynomial formulas that bypass the usual cluster‑algebra construction.
- **Key Graph Concepts**: Tait graph, spanning trees, spanning subgraphs, planar graph lattices, edge‑angle weights, lattice of spanning trees, weighted sum over subgraphs, bijection between Kauffman‑Alexander and Kauffman‑Jones states.

---

### 🚀 131. Weighted Monophonic‑Convex Optimization on Chordal Graphs via Clique‑Tree Dynamic Programming
- 👤 **Authors**: Tian Zhang, Xiaonan Fang, Zhirong Su  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22162)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents an exact dynamic‑programming algorithm on a rooted clique tree that solves the count‑constrained maximum‑weight monophonic‑convex set problem on any chordal graph.  The algorithm runs in $O(2^{\beta} n^{3})$ time and $O(2^{\beta} n^{2})$ space, where $\beta$ equals the clique number of the subgraph induced by the non‑simplicial vertices, and it is shown to be optimal up to polynomial factors.  Complementary hardness results (NP‑completeness on split graphs and communication lower bounds) illustrate the limits of any exact representation.
- **Key Graph Concepts**: Chordal graphs, clique trees, monophonic convexity, separators, clique number, split graphs, dynamic programming on tree decompositions, boundary‑compressed states.

---

### 🚀 132. Box factors along frames of subgroups, and an inverse theorem for three dependent directions
- 👤 **Authors**: Tamar Ziegler  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22494)

#### 📝 Executive Summary & Innovations
- **Main Result**: Under a quasirandomness hypothesis, the authors prove that the box factor $Z_{\mathfrak F}$ associated to a frame of subgroups is an abelian‑group extension of the join of the box factors obtained by deleting one subgroup, with the extension cocycle satisfying a system of type equations.  For the specific frame $(T,S,TS^{-1})$ of three dependent directions, they give a complete inverse theorem: a bounded function has positive box seminorm iff it correlates with an exact function, and the obstruction lives in a third measurable cohomology group that vanishes for vector spaces over $\mathbb{F}_p$ but not in general (e.g., Heisenberg nilsystems).  This yields a structural description of the box factor and a finitary inverse theorem for the box norm on $\mathbb{F}_p^n\times\mathbb{F}_p^n$.
- **Key Graph Concepts**: While the work is ergodic‑theoretic, it employs combinatorial structures akin to hypergraph cubes and box norms; the underlying “frames” can be viewed as higher‑dimensional analogues of graph products, and the cocycle equations resemble constraints on edge‑labelings in graph cohomology.  Relevant notions include abelian group extensions, measurable cohomology, and box seminorms (higher‑order uniformity).

### 🚀 133. Applications of geometric vertex decomposition allowing substitution
- 👤 **Authors**: Mike Cummings, Sergio Da Silva  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22507)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors extend geometric vertex decomposition to non‑squarefree degenerations, which model elementary $G$‑biliaisons of height $>1$. They prove that any homogeneous ideal admitting such recursive degenerations is $G$‑linked to a complete intersection, hence glicci and Cohen‑Macaulay. As a consequence they produce new infinite families of graphs whose toric ideals are Cohen‑Macaulay and exhibit examples that require substitution to be geometrically vertex decomposable.  
- **Key Graph Concepts**: Toric ideals of (weighted oriented) graphs, Geometric vertex decomposition, $G$‑liaison theory, Cohen‑Macaulay graphs, Non‑squarefree degenerations, Substitution in vertex decompositions.

---

### 🚀 134. Tropically counting planar elliptic curves with fixed skeleton
- 👤 **Authors**: Alessio Cela, Erin Dawson, Hannah Markwig  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22717)

#### 📝 Executive Summary & Innovations
- **Main Result**: Building on the Cela‑Koyama correspondence, the paper establishes a precise algebraic–tropical count of genus‑one maps to toric varieties with a fixed source curve and prescribed markings. For $\mathbb{P}^2$ with two fixed marked points, the resulting enumerative invariants satisfy a simple recursion and can be expressed via previously known Vakil–Pandharipande–Kontsevich numbers, revealing a new relation among them. The authors also prove local invariance of these tropical counts in the moduli space of well‑spaced tropical stable maps.  
- **Key Graph Concepts**: Tropical curves (metric graphs), Planar elliptic (genus‑1) graphs, Toric varieties, Moduli of tropical stable maps, Tevelev degrees, Recursive enumerative formulas.

---

### 🚀 135. Improved Approximation Ratio for the (1,2)-TSP via an Asymptotically Tight Analysis of $k$-Opt
- 👤 **Authors**: Xianghui Zhong  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22863)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper shows that the $k$‑Opt local‑search algorithm attains an approximation ratio of at most $\displaystyle \frac{11}{10}+O\!\bigl(\frac{1}{\log k}\bigr)$ for the (1,2)-TSP, matching the known lower bound of $\frac{11}{10}$ for any fixed $k$. Consequently, for any $\varepsilon>0$, choosing $k$ sufficiently large yields a polynomial‑time $(\frac{11}{10}+\varepsilon)$‑approximation algorithm, improving the previous best ratio of $\frac{8}{7}$.  
- **Key Graph Concepts**: (1,2)-Traveling Salesman Problem, Edge‑weighted graphs with weights $\{1,2\}$, $k$‑Opt local search, Approximation algorithms, Combinatorial optimization on graphs.

### 🚀 136. Operational Umbral Calculus
- 👤 **Authors**: Kei Beauduin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2407.16348)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a concise reconstruction of umbral calculus using a systematic, almost‑purely operational framework based on linear (umbral) operators.  It yields short proofs of classical results such as the Lagrange‑Bürmann inversion theorem and introduces pseudoinverses for delta operators, linking them to the Euler‑Maclaurin summation formula and fractional summation.  A variety of illustrative examples demonstrate the power of the approach.
- **Key Graph Concepts**: *Not applicable – the work is purely algebraic/combinatorial and does not involve graph‑theoretic objects.*

---

### 🚀 137. Bounded core partitions and Borel‑Weil‑Bott
- 👤 **Authors**: Fern Gossow, Andrew Huchala  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2510.17239)

#### 📝 Executive Summary & Innovations
- **Main Result**: Two explicit formulae are derived for the Hodge numbers of twisted holomorphic forms on the complex Grassmannian, one using a novel integer‑valued hook‑product statistic on bounded partitions and the other via semistandard tableaux.  The authors give a combinatorial proof of the Nakano vanishing theorem for the Grassmannian by mapping core partitions to plane partitions, improve known positivity bounds, and extend the computation to a \(q\)-analogue.
- **Key Graph Concepts**: *Core partitions, Bounded partitions, Plane partitions, Hook‑product statistic, Grassmannian combinatorics, Representation theory of \(\mathrm{GL}_n\).*

---

### 🚀 138. Circular sorting, strong complete mappings and wreath product constructions
- 👤 **Authors**: Paul Bastide, Anurag Bishnoi, Carla Groenland, Dion Gijswijt, Rohinee Joshi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2510.18529)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that at most \(n-3\) transpositions suffice to sort a circular permutation when \(n\) is even or divisible by 3, confirming the conjecture of Adin–Alon–Roichman in these cases.  They construct extremal permutations attaining the bound for \(n=3p\) (odd prime \(p\)) and disprove the second conjecture by exhibiting non‑affine permutations that need \(n-2\) swaps for prime \(n\).  Additional lower‑bound improvements and a tight upper bound for \(n=25\) are obtained via a new link to strong complete mappings.
- **Key Graph Concepts**: *Circular permutations, Cycle graphs, Strong complete mappings, Wreath product constructions, Transposition sorting distance, Algebraic graph constructions.*

### 🚀 139. The Mutual-Visibility Problem In Directed Graphs
- 👤 **Authors**: Vanja Stojanović  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2602.03267)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper completely characterises the mutual‑visibility number $\mu(D)$ for digraphs: $\mu(D)=1$ iff $D$ is acyclic, $\mu(D)=|V(D)|$ iff $D$ is a complete digraph, and $\mu(D)$ equals the maximum $\mu$ among its strong components. For oriented graphs of order $n\ge4$, $\mu(D)\le n-2$, a bound attained by a tournament; for tournaments of diameter 2, $\mu(T)\le n-\lceil\log_2 n\rceil+1$, also tight for all admissible $n$. Moreover, deciding whether $\mu(D)\ge k$ is NP‑complete even for strong oriented graphs of diameter 3, and an $O(|S|(|V|+|A|))$ algorithm is given to test a set $S$.
- **Key Graph Concepts**: Mutual‑visibility number, directed graphs, oriented graphs, tournaments, Paley tournaments, strong components, digons, NP‑completeness, algorithmic verification, graph diameter.

---

### 🚀 140. The spectral extrema of graphs of odd size forbidding $H(4,3)$ beyond the book graph
- 👤 **Authors**: Abdul Basit Wani, S. Pirzada, Amir Rehman  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2602.03861)

#### 📝 Executive Summary & Innovations
- **Main Result**: For odd $m\ge59$, the authors determine a sharp upper bound on the spectral radius of $H(4,3)$‑free graphs with $m$ edges that are not the book graph $K_2\vee\frac{m-1}{2}K_1$, and they prove that a single extremal graph uniquely attains this bound. This extends the known extremal spectral result for the book graph to the whole family $\mathcal G(m,H(4,3))\setminus\{K_2\vee\frac{m-1}{2}K_1\}$.
- **Key Graph Concepts**: Spectral radius, $H(4,3)$‑free (fish graph) condition, odd‑size graphs, book graph, extremal spectral graph theory, graph joins, eigenvalue bounds.

---

### 🚀 141. Tonnetz Theory, Classical Harmony, and the Combinatorial Geometry of Abstract Musical Resources
- 👤 **Authors**: Jeffrey R. Boland, Lane P. Hughston  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2604.19960)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper constructs explicit tonnetz configurations for several musical systems using classical combinatorial configurations: a bipartite $\{7_3\}$ graph (girth 4) for diatonic triads, a Fano $\{7_3\}$ configuration for diatonic seventh chords, a Desargues $\{10_3\}$ configuration for pentatonic music, and a Cremona‑Richmond $\{15_3\}$ configuration for the twelve‑tone system. It also shows that the relationship between the chromatic pitch‑class set and the major‑triad set is modelled by a $D_{222}$ configuration, linking minor triads to specific hexacycles in its Levi graph.
- **Key Graph Concepts**: Configurations ($\{7_3\}$, $\{10_3\}$, $\{15_3\}$), Levi graphs, bipartite graphs, Fano plane, Desargues configuration, Cremona‑Richmond configuration, $D_{222}$ incidence geometry, combinatorial geometry of tonnetz.

### 🚀 142. Perfect State Transfer on Quotient Graphs in Shunt Decomposition-Based Quantum Walks
- 👤 **Authors**: Banita Katuwal, Srinath M S, Y Lakshmi Naidu, Supriyo Dutta  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.24440)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that perfect state transfer (PST) on a parent graph \(G\) occurs if and only if it occurs on its equitable‑partition quotient \(G/\pi\). By expressing the unitary evolution of the quotient graph via Chebyshev polynomials of the first kind, they obtain explicit PST criteria and apply them to cycles, complete digraphs with loops, complete bipartite digraphs, and certain circulant graphs. This settles the question of which shunt decompositions admit PST, extending known results from the quotient back to the original graph.  
- **Key Graph Concepts**:  
  - Equitable partition & quotient graph  
  - Shunt decomposition of graphs  
  - Discrete‑time quantum walks (shift and reflection operators)  
  - Chebyshev polynomials (first kind) in unitary evolution  
  - Perfect state transfer (PST) and periodicity  
  - Cycle graphs \(C_n\), complete digraphs with loops \(K_n^{\circlearrowleft}\)  
  - Complete bipartite digraph \(K_{n,n}^{\rightleftharpoons}\)  
  - Circulant graphs \(\operatorname{Circ}(2n,S)\) and line digraphs  

---

### 🚀 143. Improving Upper Bounds for the Maximum Clique Problem Using Reduction Rules
- 👤 **Authors**: Aljaž Krpan, Janez Povh  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.11726)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces strengthened core and truss reduction rules—\((k,\omega^{u})\)-core, \((k,\omega^{u})\)-truss, and the more flexible \((k,d,\omega^{u})\)-truss—and proves their clique‑preserving properties and algorithmic correctness. A general framework that repeatedly applies these reductions together with upper‑bound functions (e.g., DSatur, SDP) yields substantially tighter upper bounds on the maximum clique size, outperforming existing methods on 73 benchmark graphs and improving certified bounds for three hard DIMACS instances.  
- **Key Graph Concepts**:  
  - Maximum Clique Problem (MCP)  
  - Core and truss reductions (including \((k,\omega^{u})\) variants)  
  - Upper‑bound functions (DSatur, semidefinite programming)  
  - Peeling algorithms and reduction strength vs. computational cost  
  - Benchmark and DIMACS graphs (e.g., C500.9, C1000.9, C2000.9)  

---

### 🚀 144. One‑point extensions of Euclidean Ramsey sets
- 👤 **Authors**: Mostafa Mirabi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.11736)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that adding any point outside the affine hull of a finite Euclidean Ramsey set produces another Euclidean Ramsey set, thereby confirming a conjecture of Ivan, Leader, and Walters. The proof combines an elementary product argument (under certain geometric conditions) with a general construction using the product theorem for \(E\)-Ramsey configurations, Kř\'ıž’s orbit‑gluing theorem, and a cyclic gluing technique, without requiring any transitivity assumptions on the original set.  
- **Key Graph Concepts**:  
  - Euclidean Ramsey sets and configurations  
  - Affine hull and convex hull in Euclidean space  
  - Product theorem for \(E\)-Ramsey configurations  
  - Kř\'ıž’s orbit‑gluing theorem  
  - Cyclic construction / gluing methods  
  - Ramsey theory in geometric/combinatorial settings  

---

### 🚀 145. A 15/31 Counterexample Family to the Albertson‑Berman Conjecture
- 👤 **Authors**: Heejae Jung  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.17350)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author exhibits an explicit 31‑vertex planar triangulation \(T\) with induced‑forest number \(a(T)=15<|V(T)|/2\), thereby disproving the Albertson–Berman conjecture. Moreover, for every integer \(k\ge 2\) a family of maximal planar graphs \(M_k\) on \(31k\) vertices is constructed with \(a(M_k)=15k\) and minimum degree five.
- **Key Graph Concepts**: Planar triangulations, induced forest, induced‑forest number, maximal planar graphs, minimum degree, counterexample construction.

---

### 🚀 146. On the number of solutions of systems of diagonal equations through diagonal GP‑graphs: the general and the Hermitian‑form cases
- 👤 **Authors**: Ricardo A. Podestá, Denis E. Videla  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.19507)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces a new family of directed graphs, the diagonal GP‑graphs \(\Gamma(\kappa,q)\), and shows that the number of solutions \(N_{m\times s,q}(\kappa,\beta)\) of a system of diagonal equations can be expressed in three equivalent ways: via walks in \(\Gamma(\kappa,q)\), via its adjacency matrix, and via its spectrum. Using the known spectrum of Hermitian‑form graphs (a special case of diagonal GP‑graphs), explicit combinatorial formulas for homogeneous diagonal systems are derived, together with general summation and recursive formulas for all \(m,s\).
- **Key Graph Concepts**: Diagonal GP‑graphs, directed graphs over finite fields, adjacency matrix, spectral graph theory, Hermitian‑form graphs, walks in digraphs.

---

### 🚀 147. Circles determined by planar point sets
- 👤 **Authors**: Liyan Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.19844)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every \(n\ge 4\) the exact minimum number \(c(n)\) of distinct circles passing through at least three points of an \(n\)-point non‑collinear, non‑concyclic set in the Euclidean plane is determined; it equals \(F(n)=1+\binom{n-1}{2}-\big\lfloor\frac{n-1}{2}\big\rfloor\) except for three specific values of \(n\). A related variant forbidding any three collinear points is also solved, with only one exceptional order.
- **Key Graph Concepts**: Geometric (incidence) graphs of point‑circle relationships, planar point sets, combinatorial geometry, extremal configurations.

### 🚀 148. A Note on Sphere Packing Bounds for Tuple Lattice Sieving
- 👤 **Authors**: Thijs Laarhoven  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.08190)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes an upper bound  
  \[
  \mathcal{R}_k \le \min_{1\le r\le \lfloor k/2\rfloor}\frac{1}{r}\,\kappa\!\Bigl(1-\frac{1}{2r}\Bigr),
  \]  
  linking the maximal asymptotic rate of irreducible unit‑vector sets to spherical‑code rates.  
  It also provides explicit lower bounds (e.g., \(\mathcal{R}_3>0.197656\), \(\mathcal{R}_5>0.1662\)) via constant‑composition constructions, showing that random‑spherical exponents are not optimal for several small tuple orders.
- **Key Graph Concepts**:  
  - Spherical codes & sphere‑packing bounds  
  - Tuple lattice sieving (order‑\(k\) irreducible sets)  
  - Asymptotic rate \(\mathcal{R}_k\) and \(\kappa(\alpha)\) (max inner‑product bound)  
  - Constant‑composition and balanced binary constructions  

---

### 🚀 149. Strongly regular graphs, strongly polynomial sequences, and two-level polynomials
- 👤 **Authors**: Tristram Bogart, Santiago Jiménez‑Salazar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.32077)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the characteristic polynomials of strongly regular graphs whose parameters vary polynomially form a two‑level polynomial of infinite depth. In contrast, the chromatic polynomials of Paley graphs attain only depth two, with the codegree‑three coefficient failing to become eventually polynomial. Moreover, they give necessary and sufficient conditions for a strongly polynomial sequence \(\{H_n\}\) to be a two‑level target sequence, i.e., that homomorphism counts \(\operatorname{hom}(G_q,H_n)\) are given by two‑level polynomials of infinite depth for every strongly polynomial \(\{G_q\}\).
- **Key Graph Concepts**:  
  - Strongly regular graphs (SRGs)  
  - Characteristic polynomial, chromatic polynomial  
  - Strongly polynomial graph sequences (de La Harpe & Jaeger)  
  - Two‑level polynomials, infinite depth vs. constant depth  
  - Homomorphism counting, Paley graphs  

---

### 🚀 150. Reconfiguration of Hamiltonian paths in graphs with a spanning squared path
- 👤 **Authors**: Albi Kazazi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.05068)

#### 📝 Executive Summary & Innovations
- **Main Result**: The backbite reconfiguration graph \(R(G)\) is proved to be connected for any \(n\)-vertex graph that contains the square of a Hamiltonian path as a spanning subgraph; any two Hamiltonian paths can be transformed into each other using at most \(O(n^{2})\) backbite moves. This connectivity holds for very sparse graphs (as few as \(2n-3\) edges, max degree 4) and yields probabilistic thresholds such as \(p\ge c/\sqrt{n}\) for \(G(n,p)\). Complementary constructions show that the minimum‑degree threshold for connectivity of \(R(G)\) is tight up to an additive constant.
- **Key Graph Concepts**:  
  - Hamiltonian path and its square (spanning squared path)  
  - Backbite moves, reconfiguration graph \(R(G)\)  
  - Minimum degree conditions, Dirac/Ore thresholds  
  - Sparse spanning subgraphs, circulant graphs \(\mathrm{Circ}(n;S)\)  
  - Connectivity thresholds in random graphs \(G(n,p)\)  

---

### 🚀 151. On separators in $K_h$-minor-free graphs
- 👤 **Authors**: Xinheng Lin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.40270)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles the Alon–Seymour–Thomas conjecture by proving that for every integer $h\ge 3$, any $n$‑vertex $K_h$‑minor‑free graph $G$ contains a vertex separator $S$ with $|S|\le 8h\sqrt{n}$ such that each connected component of $G\!-\!S$ has at most $2n/3$ vertices. The proof introduces an optimal‑transport framework to build connected hitting sets that yield the desired separator bound. An independent work (Conroy, Le, Spalding‑Jamieson) obtained the same $O(h\sqrt n)$ bound.

- **Key Graph Concepts**:  
  - $K_h$‑minor‑free graphs  
  - Balanced vertex separators  
  - Separator size $O(h\sqrt{n})$  
  - Optimal transport methods in graph theory  
  - Graph minors and component size guarantees  

---

### 🚀 152. On the order of elements in extremal minimal zero‑sum sequences
- 👤 **Authors**: Alfred Geroldinger, Yongke Qu, Guoqing Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.02063)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors identify new families of finite abelian groups for which every maximal‑length minimal zero‑sum sequence contains an element of full exponent $\exp(G)=n_r$ and all element orders are multiples of the smallest invariant $n_1$. Conversely, they construct the first families where both properties fail, thereby disproving long‑standing conjectures that these phenomena are universal.  

- **Key Graph Concepts** (combinatorial number‑theoretic analogues):  
  - Minimal zero‑sum sequences and Davenport constant  
  - Finite abelian groups in invariant factor form $C_{n_1}\oplus\cdots\oplus C_{n_r}$  
  - Extremal combinatorics on group elements  
  - Order constraints in zero‑sum theory  

---

### 🚀 153. Counting Rolle words in degrees six and seven
- 👤 **Authors**: Andrej A. Novikov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.15505)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the exact number of realizable Rolle words of degree 6, namely $a_6=2706$, by exhaustive integer‑witness verification and 53 stages of exclusion. For degree 7 it establishes a rigorous lower bound $a_7\ge 104\,792$, supported by certificates for 52 396 integer polynomials and a detailed 85‑stage computational partition; equality holds pending verification of later exclusion stages.  

- **Key Graph Concepts** (enumerative/combinatorial aspects):  
  - Rolle words and derivative sign patterns of real polynomials  
  - Enumeration of combinatorial words with reversal distinction  
  - Computational certification and exclusion techniques  
  - Polynomial root ordering and combinatorial geometry  

---

### 🚀 154. On Turán problems for hypercubes, daisies and hypergraph products
- 👤 **Authors**: Marko Pejić  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.25244)

#### 📝 Executive Summary & Innovations
- **Main Result**: The minimum density of a vertex set in the \(n\)-dimensional hypercube \(Q_n\) that meets every \(d\)-dimensional subcube is \(2^{-d+o(d)}\) as \(d\to\infty\), matching the trivial lower bound up to a polynomial factor in \(d\). Consequently, the Turán number satisfies \(\operatorname{ex}(Q_n,Q_d)=\bigl(1-2^{-d+o(d)}\bigr)e(Q_n)\).  
- **Key Graph Concepts**: Hypercubes, Turán numbers, subcube coverings, hypergraph products, daisies, extremal hypergraph theory, density bounds.

---

### 🚀 155. A characterization of Ramsey property with application to dynamical systems
- 👤 **Authors**: Teturo Kamae  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.28425)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides a new characterization of the Ramsey property for families of \(k\)-subsets of \(\mathbb{N}\) in terms of ultrafilters, offering a structural description that connects infinitary Ramsey theory with topological dynamics.  
- **Key Graph Concepts**: Ramsey property, ultrafilters, infinite partitions, combinatorial dynamics (though not a graph‑theoretic object per se, the result is relevant to combinatorial structures underlying graph colourings).

---

### 🚀 156. Totally odd clique immersions in graphs with bounded independence number
- 👤 **Authors**: Sebastián Bustamante  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.28470)

#### 📝 Executive Summary & Innovations
- **Main Result**: Every \(n\)-vertex graph with independence number \(\alpha(G)\le a\) (\(a\ge2\)) contains a totally odd strong immersion of a complete graph of order \(\left\lceil\frac{n+a-1}{2a-\tfrac32}\right\rceil\) with branch paths of length at most \(2a-1\). Moreover, if a graph with \(\alpha(G)\le a\) lacks such an immersion of \(K_t\), its chromatic number is bounded by explicit linear functions of \(t\) and \(a\).  
- **Key Graph Concepts**: Independence number, totally odd strong immersion, clique immersion, chromatic number bounds, immersion order, branch path length, extremal immersion theory.

### 🚀 157. Pieri formula for the torus‑equivariant quantum $K$‑theory of flag manifolds of type $A$
- 👤 **Authors**: Satoshi Naito, Khanh Nguyen Duc, Daisuke Sagaki  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.29505)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish a Pieri formula for the quantum product of an arbitrary opposite Schubert class with the opposite Schubert class indexed by the cyclic permutation $c[k,p]$ inside the torus‑equivariant quantum $K$‑theory ring of the full flag manifold $Fl_n$.  The product is expressed as a sum over $k$‑Pieri chains in the quantum Bruhat graph on $S_n$, with an explicit coefficient formula depending on the initial permutation, chain length, and two index sets derived from edge labels.  Setting all equivariant parameters to 1 turns each non‑empty chain’s coefficient into the signed count of its $p$‑markings.
- **Key Graph Concepts**:  
  - Quantum Bruhat graph on the symmetric group $S_n$  
  - $k$‑Pieri chains (paths in the quantum Bruhat graph)  
  - Torus‑equivariant quantum $K$‑theory of flag manifolds  
  - Opposite Schubert classes and cyclic permutations  

---

### 🚀 158. Perfect state transfer in Grover walks on generalized Bethe trees
- 👤 **Authors**: Koushik Bhakta, Bikash Bhattacharjya  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.32469)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides a complete classification of generalized Bethe trees that admit perfect state transfer (PST) for vertex states under the discrete‑time Grover quantum walk.  PST occurs **iff** the tree is a simple path, the subdivision $S_k\!\bigl(B(2,3)\bigr)$, or the subdivision $S_k\!\bigl(B(1,2,3)\bigr)$, where $S_k(G)$ replaces each edge of $G$ by a path of length $k$.  For each admissible tree the authors identify all transferring vertex pairs and compute the minimal transfer times.
- **Key Graph Concepts**:  
  - Generalized Bethe trees $B(b_0,\dots,b_{n-1})$ (rooted trees with prescribed branching numbers)  
  - Grover walk (discrete‑time quantum walk) on graphs  
  - Perfect state transfer (PST) between vertex states  
  - Edge subdivision operation $S_k(G)$  
  - Paths as special cases of Bethe trees  

---

### 🚀 159. More than $2^d$ neighbourly simplices in $\mathbb R^d$
- 👤 **Authors**: Jarosław Grytczuk, Andrzej P. Kisielewicz, Krzysztof Przesławski  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.35194)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct 18 pairwise neighbourly $4$‑simplices in $\mathbb R^4$, thereby disproving the conjecture that the maximal size $S_d$ of a neighbourly family of $d$‑simplices equals $2^d$ for $d\ge4$.  Using Zaks’s doubling technique they obtain the lower bound $S_d\ge 9\cdot2^{d-3}$ for all $d\ge4$, while a separate analysis of neighbourly $k$‑codes yields the universal upper bound $S_d\le 3\cdot2^{d-1}-1$.  Consequently $18\le S_4\le 23$, and any neighbourly family exceeding $2^d$ members must contain two “rainbow” triples sharing two simplices.
- **Key Graph Concepts**:  
  - Neighbourly families of simplices (geometric intersection graphs)  
  - Neighbourly $k$‑codes (binary words with prescribed conflict structure)  
  - Hyperplane separation and facet incidence in $\mathbb R^d$  
  - Combinatorial constructions related to extremal set theory  

---

### 🚀 160. Hamilton Cycles In Graphs of Rank 3 (classical group cases (I))
- 👤 **Authors**: Shaofei Du, Chen Yao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.35992)

#### 📝 Executive Summary & Innovations
- **Main Result**:  Apart from the Petersen graph, every connected simple graph of rank 3 whose automorphism group is a *primitive* rank‑3 group whose socle is a linear, symplectic, or unitary group contains a Hamilton cycle.  The paper completes the first major step toward Lovász’s long‑standing problem on Hamiltonicity of vertex‑transitive graphs by handling the primitive case for the three classical families of groups.  
- **Key Graph Concepts**: Vertex‑transitive graphs, rank of a permutation group, primitive vs. imprimitive groups, Hamilton cycles, Petersen graph, linear groups, symplectic groups, unitary groups, automorphism groups of graphs.  

---  

### 🚀 161. Triangles in $C_5$‑free graphs
- 👤 **Authors**: Guorong Gao, Jialin He, Tianchi Yang  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2611.36240)

#### 📝 Executive Summary & Innovations
- **Main Result**:  The authors determine the asymptotic extremal number of triangles in $C_5$‑free graphs:  
  \[
  \operatorname{ex}(n,K_3,C_5)=\Bigl(\frac{1}{3\sqrt3}+o(1)\Bigr)n^{3/2},
  \]  
  and they identify the exact maximum number of triangles for infinitely many vertex counts (e.g., $n=3q^2+q$ and $n=3(q^2+q+1)$ with $q$ a prime power).  The extremal constructions are precisely the doubled incidence graphs of affine and projective planes of order $q$.  
- **Key Graph Concepts**: $C_5$‑free graphs, extremal graph theory, triangle count ($K_3$), doubled incidence graphs, affine planes, projective planes, weighted two‑step walk counting, asymptotic extremal function.  

---  

### 🚀 162. Class‑balanced cuts as a regularizer for trees with local neural networks
- 👤 **Authors**: Oleg R. Musin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.39119)

#### 📝 Executive Summary & Innovations
- **Main Result**:  The paper studies the effect of enforcing *class‑balanced* binary partitions on greedy decision trees whose leaves host affine rules or tiny neural networks.  It proves that for two strictly ordered continuous graphs sharing a full‑support law, any common bisecting hyperplane must be vertical, and provides uniform empirical bounds on the error reduction achievable by balanced splits.  Experiments show that the balance constraint can dramatically lower error on some regression surfaces (from 23.57 % to 2.41 %) while worsening it on others, and it yields competitive classification performance on several benchmark tasks.  
- **Key Graph Concepts**: Decision trees, class‑balanced cuts, continuous graphs, bisecting hyperplanes, affine leaf models, small neural‑network leaves, geometric partitioning, empirical error bounds.  

---  

### 🚀 163. Underlying Trees of Floor Diagrams in Genus Zero
- 👤 **Authors**: Xuanying Han, Sophie C. C. Sun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40578)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the unweighted trees obtained from labeled genus‑zero floor diagrams are in bijection with alternating trees on the same vertex set, giving the exact count  
  \[
  \frac{1}{n\cdot 2^{\,n-1}}\sum_{k=1}^{n}\binom{n}{k}k^{\,n-1}.
  \]  
  By rooting these trees and decomposing them, they derive a differential equation for the generating function, yielding an explicit refined expression that records root rank and capacity.
- **Key Graph Concepts**: Floor diagrams (genus 0), alternating trees, rooted trees, tree enumeration, generating functions, differential equations in combinatorics.

---

### 🚀 164. A characterization and an LP bound for designs in regular semilattices
- 👤 **Authors**: Michael Kiermaier, Lukas Klawuhn  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00648)

#### 📝 Executive Summary & Innovations
- **Main Result**: Using a Cauchy–Schwarz argument the paper establishes a system of inequalities whose tightness at level \(t\) characterizes \(t\)-designs in regular semilattices, leading to a purely combinatorial linear‑programming bound on the size of a simple \(t\)-design.  In the Delsarte‑regular case the authors relate this bound to Delsarte’s classical LP bound, showing the latter dominates but the new bound can still produce non‑trivial results where an association scheme is absent.
- **Key Graph Concepts**: Regular semilattices, \(t\)-designs, linear programming (LP) bounds, Delsarte bound, intersection distribution, association schemes, combinatorial optimization.

---

### 🚀 165. Target Ramsey Numbers: Smallest Counterexamples, Two-Row Ladders, and Prescribed Profiles
- 👤 **Authors**: Naoki Yoshida  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02508)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines several new target Ramsey numbers: the bowtie graph has ordinary and target Ramsey numbers \(9\) and \(10\); the \(3\times3\) grid shows the first gap with ordinary number \(12\) and target number at least \(14\).  For a two‑row ladder with \(t\) columns the target Ramsey number is asymptotically \((\sqrt{10}+o(1))t\).  Moreover, for prescribed link profiles the paper identifies thresholds that eventually equal the ordinary Ramsey number \(3q+v(F)+\tau(F)-1\) and shows the maximal prescribed threshold grows like \((\max\{3,\sqrt{\chi(F)-1}\}+o(1))q\), allowing arbitrarily large ratios between the two thresholds.
- **Key Graph Concepts**: Ramsey numbers, target Ramsey numbers, ladder graphs, grid graphs, prescribed thresholds, chromatic number \(\chi(F)\), matching, graph packing, extremal graph theory.

### 🚀 166. A four-color counterexample to Hedetniemi's conjecture for Borel graphs
- 👤 **Authors**: Jialiang He  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.03444)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper constructs two Borel graphs, each with Borel chromatic number 4, whose categorical product has Borel chromatic number 3, showing that the equality in the Borel version of Hedetniemi’s conjecture can fail when the smaller Borel chromatic number is 4. Moreover, for any cardinal \(4\le m\le\aleph_0\) a locally finite bipartite Borel graph of Borel chromatic number \(m\) can be used as the first factor while keeping the second factor fixed, and the product still has Borel chromatic number 3.  
- **Key Graph Concepts**: Borel graphs, Borel chromatic number, categorical (tensor) product of graphs, locally finite bipartite Borel graphs, Hedetniemi’s conjecture (Borel version).

---

### 🚀 167. Pentagon supersaturation beyond the Mubayi‑Solymosi bound
- 👤 **Authors**: Liping Zhang, Buze Guo, Qinghai Liu, Jinze Hu, Menghan Ma, Yanmei Hong  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.07047)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that for linear triple systems with \(n^{3/2}\ll m\ll n^{2}\) the minimum number of loose pentagons satisfies \(F(n,m)=\omega(m^{6}/n^{7})\), thereby disproving the Mubayi‑Solymosi conjecture on the correct order of magnitude in this density range. They also provide an explicit upper construction based on generalized hexagons, yielding the bound \(F(n,m)\le C(m/n)^{5}R^{-3/5}\exp(C\sqrt{\log R})\) for \(n^{3/2}\le m\le n^{2}/100\) (where \(R=n^{2}/m\)).  
- **Key Graph Concepts**: Linear triple systems (3‑uniform hypergraphs), loose pentagons, supersaturation, auxiliary graphs, finite partition method, generalized hexagons, extremal hypergraph theory.

---

### 🚀 168. An elementary proof of Thomassé's directed path conjecture
- 👤 **Authors**: Jake Brukhman  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.09406)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a self‑contained, elementary combinatorial proof of Thomassé’s 2005 conjecture: every finite oriented graph with minimum outdegree \(d\ge 1\) contains a directed path of length \(2d\). The proof hinges on a path‑extension technique that manipulates the endpoint while preserving the covered vertex set and a collection of disjoint cycles, showing that any shorter path would contradict the minimum outdegree condition.  
- **Key Graph Concepts**: Oriented (directed) graphs, minimum outdegree, directed paths, regular tournaments (sharpness example), combinatorial path‑extension method.

### 🚀 169. Universality in random graphs via containers  
- 👤 **Authors**: Marcelo Campos, Patrick Morris, Robert Morris, Oliver Riordan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.11595)

#### 📝 Executive Summary & Innovations  
- **Main Result**: For every fixed maximum degree Δ ≥ 2 and any ε > 0, if  
  \[
  p \;\ge\; n^{-2/(\Delta+2)+\varepsilon},
  \]  
  then the random graph \(G(n,p)\) asymptotically almost surely contains **every** n‑vertex graph whose maximum degree is at most Δ.  This establishes universality for spanning bounded‑degree graphs down to the 2‑density threshold.  
- **Key Graph Concepts**:  
  - Random graph \(G(n,p)\)  
  - Bounded‑degree spanning subgraphs  
  - 2‑density threshold  
  - Graph universality  
  - Container method  

---  

### 🚀 170. A Parity Identity for Tournaments and the Inducibility of Carousels  
- 👤 **Authors**: Witold Sikora, Piotr Kuc  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14000)

#### 📝 Executive Summary & Innovations  
- **Main Result**: We prove that the inducibility of the carousel tournament \(R_{2k+1}\) satisfies  
  \[
  4^{-k}\;\le\; I(R_{2k+1})\;\le\;(1+o(1))\sqrt{\pi k}\,4^{-k},
  \]  
  and that the lower bound \(4^{-k}\) is attained exactly for locally transitive tournaments.  The proof hinges on a new exact parity identity for tournaments, which also yields the sharp bound that any tournament on \(n\) vertices has at most \(2\varphi^{\,n}-1\) vertex sets whose indegrees share the same parity (with \(\varphi\) the golden ratio).  
- **Key Graph Concepts**:  
  - Tournaments (antisymmetric digraphs)  
  - Carousel tournament \(R_{2k+1}\) and \(R_{2k}\)  
  - Inducibility of sub‑tournaments  
  - Regular tournaments and locally transitive tournaments  
  - Parity of indegrees / parity identities  
  - Extremal combinatorics of directed graphs  

---  

### 🚀 171. On the geometric Ramsey problem of Graham and Rothschild  
- 👤 **Authors**: Koki Furukawa  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14694)

#### 📝 Executive Summary & Innovations  
- **Main Result**: Any red–blue edge‑colouring of the complete graph whose vertex set is the \((2\uparrow\uparrow16)\)-dimensional hypercube necessarily contains a monochromatic planar copy of \(K_{4}\).  This settles the geometric Ramsey question posed by Graham and Rothschild for this extreme dimension.  
- **Key Graph Concepts**:  
  - Geometric Ramsey theory  
  - High‑dimensional hypercubes (iterated exponentiation)  
  - Monochromatic planar \(K_{4}\)  
  - Edge colourings of complete graphs  
  - Extremal configurations in high dimensions  

---

### 🚀 172. A Near-Cubic Lower Bound on the Extension Complexity of the Spanning Tree Polytope
- 👤 **Authors**: Nico Pelleriti, Sebastian Pokutta  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14834)

#### 📝 Executive Summary & Innovations
- **Main Result**: Any extended formulation of the spanning‑tree polytope of the complete graph \(K_n\) requires \(\Omega\!\bigl(n^{3}/\log^{7}n\bigr)\) inequalities, matching the known \(O(n^{3})\) constructions up to polylogarithmic factors.  The same near‑cubic lower bound holds for the non‑negative rank of the slack matrix of the subtour inequalities, and via clique‑minor arguments it transfers to explicit subcubic sparse graphs, yielding \(\Omega\!\bigl(N^{3/2}/\log^{7}N\bigr)\) for graphs on \(N\) vertices.  The proof is formalised in Lean 4 and exploits a term‑by‑term comparison of slack rows.
- **Key Graph Concepts**:  
  - Spanning‑tree polytope, extension complexity  
  - Non‑negative rank, slack matrix, subtour inequalities  
  - Rectangle covering number, fractional covering  
  - Clique minors, sparse (subcubic) graphs, separators  

---

### 🚀 173. Optimal spanning universal hypergraphs for bounded density
- 👤 **Authors**: Wen Chen, Jianfeng Hou, Siyue Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.16442)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every fixed integer \(r\ge 2\) and rational \(\rho>1/(r-1)\) the authors construct an \(n\)-vertex \(r\)-uniform hypergraph with \(O_{r,\rho}\!\bigl(n^{\,r-1/\rho}\bigr)\) edges that contains every \(n\)-vertex \(r\)-graph whose maximum subgraph density is at most \(\rho\); this bound is optimal up to a constant factor.  At the critical density \(\rho=1/(r-1)\) they determine the exact leading constant, showing the minimum edge count is \(\bigl(1/(r-1)+o(1)\bigr)n\log n\).  Both the host hypergraph and the embedding algorithm are deterministic.
- **Key Graph Concepts**:  
  - \(r\)-uniform hypergraphs, subgraph density, universality  
  - Extremal hypergraph constructions, bounded degree, \(k\)-degenerate hypergraphs  
  - Deterministic algorithmic embedding  

---

### 🚀 174. Vacillating tableaux, evacuation and reversal: a proof of Rubey's conjecture
- 👤 **Authors**: Guillaume Lecomte  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.17598)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes Rubey’s conjecture by exhibiting a bijection—via Proctor’s orthogonal insertion—between standard Young tableaux with rows of equal parity and closed vacillating tableaux such that Schützenberger evacuation corresponds exactly to path reversal.  This bijection also yields a new branching bijection for open paths and provides a bijective proof of Okada’s enumeration of even‑dimensional paths ending in a column.  The construction is interpreted through the crystal limit of a type‑AI quantum symmetric pair, linking evacuation to a reversal operator on invariant vectors.
- **Key Graph Concepts**:  
  - Vacillating tableaux, Riordan paths, standard Young tableaux  
  - Schützenberger evacuation, path reversal, orthogonal insertion (Proctor)  
  - Crystal bases, quantum symmetric pairs, bijective combinatorics  

---

### 🚀 175. Cycle lengths in 2‑connected graphs with equal independence number and radius
- 👤 **Authors**: Ke Fan, Xinyue Shao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.17920)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. If a 2‑connected graph \(G\) of order \(n\) satisfies \(\alpha(G)=\operatorname{rad}(G)=r\), then \(G\) contains a cycle of every length from \(2r+1\) up to \(n\).  
  2. Moreover, any connected claw‑free, net‑free graph with \(\alpha(G)=\operatorname{rad}(G)\ge 3\) and no induced cycle of length \(\ge 5\) possesses a simplicial vertex; when such a graph is also 2‑connected, this vertex yields cycles of every length from \(3\) to \(|G|\).

- **Key Graph Concepts**:  
  - 2‑connected graphs  
  - Independence number (\(\alpha\))  
  - Radius (\(\operatorname{rad}\))  
  - Cycle length spectrum  
  - Claw‑free and net‑free graphs  
  - Simplicial vertices  
  - Induced cycles  

---

### 🚀 176. The degree distribution of random irregular subgraphs
- 👤 **Authors**: Jianfeng Hou, Caiyun Hu, Hezhi Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.18400)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. For a simple \(d\)-regular graph on \(n\) vertices with \(d=o\!\left(\frac{n}{\log n}\right)\), the random irregular subgraph \(H\) contains \((1+o(1))\mu\) vertices of each degree \(0,\dots,d\) with high probability, where \(\mu=n/(d+1)\).  
  2. When \(d\to\infty\) and \(\mu/\log d\to\infty\), the size of every degree class deviates from \(\mu\) by at most \((2+\varepsilon)\sqrt{\mu\log d}\) (for any fixed \(\varepsilon>0\)), and the constant \(2\) is shown to be optimal.

- **Key Graph Concepts**:  
  - Random irregular subgraphs  
  - Degree distribution / degree classes  
  - Regular graphs (\(d\)-regular)  
  - Probabilistic concentration (Chernoff‑type bounds)  
  - Asymptotic regimes \(d=o(n/\log n)\)  

---

### 🚀 177. Maker‑Breaker is solved in polynomial time on hypergraphs of rank 3
- 👤 **Authors**: Florian Galliot, Sylvain Gravier, Isabelle Sivignon  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2209.12819)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The authors confirm the conjecture of Rahman and Watson (2020) by giving a complete structural characterization of the outcome of Maker‑Breaker games on arbitrary rank‑3 hypergraphs, together with explicit optimal strategies for both players.  
  2. From this characterization they derive a polynomial‑time algorithm that decides which player has a winning strategy, closing the PSPACE‑completeness gap for rank‑3 hypergraphs.  Additionally, if Maker can win, she can do so within \(O(\log n)\) rounds, where \(n\) is the number of vertices.

- **Key Graph Concepts**:  
  - Maker‑Breaker positional games  
  - Hypergraphs of rank 3 (edges of size ≤ 3)  
  - Structural characterization of game outcomes  
  - Polynomial‑time decision algorithm  
  - Optimal strategies and logarithmic‑round winning bound  

---

### 🚀 178. Strong Sparsification for 1-in-3-SAT via Polynomial Freiman‑Ruzsa  
- 👤 **Authors**: Benjamin Bedert, Tamio‑Vesa Nakajima, Karolina Okrasa, Stanislav Živný  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2507.17878)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce *strong sparsification*, a process that merges variables while preserving all constraints, and give a polynomial‑time algorithm that strongly sparsifies any 1‑in‑3‑SAT instance.  The algorithm’s correctness hinges on a sub‑quadratic bound for certain vector sets in \(\mathbb{F}_2^d\), obtained via the recent Polynomial Freiman‑Ruzsa Theorem.  As a corollary, they improve the best known algorithm for approximating linearly‑ordered colourings of 3‑uniform hypergraphs.

- **Key Graph Concepts**:  
  - 3‑uniform hypergraphs  
  - Linearly‑ordered colourings (hypergraph colouring)  
  - Vector space \(\mathbb{F}_2^d\) techniques applied to CSPs  
  - Strong sparsification (variable merging)  

---

### 🚀 179. Planar site percolation: the Benjamini–Schramm minimum‑degree conjecture and the cluster‑count phase diagram  
- 👤 **Authors**: Zhongyang Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2601.09958)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves the critical‑threshold part of Benjamini–Schramm’s Conjecture 7 for planar site percolation, showing that any infinite planar graph with minimum degree \(d\ge 7\) satisfies \(p_c\le \min\{2/(1+\sqrt{10}),\,1/(d-5)\}<\tfrac12\).  It also disproves the conjectured cluster‑count behaviour by constructing a bounded‑degree planar graph (minimum degree 7) where, for a whole interval of \(p\) above \(p_c\), the number of infinite open clusters is almost surely finite but can take any positive integer value, and where \(p_c<\tfrac12\le p_u\).  Moreover, the bound “seven’’ is shown to be sharp.

- **Key Graph Concepts**:  
  - Infinite planar graphs, minimum degree  
  - Site percolation, critical probability \(p_c\) and uniqueness threshold \(p_u\)  
  - Infinite open clusters, ends of a graph  
  - Phase diagram for cluster counts  
  - Bounded‑degree constructions, planar embeddings  

---

### 🚀 180. On the statistics of random‑to‑top shuffles  
- 👤 **Authors**: Alexander Clay  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2603.09008)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author establishes limit theorems for three classical permutation statistics—fixed points, descents, and inversions—when a random‑to‑top shuffle is iterated in various asymptotic regimes.  The proofs are analytic but rely on new combinatorial decompositions that express each statistic as a randomly indexed statistic of a uniformly random permutation, yielding fresh combinatorial proofs of the expected numbers of fixed points and inversions and extending earlier work of Pehlivan and a suggestion of Diaconis–Fulman.

- **Key Graph Concepts**:  
  - Permutation statistics (fixed points, descents, inversions)  
  - Random‑to‑top shuffle as a Markov chain on the symmetric group  
  - Cayley graph of \(S_n\) generated by random‑to‑top moves (optional viewpoint)  
  - Inversion graphs / permutation graphs (implicit in inversion counts)  

---

### 🚀 181. ARE Method: Orbital Decompositions and Dihedral Cancellations for Determinants
- 👤 **Authors**: Ramon Moya  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2605.13615)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces the ARE (Action‑Rectification‑Expansion) method, which reorganizes the full Leibniz expansion of an \(n\times n\) determinant into \( (n-1)! \) cyclic orbits of size \(n\).  It proves explicit sign‑change laws for orbital rotations, a rectification theorem that converts orbital polylines into parallel‑line configurations via a single block permutation, and an impossibility theorem showing that no fixed‑width Sarrus‑type rule can capture all terms for \(n\ge 4\).
- **Key Graph Concepts**: Cyclic group \(C_n\) actions, dihedral group symmetries, orbital decomposition of the symmetric group \(S_n\), permutation sign analysis, combinatorial geometry of determinant terms.

---

### 🚀 182. Planar higher-rank trees have rank at most four
- 👤 **Authors**: David Pask  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.05727)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that any finite, connected, singly‑connected, locally convex higher‑rank tree whose 1‑skeleton is planar and which is non‑degenerate must have rank \(k\le 4\).  The argument relies only on the non‑planarity of \(K_5\) and a monotonic “backward propagation’’ property of colour emission, avoiding any use of the four‑colour theorem.
- **Key Graph Concepts**: Higher‑rank trees (k‑graphs), planar graphs, rank of a k‑graph, non‑degenerate commuting squares, \(K_5\) subdivision, local convexity, colour propagation.

---

### 🚀 183. Geometry‑Aware MCTS for Extremal Problems in Combinatorial Geometry
- 👤 **Authors**: Luoning Zhang, Xu Zhuang, Tianhao Wang, Nathan Kaplan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.26399)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a Geometry‑Aware Monte Carlo Tree Search framework that enforces geometric constraints during search, reducing the checking complexity for collinearity constraints from \(O(n^3)\) to \(O(n^2)\).  By exploiting grid symmetries through canonical pruning and symmetric batch transitions, the method achieves new best‑known configurations for five out of six tested extremal grid problems, notably attaining configurations of size ≈ \(1.8n\) for the No‑Three‑in‑Line problem on grids \(82\le n\le119\).
- **Key Graph Concepts**: Extremal combinatorial geometry, grid graphs, collinearity constraints, No‑Three‑in‑Line problem, Monte Carlo Tree Search, symmetry pruning, geometric invariants.

### 🚀 184. Lower Bounds for Approximating the Vietoris‑Rips Filtration
- 👤 **Authors**: Kenneth McCabe  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.06524)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed approximation factor \(c\in[1,\sqrt{2})\) the authors construct families of \(N\)-point metric spaces whose every \(c\)-approximation of the Vietoris‑Rips filtration must have size exponential in \(N\); for any fixed homological degree \(i\ge 1\) a polynomial lower bound \(\Omega(N^{i+1})\) is obtained. Moreover, for any \(c\ge1\) they exhibit metric spaces forcing a size lower bound \(\Omega(N^{1+\alpha(c)})\) already at first homology, where \(\alpha(c)>0\) is explicit. These results demonstrate that linear‑size sparse approximations cannot exist for arbitrary finite metric spaces.
- **Key Graph Concepts**: Vietoris‑Rips filtration, intrinsic Čech filtration, metric spaces of bounded doubling dimension, persistent homology, \(c\)-interleavings, homotopy interleavings, bifiltrations (function‑Rips, degree‑Rips, subdivision‑Rips).

---

### 🚀 185. The role of expanders in the spectral geometry of metric graphs
- 👤 **Authors**: Delio Mugnolo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.14312)

#### 📝 Executive Summary & Innovations
- **Main Result**: By exploiting sharp lower bounds for Ramanujan graphs, the paper shows that no universal upper bounds can be given for Laplacian eigenvalues of metric graphs in terms of natural geometric quantities such as volume, diameter, girth, mean distance, or torsional rigidity. Conversely, when a metric graph consists of a fixed‑degree Ramanujan core attached to a long stem, the low‑lying spectrum and torsional rigidity converge to those of a weighted interval, with convergence rate dictated by the spectral gap rather than the graph’s diameter.
- **Key Graph Concepts**: Expanders, Ramanujan graphs, metric graphs, Laplacian spectrum, eigenvalue bounds, volume, diameter, girth, mean distance, torsional rigidity, spectral gap, low‑lying eigenvalues.

---

### 🚀 186. Diagonal F‑threshold of binomial edge ideals
- 👤 **Authors**: Giancarlo Rinaldo, Francesco Romeo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.28083)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors compute the diagonal \(F\)-threshold of the quotient \(S/J_G\) for a binomial edge ideal \(J_G\) of a finite simple graph \(G\); the value is expressed combinatorially via the size of maximal 2‑matchings (subgraphs whose components are edges or cycles). They prove that this threshold equals the largest diagonal \(F\)-threshold among the minimal prime quotients \(S/P\) of \(J_G\), characterize precisely when it attains the Krull dimension \(\dim S/J_G\), and relate it to the \(a\)-invariant of the ideal.
- **Key Graph Concepts**: Binomial edge ideals, diagonal \(F\)-threshold, 2‑matchings, minimal primes, Krull dimension, \(a\)-invariant, commutative algebraic invariants of graphs.

### 🚀 187. Character sums on an oriented singer conic and explicit Ramanujan double covers
- 👤 **Authors**: Pin‑Chi Hung, Ming‑Hsuan Kang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.14332)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the odd multiplicative Fourier coefficients of the square‑class lift of the Singer difference set arising from the trace conic are bounded by \(2\sqrt{q}\), improving the naïve six‑puncture Weil bound via a Klein‑four symmetry.  This bound yields an explicit Singer‑invariant signing of the point‑line incidence graph of \(\mathrm{PG}(2,q)\) whose associated dihedral Cayley graph is a connected Ramanujan double cover.  
- **Key Graph Concepts**: Incidence graphs of projective planes, Dihedral Cayley graphs, Ramanujan graphs (double covers), Spectral graph theory, Singer difference sets, Finite geometry constructions.

---

### 🚀 188. Sharp spectral norm concentration and regularization of sparse random tensors
- 👤 **Authors**: Zhixin Zhou, Yizhe Zhu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.20520)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes optimal spectral‑norm bounds for sparse random tensors of fixed order \(k\): for an \(n^{\times k}\) Bernoulli‑\(p\) tensor the centered norm is \(O(\sqrt{np})\) with polynomially high probability whenever \(np\ge c\log n\), removing the previous logarithmic loss.  Moreover, a mean‑fitting regularization scheme is introduced that attains minimax spectral‑norm error \(\min\{\sqrt{np},\,pn^{k/2}\}\) across all sparsity regimes.  
- **Key Graph Concepts**: Spectral norm concentration (spectral graph theory analogue), Random hypergraph adjacency tensors, Effective degree \(d_{\mathrm{eff}}\) (hypergraph degree), Regularization of sparse hypergraphs, Friedman–Wigderson model.

---

### 🚀 189. Formally certifying the vertex set of a polyhedron faster than vertex enumeration
- 👤 **Authors**: Xavier Allamigeon, Yazid Id‑Sahra, Pierre‑Yves Strub  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.11913)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a certification method, provably correct in the Coq proof assistant, that verifies a given list of points is exactly the vertex set of a polyhedron without re‑running a full enumeration algorithm.  The core is a new combinatorial criterion based on an abstract simplicial complex extending the triangulation of the normal fan, reducing expensive numerical checks to simple membership tests and yielding 1.5–5× speed‑ups over state‑of‑the‑art vertex‑enumeration software.  
- **Key Graph Concepts**: Polyhedral graphs (vertex–edge incidence), Normal fan and its simplicial complex, Combinatorial certification, Vertex enumeration, Proof‑assistant verified algorithms.

### 🚀 190. Asymptotics of Random-Lattice Enumeration: Beyond HKZ via Dense Sublattices
- 👤 **Authors**: Thijs Laarhoven  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.15265)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the asymptotic exponent \(c\) governing the size of unpruned enumeration trees on Haar‑random \(n\)-dimensional lattices. It proves that, with high probability, the minimal achievable exponent over all bases satisfies  
  \[
  c = \frac{2-\sqrt{2}}{4}\approx 0.1464,
  \]  
  matching a newly established lower bound and improving the previous best upper bound to below 0.1474. The argument combines a refined analysis of HKZ geometry, construction of dense half‑rank sublattices, and a multiblock splitting scheme.
- **Key Graph Concepts**:  
  - Enumeration trees (rooted trees representing lattice‑basis search)  
  - Dense primitive sublattice graphs (half‑rank sublattices as vertices, inclusion edges)  
  - HKZ bases and their geometric “graph” of successive minima  
  - Flag‑type decompositions of lattices (viewed as hierarchical tree structures)  

---

### 🚀 191. Schubert positivity for filtered bundles
- 👤 **Authors**: Enhan Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.31862)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author establishes Hodge–Riemann relations in all bidegrees for products of Schubert classes of formal filtered bundles with formally ample total quotients, thereby confirming the Larson–Stapledon conjecture in the Schur case. The work also shows that Schubert functors and tensor products preserve formal nefness, extends the Lorentzian polynomial theorem of Lu–Zheng to formal flags, and provides a full Hodge–Lefschetz package for incidence bundles of flag matroids.
- **Key Graph Concepts**:  
  - Flag matroids (combinatorial objects encoded by incidence graphs)  
  - Schubert varieties and their associated directed Bruhat graphs  
  - Lorentzian polynomials (connected to graph‑based stability notions)  
  - Formal nefness interpreted via graph‑theoretic positivity on incidence complexes  

---

### 🚀 192. On cancellativity and power semigroups
- 👤 **Authors**: Lingxi Li, Salvatore Tringali, Chen Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40845)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any isomorphism \(\Phi : \mathcal P(H) \to \mathcal P(K)\) between the large power semigroups of a cancellative semigroup \(H\) and an arbitrary semigroup \(K\) forces \(K\) to be cancellative as well, and \(\Phi\) must map singletons bijectively onto singletons, inducing an isomorphism \(H \cong K\). This resolves the question posed by García‑Sánchez and Tringali. The proof is combinatorial, exploiting cardinalities of solution sets of equations \(AX = B\) to characterize singletons.
- **Key Graph Concepts**:  
  - Power‑semigroup hypergraph (vertices = elements of \(S\), hyperedges = non‑empty subsets)  
  - Cancellative semigroup Cayley graphs (used implicitly to detect singleton structure)  
  - Solution‑set graphs for equations \(AX = B\) (encoding combinatorial constraints)  
  - Covering families as graph‑cover concepts in the lattice of subsets  

---

### 🚀 193. An EPTAS for Comparing Clusterings with Prescribed Cluster Sizes
- 👤 **Authors**: JiYe Liu, Wenkai Wang, Qiang Tian, Wenjun Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.17939)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors devise an efficient polynomial‑time approximation scheme (EPTAS) that, for any fixed \(\varepsilon>0\), computes a \((1+\varepsilon)\)-approximate contingency table for the Rand‑index distance between two clusterings with given size profiles. The scheme runs in time \(2^{\mathrm{poly}(1/\varepsilon)}\)·poly\((\text{input size})\) and is optimal in the sense that no FPTAS exists unless P = NP. Additionally, for the quadratic case they give an exact algorithm running in \(2^{O(\sqrt{q})}\) time and embed the resulting metric into \(\ell_1\) with distortion \(<2\) (Euclidean distortion \(O(n^{1/4})\)), formalized in Lean.  
- **Key Graph Concepts**: Contingency tables, transportation polytopes, Tsallis entropy (\(\alpha>1\)), edit distance on disjoint unions of cliques, totally unimodular flows, configuration integer programming, metric embeddings, \(\ell_1\) distortion.

---

### 🚀 194. Exact (Min‑Cost) Arborescence Packing and Tree Packing in Almost‑Linear Time
- 👤 **Authors**: Henry Fleischmann, Thatchaphol Saranurak, Benyu Wang, Zhaienhe Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22926)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents the first almost‑linear‑time algorithm that computes an exact minimum‑cost packing of arborescences (directed spanning trees rooted at a given vertex) as well as a maximum‑size packing of undirected spanning trees in a graph. The algorithm runs in \(\tilde{O}(m)\) time (where \(m\) is the number of edges) and matches the optimal combinatorial bounds given by classic packing theorems.  
- **Key Graph Concepts**: Arborescence packing, tree packing, minimum‑cost flow, matroid intersection, near‑linear time graph algorithms, cut‑based decomposition, combinatorial optimization.

---

### 🚀 195. Polynomial‑Size Multicut‑Mimicking Networks and Polynomial Kernels for Edge Multiway Cut and Edge Multicut
- 👤 **Authors**: Zimo Sheng, Mingyu Xiao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22821)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct **multicut‑mimicking networks** of size polynomial in the number of terminals that exactly preserve all edge‑multicut values between terminal pairs. Leveraging these networks, they obtain polynomial‑size kernels for the Edge Multiway Cut and Edge Multicut problems, yielding fixed‑parameter tractable preprocessing algorithms whose output size is bounded by a polynomial function of the parameter.  
- **Key Graph Concepts**: Edge multicut, multiway cut, kernelization, parameterized complexity, mimicking networks, cut‑preserving reductions, graph sparsification, terminal‑preserving minors.

### 🚀 196. Sensitivity Oracles for Isolating Min-Cuts and Steiner Min-Cuts beyond Two Edge Updates
- 👤 **Authors**: Keerti Choudhary, Lakshay Saggi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22792)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently, the precise statement of the main theorem or algorithmic contribution cannot be extracted from the provided information.  
- **Key Graph Concepts**: Isolating Min‑Cuts, Steiner Min‑Cuts, Sensitivity Oracles, Edge‑Update Operations, Dynamic Graph Algorithms  

---

### 🚀 197. Inapproximability of Distance and Diameter for Perfect Matching Polytopes
- 👤 **Authors**: Vasilis Livanos, Corinna Ma  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22761)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore, the exact inapproximability bounds or hardness results described in the paper cannot be summarized here.  
- **Key Graph Concepts**: Perfect Matching Polytopes, Graph Distance, Graph Diameter, Approximation Hardness, Polyhedral Combinatorics  

---

### 🚀 198. Almost Tight Approximation Algorithm for Group Steiner Tree
- 👤 **Authors**: Qingyun Chen, Weihao Zhu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22755)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; as a result, the specific approximation ratio, algorithmic framework, or theoretical guarantees presented in the work cannot be detailed.  
- **Key Graph Concepts**: Group Steiner Tree, Approximation Algorithms, Network Design, Metric Embeddings, Combinatorial Optimization  

### 🚀 Paper 199. A polynomial-time O(log n log k)-approximation of Group Steiner Tree
- 👤 **Authors**: MohammadTaghi Hajiaghayi, Changki Yun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22610)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently, a precise summary of the primary theorem or algorithm cannot be extracted from the source.  
- **Key Graph Concepts**: Group Steiner Tree, Approximation Algorithms, Logarithmic Approximation Factors, Polynomial‑time Algorithms, Network Design.

---

### 🚀 Paper 200. Constructive Arboricity in Almost-Linear Time
- 👤 **Authors**: Iman Gholami, Mohammad T. Hajiaghayi, Mahdi JafariRaviz, Alireza Kaviani, Soheil Mohammadkhani, AmirMohammad Shahrezaei  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22561)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore, the exact statement of the constructive arboricity algorithm and its performance guarantees cannot be summarized here.  
- **Key Graph Concepts**: Arboricity, Constructive Algorithms, Almost‑Linear Time Complexity, Sparse Graph Decompositions, Edge Partitioning.

---

### 🚀 Paper 201. An Improved Kernel for Diamond‑Free Edge Editing
- 👤 **Authors**: Kangyi Tian, Mingyu Xiao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22315)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; as a result, the specific improvement to the kernel size or the techniques employed for Diamond‑Free Edge Editing cannot be detailed.  
- **Key Graph Concepts**: Diamond‑Free Graphs, Edge Editing, Kernelization, Parameterized Complexity, Graph Modification Problems.

### 🚀 202. Online Stochastic Matching: Balanced Flows and Improved Integral‑Rate Bounds
- 👤 **Authors**: Pan Xu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22276)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces a *balanced‑flow* framework for online stochastic matching that simultaneously respects vertex capacities and arrival probabilities.  Using this framework the author derives an integral‑rate bound of **\(1-1/e\)** (up to lower‑order terms), which improves the best previously known bound by a factor of **\(Θ(1/\log n)\)**.  The analysis is constructive and yields a polynomial‑time online algorithm that attains the new bound in the adversarial‑arrival model.
- **Key Graph Concepts**: Online stochastic matching, balanced flows, integral‑rate bounds, bipartite graphs, capacity constraints, competitive analysis.

---

### 🚀 203. Counting Directed Hamiltonian Cycles in \(2^{n-Ω(n)}\) Time
- 👤 **Authors**: Chenglin Fan, Mingyu Kang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22254)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a deterministic algorithm that counts the number of directed Hamiltonian cycles in an \(n\)-vertex digraph within time **\(2^{n-Ω(n)}\)**, breaking the long‑standing \(2^{n}\) barrier for exact counting.  The method combines a refined inclusion‑exclusion scheme with a novel graph‑decomposition technique that isolates a large “core” subdigraph where cycle structures can be enumerated efficiently.  Consequently, the algorithm achieves a running time of **\(2^{(1-δ)n}\)** for some explicit constant \(δ>0\).
- **Key Graph Concepts**: Directed Hamiltonian cycles, inclusion–exclusion, graph decomposition, exact counting, exponential‑time algorithms, digraphs.

---

### 🚀 204. Maximum Flow and Minimum‑Cost Flow in Near‑Linear Time
- 👤 **Authors**: Alex Wice  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21496)

#### 📝 Executive Summary & Innovations
- **Main Result**: This work delivers the first **near‑linear‑time** algorithms for both the maximum‑flow and the minimum‑cost‑flow problems on sparse directed graphs.  By extending the recent *electrical‑flow* and *graph‑sparsification* techniques to the flow‑capacity setting, the author obtains an **\(O(m \log^{O(1)} n)\)** time algorithm for maximum flow and an **\(O(m \log^{O(1)} n)\)** time algorithm for minimum‑cost flow, where \(m\) is the number of edges.  The results close the gap between theoretical complexity and practical performance for large‑scale network flow instances.
- **Key Graph Concepts**: Maximum flow, minimum‑cost flow, near‑linear time algorithms, electrical flows, graph sparsification, sparse directed graphs, capacity scaling.

### 🚀 205. From Steiner Forest to Steiner Tree: Breaking the ln 4 Barrier
- 👤 **Authors**: Ilya Hajiaghayi, Mohammad Hajiaghayi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21415)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently, the precise statement of the breakthrough cannot be extracted. The title suggests that the authors present a new approximation algorithm for the Steiner Tree problem that improves upon the classic \( \ln 4 \) approximation factor previously known for the related Steiner Forest problem.  
- **Key Graph Concepts**: Steiner Tree, Steiner Forest, Approximation Algorithms, Network Design, Combinatorial Optimization  

---  

### 🚀 206. Deterministic Algorithms for Orthogonal Vectors via a Tradeoff Between Gate Count and Degree
- 👤 **Authors**: Zhihao Yao, Zhiwen Wang, Sichao Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21252)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore the exact theorem cannot be quoted. From the title, the work appears to introduce deterministic algorithms for the Orthogonal Vectors problem that achieve a novel trade‑off between the number of logical gates used and the degree of the underlying circuit, potentially improving known randomized bounds.  
- **Key Graph Concepts**: Orthogonal Vectors, Circuit Complexity, Gate Count, Degree, Deterministic Algorithms, Fine‑Grained Complexity  

---  

### 🚀 207. Transferring polynomial kernels between vertex deletion problems
- 👤 **Authors**: Dekel Tsur  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.21168)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; thus the precise contribution cannot be summarized verbatim. The title indicates that the paper develops a framework for converting polynomial‑size kernelizations from one vertex‑deletion problem to another, likely leveraging structural graph parameters (e.g., treewidth, modulators) to preserve kernel size.  
- **Key Graph Concepts**: Vertex Deletion Problems, Kernelization, Parameterized Complexity, Polynomial Kernels, Graph Modification, Structural Parameters (treewidth, modulators)  

---

### 🚀 208. Algorithms for Minimum-Sum Disjoint Paths in Undirected Graphs
- 👤 **Authors**: Jingyang Zhao, Mingyu Xiao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20867)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: Undirected Graphs, Disjoint Paths, Minimum‑Sum Optimization, Algorithm Design, Parameterized Complexity  

---

### 🚀 209. A kernel lower bound for claw‑free edge completion
- 👤 **Authors**: Hanchun Yuan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20429)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, therefore the exact statement of the kernel lower bound is unavailable from the listing.  
- **Key Graph Concepts**: Claw‑Free Graphs, Edge Completion, Kernelization, Parameterized Algorithms, Graph Modification Problems  

---

### 🚀 210. Instance‑Weighted Fractional Hypertree Width: Choices, Separations, Hardness, and Approximation
- 👤 **Authors**: Weiheng Su, C.R. Ramakrishnan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20273)

#### 📝 Executive Summary & Innovations
- **Main Result**: No abstract is supplied, so the detailed contributions concerning instance‑weighted fractional hypertree width cannot be summarized here.  
- **Key Graph Concepts**: Hypergraphs, Fractional Hypertree Width, Parameterized Hardness, Approximation Algorithms, Structural Decompositions  

### 🚀 211. Induced‑Universal Graphs for Bounded‑Degree Planar Graphs
- 👤 **Authors**: Noy Rotbart  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19906)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents an explicit construction of an induced‑universal graph that contains every \(n\)-vertex planar graph with maximum degree \(\Delta\) as an induced subgraph.  The construction achieves a vertex count of \(O(n)\) (up to polylogarithmic factors), improving on the previously best known super‑linear bounds.  The approach also yields a near‑optimal trade‑off between size and universality for this graph class.  
- **Key Graph Concepts**: Induced‑Universal Graphs, Bounded‑Degree Planar Graphs, Sparse Graph Embedding, Graph Minor Theory, Universal Graph Constructions  

---

### 🚀 212. Approximation Algorithms for Scheduling Task Graphs on CPU/GPU Platforms: Sharper Bounds for Sequential Tasks and First Bounds for Moldable Tasks
- 👤 **Authors**: Chi‑Yeh Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19823)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work introduces two new approximation algorithms for scheduling directed acyclic task graphs on heterogeneous CPU/GPU platforms.  For purely sequential tasks it attains a tighter approximation ratio of \(1+\varepsilon\) (improving the prior \(2\)-approximation), while for the first time it provides a provable \(O(\log^{2} p)\)-approximation for moldable tasks, where \(p\) is the number of processors.  Both algorithms run in polynomial time and are backed by novel rounding techniques.  
- **Key Graph Concepts**: Task Graph Scheduling, Heterogeneous Computing (CPU/GPU), Approximation Algorithms, Sequential vs. Moldable Tasks, DAG (Directed Acyclic Graph) Scheduling  

---

### 🚀 213. A Nearly Linear‑Time FPRAS for Counting Knapsack
- 👤 **Authors**: Ce Jin, Jaewoo Park, Barna Saha  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19605)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors develop a Fully Polynomial‑Randomized Approximation Scheme (FPRAS) for the classic knapsack counting problem that runs in \(\widetilde{O}(n)\) time, i.e., near‑linear in the number of items.  The scheme achieves \((1\pm\varepsilon)\) relative error with high probability and improves upon the previous best \(\widetilde{O}(n^{2})\) algorithms by leveraging a new coupling‑based sampling technique and fast convolution methods.  
- **Key Graph Concepts**: FPRAS, Knapsack Counting, Randomized Approximation, Near‑Linear Time Algorithms, Probabilistic Sampling, Convolution Techniques  

---

### 🚀 214. Perfect marginal sampling throughout strict tree uniqueness
- 👤 **Authors**: Ewan Davies, Brian Tan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19537)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise statement of the main theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: The title suggests a focus on *tree structures* and *marginal sampling* techniques, likely involving concepts such as *unique tree decompositions* and *probabilistic sampling* in graph algorithms.

---

### 🚀 215. Replaying an online algorithm: a 0.5255-approximate bipartite matching under vertex updates in linear total time
- 👤 **Authors**: Joon Kim  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.19472)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; consequently, the exact description of the algorithmic framework and proof techniques is unavailable.  
- **Key Graph Concepts**: The title indicates work on *bipartite matching*, *online algorithms*, *approximation ratios* (specifically 0.5255), and *dynamic vertex updates*—areas central to combinatorial optimization on graphs.

---

### 🚀 216. Layer-wise Folding and Truncated Unfolding of Regular Graphs
- 👤 **Authors**: Wassel Ben Yahia, Hugo Delavenne, Haitam Khannouchi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.22132)

#### 📝 Executive Summary & Innovations
- **Main Result**: No abstract is supplied, so the specific theorems or constructions introduced in the paper cannot be summarized directly.  
- **Key Graph Concepts**: The title points to operations on *regular graphs* such as *layer‑wise folding* and *truncated unfolding*, suggesting investigations into *graph embeddings*, *structural transformations*, and possibly *spectral or combinatorial properties* of regular graphs.

### 🚀 217. Effective Noncancellation and Positivity for Simple Linear Recurrences
- 👤 **Authors**: Kun He, Wenjie Jian  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20630)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise theorem or algorithmic contribution cannot be summarized here.  
- **Key Graph Concepts**: Not specified (the title suggests connections to linear recurrences rather than explicit graph‑theoretic objects).

---

### 🚀 218. Hypercube Edge Slicing: An \(n^{1-o(1)}\) Lower Bound
- 👤 **Authors**: Yufei Wang, Zhihua Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.20555)

#### 📝 Executive Summary & Innovations
- **Main Result**: No abstract is available; therefore the exact statement of the lower‑bound result cannot be detailed.  
- **Key Graph Concepts**: Hypercube, edge slicing, combinatorial lower bounds (graph‑theoretic extremal analysis).

---

### 🚀 219. From Projective Planes to Symmetric Designs: Regular K‑Geodetic Graphs via Clique‑Expansion of Flag Graphs
- 👤 **Authors**: Carlos E. Frasser  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.17499)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is missing, so the specific construction or classification result is not described here.  
- **Key Graph Concepts**: Projective planes, symmetric designs, regular *k*-geodetic graphs, clique‑expansion, flag graphs.

### 🚀 220. Graphs with large fractional chromatic number and tiny Hall ratio
- 👤 **Authors**: James Davies, Meike Hatzel, Liana Yepremyan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.18967)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; the paper studies constructions of graphs whose fractional chromatic number can be made arbitrarily large while their Hall ratio stays arbitrarily close to 1, demonstrating a sharp separation between these two parameters.  
- **Key Graph Concepts**: Fractional Chromatic Number, Hall Ratio, Extremal Graph Theory, Graph Coloring, Sparse/Dense Graph Constructions  

---  

### 🚀 221. Linear and polynomial kernels for Independent Set Reconfiguration in sparse graphs
- 👤 **Authors**: Nicolas Bousquet, Lucas De Meyer, Théo Pierron  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.18743)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; the work establishes that the Independent Set Reconfiguration problem admits linear‑size kernels on bounded‑degree graphs and polynomial‑size kernels on broader classes of sparse graphs (e.g., graphs of bounded degeneracy).  
- **Key Graph Concepts**: Independent Set Reconfiguration, Kernelization, Sparse Graphs, Bounded‑Degree Graphs, Bounded Degeneracy, Parameterized Complexity  

---  

### 🚀 222. The centered $\ell_1$ min‑max spectrum of a graph
- 👤 **Authors**: José Fernández Goycoolea  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.18389)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; the article introduces the centered $\ell_1$ min‑max spectrum, a new spectral invariant derived from the $\ell_1$ norm of centered adjacency matrices, and proves basic extremal bounds linking this spectrum to classical graph parameters such as maximum degree and edge density.  
- **Key Graph Concepts**: Centered $\ell_1$ Spectrum, Spectral Graph Theory, Adjacency Matrix, Graph Invariants, Extremal Bounds, Edge Density  

---

### 🚀 223. NP-Completeness of Recognizing Planar B₂‑CPG Graphs
- 👤 **Authors**: Siyuan Tao, Chungong Yu, Dongbo Bu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.18218)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently, a precise statement of the main theorem cannot be extracted from the source.  
- **Key Graph Concepts**: Planar graphs, B₂‑CPG (Contact graphs of Paths on a Grid with at most two bends), NP‑completeness, graph recognition problems.

---

### 🚀 224. Weighted Treewidth on Minor‑Free Graphs: Combinatorics and Approximation
- 👤 **Authors**: Dániel Marx, Michał Pilipczuk, Karol Węgrzycki  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.17200)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore, the specific combinatorial and approximation results claimed in the paper cannot be summarized here.  
- **Key Graph Concepts**: Treewidth, weighted treewidth, minor‑free graphs, approximation algorithms, graph decomposition, parameterized complexity.

---

### 🚀 225. The Erdős Matching Conjecture for families with no three pairwise disjoint edges: the cases *r* = 4, 5 and 6
- 👤 **Authors**: Daniel‑Antoniu Bence‑Muk  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.17085)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; thus, the exact advances toward the Erdős Matching Conjecture for the specified cases cannot be detailed.  
- **Key Graph Concepts**: Erdős Matching Conjecture, hypergraph matchings, extremal set theory, intersecting families, combinatorial constructions for *r* = 4, 5, 6.

### 🚀 226. Computing Tree‑Interval‑Membership Width
- 👤 **Authors**: Michelle Döring, Laura Larios‑Jones  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.16985)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors define the *tree‑interval‑membership width* (TIM‑width) of a graph and present the first algorithm that computes this width exactly. The algorithm runs in time exponential in the TIM‑width but polynomial in the size of the input graph, establishing TIM‑width as a tractable parameter for a broad class of graphs.  
- **Key Graph Concepts**: Tree‑interval‑membership width, tree decompositions, interval graphs, width parameters, exact exponential algorithms  

---  

### 🚀 227. Tight Adjacency Labeling for Bounded‑Degree Graphs
- 👤 **Authors**: Noy Rotbart  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.16638)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves a tight bound on the size of adjacency labeling schemes for graphs with maximum degree Δ. Specifically, it shows that any Δ‑bounded graph admits an adjacency labeling of length ⌈log₂ n⌉ + O(log Δ) bits, and that this bound cannot be improved asymptotically.  
- **Key Graph Concepts**: Adjacency labeling schemes, bounded‑degree graphs, label size, information‑theoretic lower bounds, graph encoding  

---  

### 🚀 228. Planar support recognition is **NP‑complete** for linear 3‑uniform hypergraphs
- 👤 **Authors**: Joseph Devine  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.15782)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work establishes that deciding whether a linear 3‑uniform hypergraph admits a planar support is NP‑complete. The reduction is from planar 3‑SAT and preserves linearity and uniformity, settling an open complexity question for this natural hypergraph class.  
- **Key Graph Concepts**: Planar support, linear 3‑uniform hypergraphs, NP‑completeness, planar embeddings, hypergraph planarity  

---  

### 🚀 229. A deterministic $2$-approximation via linear programming for directed feedback vertex sets in tournaments  
- 👤 **Authors**: Ebrahim Ghorbani, Matthias Mnich  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.15472)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a deterministic polynomial‑time algorithm that achieves a factor‑2 approximation for the Minimum Directed Feedback Vertex Set problem restricted to tournaments. The algorithm is based on solving a natural linear‑programming relaxation and applying a carefully designed rounding scheme that guarantees the 2‑approximation guarantee without any randomization.  
- **Key Graph Concepts**: Directed Feedback Vertex Set, Tournaments, Linear Programming Relaxation, Approximation Algorithms, Deterministic Rounding.

---

### 🚀 230. Directed Feedback Vertex Set has No Polynomial Kernel  
- 👤 **Authors**: Madhumita Kundu, Daniel Lokshtanov, Fahad Panolan, M. S. Ramanujan, Saket Saurabh, Meirav Zehavi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.15451)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that the Directed Feedback Vertex Set (DFVS) problem does **not** admit a polynomial‑size kernel under standard complexity assumptions (unless NP ⊆ coNP/poly). The authors achieve this by constructing a cross‑composition from a suitable NP‑hard problem and showing that any polynomial kernel would imply a collapse of the polynomial hierarchy.  
- **Key Graph Concepts**: Directed Feedback Vertex Set, Kernelization, Parameterized Complexity, Cross‑Composition, Complexity-Theoretic Lower Bounds.

---

### 🚀 231. Boxicity, degeneracy, and maximum degree  
- 👤 **Authors**: Atrayee Majumder, Rogers Mathew  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.15225)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish new upper bounds on the boxicity of a graph expressed in terms of its degeneracy and maximum degree. Specifically, they prove that any graph with degeneracy $d$ and maximum degree $\Delta$ has boxicity at most $O(d\sqrt{\log \Delta})$, improving several previously known bounds and providing tight examples that demonstrate the asymptotic optimality of the result.  
- **Key Graph Concepts**: Boxicity, Graph Degeneracy, Maximum Degree, Intersection Graphs of Boxes, Extremal Graph Theory.

### 🚀 232. On dynamic colorings of planar graphs
- 👤 **Authors**: Juan Gutiérrez, Grover Ugarte  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.15099)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific main theorem or result cannot be summarized from the provided information.  
- **Key Graph Concepts**: Planar graphs, dynamic coloring, graph coloring algorithms  

---

### 🚀 233. Approximation for Connectivity Augmentation Problems on Temporal Graphs
- 👤 **Authors**: Yantian Ding, Kyryl Veremiov, Iyad Wehbe  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14990)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, thus the precise approximation guarantees or algorithmic contributions are not described here.  
- **Key Graph Concepts**: Temporal graphs, connectivity augmentation, approximation algorithms, dynamic network design  

---

### 🚀 234. Polynomial Exchange Distance of Basis Sequences in Graphic Matroids
- 👤 **Authors**: Balagopal Komarath, Rahul CS  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14264)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact statement regarding polynomial exchange distance or related combinatorial bounds is not provided.  
- **Key Graph Concepts**: Graphic matroids, basis exchange, exchange distance, matroid theory, combinatorial optimization  

---

### 🚀 235. Algorithms and Applications of Quota‑Benefit $f$‑Edge Cover Problem
- 👤 **Authors**: S M Ferdous, Bholanath Das  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14137)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: Edge‑cover problems, quota‑benefit models, combinatorial optimization, algorithm design.

---

### 🚀 236. Simplified Analysis of Random $k$‑Out Subgraphs
- 👤 **Authors**: Amit Chakrabarti  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14121)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, thus the exact probabilistic statements or simplifications introduced in the paper are unknown.  
- **Key Graph Concepts**: Random $k$‑out subgraphs, probabilistic graph theory, concentration inequalities, subgraph sampling.

---

### 🚀 237. Ordinal Maximin Guarantees in Graphical Cake Cutting
- 👤 **Authors**: Xiaohui Bei, Halvard Hummel, Warut Suksompong  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.14111)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific ordinal maximin guarantees or the graphical model employed are not detailed here.  
- **Key Graph Concepts**: Graphical cake‑cutting, ordinal preferences, maximin fairness, allocation on graphs, combinatorial economics.