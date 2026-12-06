# 📊 ArXiv Graph Theory Daily Bulletin — 2026-12-06

> 💡 **Executive Overview**: Below are today's featured Graph Theory preprints scraped and summarized automatically.

---

### 🚀 1. Clique‑free partitions of square‑free and diamond‑free graphs
- 👤 **Authors**: Kamal Santra  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04413)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. For square‑free (and, with additional exclusions, diamond‑free) graphs that avoid a finite family of induced subgraphs, the authors prove a linear‑size bound on the number of parts needed to partition the vertex set into induced subgraphs containing no \(r\)-clique.  
  2. This bound exists **iff** one of the forbidden graphs is a block graph whose clique number does not exceed \(r\); the paper supplies the missing sufficiency proof by embedding a prescribed block graph or by identifying a vertex that can be colored last.  
  3. When each vertex of the forbidden block graph belongs to at most two blocks, the bound improves to \(\lceil\omega/(r-1)\rceil\) up to an additive constant, and equality is achieved for \(r\ge 3\) when an induced chain of four \(r\)-cliques is forbidden.

- **Key Graph Concepts**:  
  - Square‑free graphs, Diamond‑free graphs  
  - Block graphs, Clique number \(\omega\)  
  - List‑coloring, Forbidden induced subgraphs  
  - Prime graphs, Radius‑two graphs, Vertex‑connectivity \(\ge c\sqrt{|V(G)|}\)  

---

### 🚀 2. Separation probabilities for products of two random cycles
- 👤 **Authors**: Aryan Desai  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04448)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The paper derives the **reduced** rational form of the separation probability \(f_{\alpha}(n)\) for the product of two independent random \(n\)-cycles, showing that in the variable \(\theta=n(n+1)\) the denominator factors as \(\prod_{J}(\theta-J(J+1))\) with a precise parity condition on the surviving factors.  
  2. For fixed cycle length \(k\), the probability that the product lies in any reduced cycle type \(\rho\) is a polynomial in \(n\) of degree at most \(k\); the same polynomial behaviour holds for marked‑point separation probabilities, eliminating parity dependence in this regime.  
  3. The analysis pinpoints the transition between the parity‑sensitive and parity‑insensitive regimes via the kernel \(\mathbb{E}[(-1)^{|\operatorname{supp}\sigma\cap\operatorname{supp}\tau|}]\), which asymptotically equals \((-1)^n e^{-2\lambda}\) when \((n-k)^2/n\to\lambda\).

- **Key Graph Concepts**:  
  - Random cycles, Symmetric group \(S_n\)  
  - Cycle product, Separation of marked points  
  - Parity dependence, Rational functions, Polynomial expressions  
  - Boccara’s integral formula, Sign character, Insertion maps  

---

### 🚀 3. The largest eigenvalue of \(\mathcal{K}_{s,t}^{-}\)-free unbalanced signed graphs
- 👤 **Authors**: Yongang Wang, Francesco Belardo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04468)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The authors determine the exact maximum spectral radius (index) of unbalanced signed graphs on \(n\) vertices that contain no member of \(\mathcal{K}_{s,t}^{-}\) (the family of unbalanced signed graphs whose underlying graph is \(K_{s,t}\)).  
  2. For \(s=2\) and \(n\ge5\) the extremal graph is uniquely obtained (up to switching isomorphism) by taking an all‑positive \(K_{n-2}\) and adding two new vertices joined by a single negative edge and positively to a common set of \(\min\{t-1,n-2\}\) vertices.  
  3. For \(s\ge3\) and \(n\ge 2s+2t-6\) the extremal graph is uniquely the all‑positive \(K_{n-1}\) together with one extra vertex incident to one negative edge and \(s-2\) positive edges; notably, for fixed \(n\) and \(s\ge3\) the maximum index and extremal construction are independent of \(t\) whenever \(s\le t\).

- **Key Graph Concepts**:  
  - Unbalanced signed graphs, Switching isomorphism  
  - Spectral radius (index) of signed adjacency matrix  
  - Complete bipartite underlying graph \(K_{s,t}\)  
  - Extremal constructions, All‑positive complete graphs, Negative edges  

---

### 🚀 4. A cubic counterexample to the minimum-diameter conjecture for the Wiener index of regular graphs
- 👤 **Authors**: Mark Vladimir Prizmic  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04745)

#### 📝 Executive Summary & Innovations
- **Main Result**: The long‑standing conjecture of Knor, Škrekovski and Tepeh (2016) is disproved for cubic graphs on 36 vertices: the minimum Wiener index (1928) is achieved only by graphs of diameter 5, while every cubic graph of diameter 4 has Wiener index at least 1929. An explicit girth‑7, diameter‑5 cubic graph attaining the bound is exhibited, and the minimum Wiener indices for cubic graphs on 28–38 vertices and quartic graphs on 19–41 vertices are determined.
- **Key Graph Concepts**: Wiener index, regular (cubic) graphs, graph diameter, girth, Moore‑type counting, satisfiability computation, extremal graph theory, chemical graph indices, OEIS sequences A395986 & A395988.

---

### 🚀 5. Edge Deletion in Multicolor Ramsey Problems for Stars and Complete Graphs
- 👤 **Authors**: Richard M. Low  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04750)

#### 📝 Executive Summary & Innovations
- **Main Result**: For multicolor Ramsey settings involving stars and complete graphs, the exact number of edges that must be removed from a complete graph at its Ramsey threshold to eliminate the Ramsey property is determined, together with a complete characterization of all optimal deletion patterns. The result remains unchanged when additional complete‑graph targets are introduced in new colors, and conditions are identified under which a single edge deletion suffices despite the failure of the classical vertex‑duplication argument.
- **Key Graph Concepts**: Multicolor Ramsey theory, edge‑deletion thresholds, stars \(K_{1,m}\), complete graphs \(K_n\), Ramsey property, extremal edge removal, vertex‑duplication method.

---

### 🚀 6. Iterated Treewidth
- 👤 **Authors**: Freddie Illingworth, Nikolai Karol, Chun‑Hung Liu, Piotr Micek, Bojan Mohar, Sergey Norin, Raphael Steiner, David R. Wood  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04784)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces *iterated treewidth*, a recursive graph width parameter that generalizes treewidth by measuring distance from chordality: a graph has iterated treewidth ≤ k if it is a complete graph on ≤ k vertices or admits a tree‑decomposition whose bags each have iterated treewidth ≤ k‑1. Variants such as iterated pathwidth and iterated parameters based on layerings are also defined. The authors provide upper bounds for these parameters across numerous graph families (bounded chromatic number, bounded degree, bounded treewidth, minor‑closed classes, random graphs) and resolve, for most parameter pairs, whether they are asymptotically tied or separated.
- **Key Graph Concepts**: Treewidth, iterated treewidth, chordal graphs, tree‑decompositions, iterated pathwidth, graph layerings, BFS layerings, graph minors, random graphs, extremal graph parameters, graph classes (bounded degree, bounded chromatic number, minor‑closed).

### 🚀 7. The dyadic Bruhat hypercubes are optimal
- 👤 **Authors**: Finn Klein  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04841)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that any Boolean interval in the Bruhat order of the symmetric group \(S_n\) has dimension at most \(\big\lfloor \tfrac{n}{2}\log_2 n\big\rfloor\). Consequently, the dyadic Bruhat hypercubes \(\mathcal D_m\subseteq S_{2^m}\) attain this maximal dimension, establishing their optimality. The proof hinges on a new edge‑labelling property of the associated ascent graph and a bound on such labelled graphs.
- **Key Graph Concepts**: Bruhat order, Boolean intervals, ascent graph, good edge labelling, hypercubes \(\mathcal D_m\), permutation groups, dimension of posets.

---

### 🚀 8. A sharp lower bound for line graphs and counterexamples to two claw‑free Randić conjectures
- 👤 **Authors**: Aleksandar Ilic  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04870)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes a chain of inequalities  
  \[
  R(L(G))\ \ge\ H(L(G))\ \ge\ R^{\prime}(L(G))\ \ge\ \tfrac12|V(G)|\ \ge\ R(G),
  \]  
  confirming the Zhang–Wu conjecture (in a stronger form) for all connected graphs with minimum degree ≥ 2. It also provides an explicit infinite family of connected claw‑free graphs (line graphs of multigraphs) that violate the conjectured lower bound \(R(G) > |V(G)|/4\), with the ratio \(R(G)/|V(G)|\) tending to \(13/56\).
- **Key Graph Concepts**: Randić index, harmonic index, modified Randić index, line graph \(L(G)\), claw‑free graphs, double‑counting over cliques, extremal graph theory.

---

### 🚀 9. A new upper bound for diagonal Ramsey numbers \(R(n,n)\)
- 👤 **Authors**: Guantao Chen, Qiong Fan, Chunxiang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04894)

#### 📝 Executive Summary & Innovations
- **Main Result**: Using a computer‑assisted argument, the authors show that for all sufficiently large \(n\),
  \[
  R(n,n) \le 3.4451^{\,n},
  \]
  improving the previous best exponential bound \(3.4986^{\,n}\). The proof combines a structural density lemma with a semi‑random construction that forces either a red \(K_n\) or a blue \(K_n\) in any red–blue edge‑coloring of a complete graph of the stated size.
- **Key Graph Concepts**: Diagonal Ramsey numbers, red–blue edge coloring, semi‑random (nibble) method, density arguments, extremal combinatorics, complete graphs \(K_N\).

### 🚀 10. Improper odd $6$-colorings of IC-planar graphs
- 👤 **Authors**: Dinabandhu Pradhan, Vaishali Sharma  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05102)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that every IC‑planar graph admits an improper odd coloring with at most six colors, improving the previous bound of eight. They also construct an IC‑planar graph that cannot be improperly odd‑colored with five colors, establishing the bound of six as tight.  
- **Key Graph Concepts**:  
  - IC‑planar graphs (each edge crossed ≤ 1, each vertex incident to ≤ 1 crossed edge)  
  - Improper odd $k$‑coloring (odd appearance condition in open neighborhoods)  
  - Improper odd chromatic number  

---

### 🚀 11. Domination and 2-factored domination numbers of a graph
- 👤 **Authors**: Pawaton Kaemawichanurat, Moe Moe Oo, Thap Panitanarak  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05115)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every claw‑free graph in which each vertex lies in a triangle, the domination number $\gamma(G)$ and the 2‑factored domination number $\gamma_{2f}(G)$ satisfy $\gamma(G)\le \gamma_{2f}(G)\le 3\gamma(G)$, and both bounds are shown to be sharp. In contrast, for graphs containing an induced claw the ratio $\gamma_{2f}(G)/\gamma(G)$ can be made arbitrarily large.  
- **Key Graph Concepts**:  
  - Domination number $\gamma(G)$  
  - 2‑factored domination number $\gamma_{2f}(G)$ (dominating sets inducing a 2‑factor)  
  - Claw‑free graphs and triangle‑rich vertices  
  - 2‑factors (spanning 2‑regular subgraphs)  

---

### 🚀 12. Asymptotically Sharp Bounds for Zero‑Cyclic Equalization of Binary Words
- 👤 **Authors**: Haruyuki Kawabe  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05172)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper shows that for binary words $u,v\in\{0,1\}^n$ with common Hamming weight $w\ge1$, the minimum number $K_0(u,v)$ of zeros that must be inserted into each word to achieve cyclic equality satisfies $K_0(u,v)\le (w-1)(n-w)$. An $O(nw)$‑time algorithm constructs such insertions, and a matching lower‑bound family proves the worst‑case value is $n^2/4+O(n)$, making the leading constant $1/4$ optimal.  
- **Key Graph Concepts**:  
  - Directed multigraph (used to model the integral transport problem)  
  - Cyclic $0$‑gap vectors (encoding insertion positions)  
  - Integral transport problem on graphs  

---

### 🚀 13. Three new families of distance‑regular graphs with unbounded diameter
- 👤 **Authors**: Zhi Qiao, Zheng‑Jiang Xia, Hong‑Jun Ge, Jack H. Koolen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05259)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every even prime power \(q\) the authors construct three infinite families of non‑vertex‑transitive distance‑regular graphs whose diameters grow without bound.  Each family shares the intersection array of, respectively, the dual polar graphs \(D_n(q)\), the half‑dual polar graphs \(D_{n,n}(q)\), and the alternating‑forms graphs \(Alt_n(q)\).  Moreover, the two vertex orbits of each constructed graph are explicitly determined.  
- **Key Graph Concepts**:  
  - Distance‑regular graphs, unbounded diameter  
  - Intersection arrays, dual polar graphs \(D_n(q)\)  
  - Half‑dual polar graphs \(D_{n,n}(q)\)  
  - Alternating‑forms graphs \(Alt_n(q)\)  
  - Non‑vertex‑transitive constructions, vertex orbits  

---

### 🚀 14. The Takagi Function and the Maximum Span of Interval Edge‑Colorings
- 👤 **Authors**: Yu‑Chia Lin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05310)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes the sharp upper bound  
  \[
  W(G)\le W^{*}(n)=2n-2-D(n),\qquad D(n)=\bigl\lceil n\,T(1/n)\bigr\rceil,
  \]  
  for the maximum span of any interval‑colorable simple graph on \(n\ge2\) vertices, improving the classical \(2n-4\) bound by an unbounded logarithmic term.  Equality holds for every even order \(n\) (in particular for the complete graph \(K_n\)), and the exact maximum span is determined for several infinite families of orders, together with deterministic \(O(n^{2})\) constructions.  
- **Key Graph Concepts**:  
  - Interval edge‑colorings, maximum span \(W(G)\)  
  - Takagi function \(T(x)\) and derived term \(D(n)\)  
  - Complete graphs \(K_n\) and extremal colorings  
  - \(K_{r+1}\)-free graphs, balanced complete \(r\)-partite graphs \(K_{a,\dots ,a}\)  
  - Latin squares, regular prefix subdigraphs, half‑digraph constructions  

---

### 🚀 15. A proof of the Ota‑Sanka conjecture on Hamilton cycles
- 👤 **Authors**: Ao Fan, Ruifang Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05315)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors confirm the Ota‑Sanka conjecture by proving that every \(3/2\)-tough \(2K_{2}\)-free graph with at least three vertices contains a Hamilton cycle.  This settles the exact toughness threshold for Hamiltonicity in the class of \(2K_{2}\)-free graphs, improving earlier bounds of 3 and 25.  
- **Key Graph Concepts**:  
  - Toughness (specifically \(3/2\)-tough), \(2K_{2}\)-free graphs  
  - Hamilton cycles, Hamiltonicity criteria  
  - Split graphs, Chvátal’s construction as extremal examples  
  - Ota‑Sanka conjecture, previous toughness bounds (25, 3)  

---

### 🚀 16. Exchange distance of basis sequences in split matroids
- 👤 **Authors**: Yuhang Bai, Shenggui Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05473)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove White’s conjecture for split matroids by showing that any two basis sequences of length \(k\ge 2\) in a rank‑\(r\) split matroid can be transformed into each other using at most \(r+3(k-2)(r+1)\) symmetric exchanges. Moreover, they give a polynomial‑time algorithm that constructs such an exchange sequence.
- **Key Graph Concepts**: Split matroids, basis sequences, symmetric exchanges, exchange distance, polynomial‑time construction, matroid basis exchange theory.

---

### 🚀 17. Maximal asymmetric depth of graphs
- 👤 **Authors**: Tatiana Jajcayová, Ján Pastorek  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05515)

#### 📝 Executive Summary & Innovations
- **Main Result**: New tight bounds are established for the asymmetric depth and symmetry level of any simple graph on \(n\) vertices; the extremal graphs attaining these bounds are shown to be conference (strongly regular) graphs with parameters \((n,\frac{n-1}{2},\frac{n-5}{4},\frac{n-1}{4})\). An explicit asymmetric conference graph on 37 vertices is exhibited, proving the bounds are sharp and minimal in order.
- **Key Graph Concepts**: Asymmetric depth, symmetry level, partial automorphisms, strongly regular graphs, conference graphs, bounds in terms of vertices and edges.

---

### 🚀 18. Sums of several linear transformations
- 👤 **Authors**: Xiao‑Hui Yan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05519)

#### 📝 Executive Summary & Innovations
- **Main Result**: For irreducible, coprime linear transformations \(\mathcal L_1,\dots,\mathcal L_k:\mathbb Z^d\to\mathbb Z^d\) and any finite non‑empty set \(A\subseteq\mathbb Z^d\), the authors prove  
  \[
  |\mathcal L_1A+\cdots+\mathcal L_kA|
  \ge \Bigl(\sum_{i=1}^k|\det\mathcal L_i|^{1/d}\Bigr)^{\!d}|A|
  - O\!\bigl(|A|^{1-1/d}\bigr),
  \]  
  confirming Conlon–Lim’s conjecture on the optimal error term; the exponent \(1-1/d\) is shown to be best possible.
- **Key Graph Concepts**: Linear transformations on \(\mathbb Z^d\), sumsets, determinant scaling, additive combinatorics, error‑term optimization, irreducibility and coprimeness conditions.

### 🚀 19. Strong uniformity of integral representation zeta functions of forest quivers
- 👤 **Authors**: Seungjai Lee, Joshua Maglione, Christopher Voll  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05568)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors compute the integral representation zeta functions for all forest quivers and prove a *strong uniformity* property: every local Euler factor is given by a single rational function that does not depend on the place. This “forest \(P\)-Igusa function” is expressed purely in terms of the underlying forest’s combinatorics. As corollaries they verify the Hilbert Series Conjecture for these zeta functions and show that the topological and reduced zeta functions coincide at the volume of the associated order‑polytope, confirming the Coincidence Conjecture in this setting.  
- **Key Graph Concepts**: Forest (acyclic) quivers, underlying undirected forest, order polytope of a poset, Euler factors, rational Igusa‑type functions, Hilbert series, reduced/topological zeta functions.

---

### 🚀 20. The structure of Gem‑induced‑minor‑free graphs
- 👤 **Authors**: Clément Dallard, Cindy Schnyder  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05586)

#### 📝 Executive Summary & Innovations
- **Main Result**: A complete structural description of graphs that exclude the Gem as an induced minor is provided. Every 2‑connected Gem‑induced‑minor‑free graph is either a cograph, the 6‑vertex prism, or admits a 2‑separator whose sides are either cograph components complete to the separator or path‑like components. Consequently, all 3‑connected members (except the prism) are cographs. From this characterization the authors derive a linear‑time recognition algorithm and prove that the class has clique‑width at most 5, a bound that is shown to be tight.  
- **Key Graph Concepts**: Gem (induced minor), induced‑minor‑free graphs, cographs, prism graph, 2‑separator, 2‑connected and 3‑connected graphs, clique‑width, linear‑time recognition algorithm.

---

### 🚀 21. The Active Ranking Algorithm of Jamieson and Nowak: exact constant, Poisson zero cells, and the refutation of the \(O(d\log n)\) bound
- 👤 **Authors**: Olivier Bodini  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05600)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper identifies the exact constant governing the average query complexity of the Jamieson–Nowak active ranking insertion algorithm for random point configurations, and disproves the previously claimed linear dependence on the dimension \(d\). By linking the number of queries to the expected number of facets of the zero cell in an isotropic (or anisotropic) Poisson hyperplane tessellation, the authors show that for every \(d\ge 3\) there exist configurations requiring at least \((2F_{d-1}-\varepsilon)\ln n\) queries, ruling out any universal bound of the form \(C d\log n\). The analysis combines polar representations, Poisson limit theorems, and geometric transfer lemmas.  
- **Key Graph Concepts**: Comparison (ranking) graph, induced hyperplane tessellation, zero cell of a Poisson hyperplane process, facet count \(F_{d-1}\), isotropic/anisotropic Poisson cells, geometric lifting (paraboloid), projection lemmas.

### 🚀 22. Uniform operator formulas for bases of extended Catalan and Shi arrangements
- 👤 **Authors**: Daisuke Suyama  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05676)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces a difference analogue of the Euler operator that preserves Weyl‑group‑invariant logarithmic derivations of the extended Catalan arrangement. Using this operator, together with a polynomial realization and finite spectral projection, the author lifts Terao’s homogeneous basis of the Coxeter multiarrangement to an explicit basis of the Catalan cone and constructs uniform operator formulas for simple‑root bases of the extended Shi arrangement in every crystallographic type.  
- **Key Graph Concepts**: Root systems, Weyl groups, Catalan arrangement, Shi arrangement, logarithmic derivations, Coxeter multiarrangements, Ziegler restriction, operator formulas, extended Catalan cone.

---

### 🚀 23. Totally colored $(F, φ)$‑irregular graphs
- 👤 **Authors**: Tatiana Dovzhenok  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05704)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer \(n \ge 3\) and any total \(\mathcal{C}\)-coloring \(\varphi\) of the complete graph \(K_n\) (or of a tournament \(T\) of order \(n\)), the author proves the existence of infinitely many pairwise non‑isomorphic totally \(\mathcal{C}\)-colored graphs (respectively, oriented graphs) that are \((K_n,\varphi)\)-irregular (respectively, \((T,\varphi)\)-irregular). The work extends the classical theory of \(F\)-irregular graphs to the setting where vertices and edges (or arcs) receive simultaneous colors.  
- **Key Graph Concepts**: Total graph coloring, \((F,\varphi)\)-degree, \((F,\varphi)\)-irregularity, complete graphs, tournaments, colored subgraph isomorphism, graph irregularity, oriented graphs.

---

### 🚀 24. A Counterexample to the Unimodality of the Shifted Vertex‑Nullity Interlace Polynomial
- 👤 **Authors**: Qingying Deng, Chaoyang Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05747)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors disprove the conjecture of Arratia, Bollobás, and Sorkin that the polynomial \(x\,q_G(1+x)\) (where \(q_G\) is the vertex‑nullity interlace polynomial) always has a unimodal coefficient sequence. They exhibit an explicit connected graph on 2 976 vertices whose shifted interlace polynomial violates unimodality, and they also give a probabilistic argument guaranteeing a connected counterexample on just 84 vertices.  
- **Key Graph Concepts**: Vertex‑nullity interlace polynomial, unimodality, interlace polynomial shifts, counterexample construction, combinatorial graph invariants, probabilistic method.

### 🚀 25. Sharp quadratic and cubic Turan thresholds for regular partitions
- 👤 **Authors**: Qi‑Yang Zheng  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05761)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the exact log‑concavity threshold for \(k\)-regular partitions for every \(k\ge 10\) and the precise third‑order Turán threshold for every \(k\ge 6\). These thresholds coincide permanently with the ordinary partition thresholds \(26\) and \(95\) once \(k\ge 30\) and \(k\ge 56\), respectively, thereby confirming the conjecture of Heim and Neuhauser. A unified saddle‑point analysis also yields three distinct negative zeros for the cubic Jensen polynomial uniformly in \(k\), and Rolle’s theorem supplies strict log‑concavity on the same range.
- **Key Graph Concepts**: Regular partitions, Log‑concavity, Turán thresholds, Jensen polynomials, Saddle‑point estimates, Rolle’s theorem (analytic tools applied to combinatorial partitions).

---

### 🚀 26. Mahonian pattern functions, nonnegative and integral representations
- 👤 **Authors**: Eric Babson, Einar Steingrímsson  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05763)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any Mahonian statistic admitting a non‑negative real open‑\(d\) expression also admits a non‑negative integral open‑\(d\) expression, fully classifying the Mahonian 3‑functions with such representations. They exhibit Mahonian 3‑functions lacking any non‑negative open expression of any length, and show that when anchored patterns are permitted, twelve functions require length‑4 integral expressions, establishing sharpness of both the testing bound (length 5) and the representation bound (length 4).  
- **Key Graph Concepts**: Mahonian statistics, Vincular (generalized) patterns, Open patterns, Anchored patterns, Non‑negative integral/real expressions, Permutation pattern classification.

---

### 🚀 27. Packing sufficiently large graphs with one bounded maximum degree
- 👤 **Authors**: Jifu Lin, Heng Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05794)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed integer \(k\), the paper shows that two graphs \(G_{1},G_{2}\) on a sufficiently large common vertex set \(n\) can be packed whenever \(\Delta(G_{1})\le k\) and \((\Delta(G_{1})+1)(\Delta(G_{2})+1)\le n+1\). The bound \(n+1\) is proved to be best possible, even in the extremal case where \(G_{1}\) is a perfect matching.  
- **Key Graph Concepts**: Graph packing, Maximum degree \(\Delta\), Degree product condition, Extremal bound \(n+1\), Large‑order asymptotics, Perfect matching extremal example.

### 🚀 28. A note on hypergraph non-jumps
- 👤 **Authors**: Benjamin Gillott, Benedict Randall Shaw  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05804)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that if a density $\alpha r!/r^{r}$ is the Lagrangian of some $r$‑graph, then for every $s\ge r+5$ the density $\alpha s!/s^{s}$ is a non‑jump for $s$‑graphs. Consequently, the set of $\alpha$ for which $\alpha r!/r^{r}$ is a non‑jump (for sufficiently large $r$) is dense in $[1,\infty)$. Combining this with earlier work of Liu–Pikhurko, they show that for absolute constants $c,C>0$ and all large $r$, every density in $[c\,r!/r^{r},\,C]$ is a non‑jump for $r$‑graphs.  
- **Key Graph Concepts**: Hypergraph density, non‑jump phenomenon, Lagrangian of $r$‑graphs, extremal hypergraph theory, asymptotic density intervals.

---

### 🚀 29. The polyhedra with given automorphism group and minimal number of vertices
- 👤 **Authors**: Riccardo W. Maffucci  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05817)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every finite group that can occur as the automorphism group of a planar 3‑connected graph (i.e., a polyhedron), the paper determines the smallest possible number of vertices $p$ of such a polyhedron and explicitly constructs all polyhedra attaining this minimum.  
- **Key Graph Concepts**: Planar 3‑connected graphs, graph automorphism groups, polyhedral graphs, minimal vertex realizations, interplay of spherical geometry and group actions.

---

### 🚀 30. Sharp Leaf Bounds and Intrinsic Distances for Merge Trees
- 👤 **Authors**: Santiago Pineda Montoya, Edisson Gallego González, Jaiberth Porras Barrera, Johan Heriberto Rúa Muñoz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05838)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces the capacity‑restricted interleaving distance $d_k$ for finite merge trees and proves that (i) $d_k$ is always attained by a piecewise‑affine path whose length is a half‑integer when leaf/branch heights are integral; (ii) any two trees with $n$ and $m$ leaves admit a $d_I$‑geodesic staying within at most $n+m-1$ leaves, and this bound is optimal; (iii) for capacities below this threshold the distance satisfies $d_I \le d_k \le 2d_I$, with the factor‑two bound being sharp for every $k\ge2$. These results resolve Conjectures 24 and 25 of Beers and Grindstaff.  
- **Key Graph Concepts**: Merge trees, interleaving distance, intrinsic metric geometry, leaf‑capacity constraints, bottleneck distance, combinatorial topology of tree‑shaped data.

### 🚀 31. Equitable Increasing Decompositions of Permutations
- 👤 **Authors**: Mathilde Bouvel, Guillaume Fertin, Stéphane Vialette  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05879)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors translate the problem of partitioning a permutation into \(k\) equal‑length increasing subsequences into an equitable proper vertex‑coloring problem on permutation graphs. They analyse the computational complexity of this recognition problem, showing how it varies with the number of subsequences \(k\), the common length \(m=n/k\), and under various pattern‑avoidance restrictions, as well as when \(k\) ranges over the non‑trivial proper divisors of \(n\).  
- **Key Graph Concepts**:  
  - Permutation graphs  
  - Equitable proper vertex coloring  
  - Complexity classes (NP‑completeness, polynomial‑time cases)  
  - Pattern avoidance in permutations  

---

### 🚀 32. Interlacing of genus polynomials for iterated 3‑wheels and 3‑prisms
- 👤 **Authors**: Shi‑Mei Ma  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06072)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles two long‑standing conjectures by proving that the normalized genus polynomials of iterated 3‑wheels (\(W_n\)) and iterated 3‑prisms (\(P_n\)) are real‑rooted with simple negative zeros and satisfy the strict interlacing chain  
  \[
  W_n \prec P_n \prec W_{n+1}.
  \]  
  Consequently, both genus distributions are log‑concave, and the three entries of Stahl’s prism generating vector \(M_8^n v_8\) also exhibit pairwise strict interlacing for all \(n\ge 1\).  
- **Key Graph Concepts**:  
  - Genus polynomial / genus distribution  
  - Real‑rootedness and interlacing of polynomial zeros  
  - Iterated 3‑wheels and 3‑prisms (families of graphs)  
  - Log‑concavity in combinatorial sequences  
  - Stahl’s prism generating vector  

---

### 🚀 33. On the Ramsey number of the Petersen graph
- 👤 **Authors**: Dermot McCarthy  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06228)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author establishes a new lower bound \(R(Petersen) \ge 22\) for the Ramsey number of the Petersen graph, improving the previous bound of 19. The proof hinges on showing that the self‑complementary Sachs graph of order 21 does **not** contain a Petersen subgraph, thereby demonstrating that a 21‑vertex complete graph can be 2‑colored without forcing a monochromatic Petersen copy.  
- **Key Graph Concepts**:  
  - Ramsey numbers (specifically for the Petersen graph)  
  - Petersen graph (a classic 3‑regular, 10‑vertex graph)  
  - Sachs graph (self‑complementary graph of order 21)  
  - Extremal graph theory / subgraph containment  

---

### 🚀 34. Lexicographic amplification for directed hypergraphs
- 👤 **Authors**: Sepehr Hajebi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06264)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves an *amplification theorem* for \(r\)-digraphs (\(r\ge 3\)): there exist arbitrarily large \(r\)-digraphs whose independence number grows sub‑polynomially while every small induced subdigraph coincides with a lexicographic power of a single arc (which alone has only polynomial‑size independent sets).  Using this theorem as a black box, the author settles several long‑standing questions, notably confirming a conjecture of Conlon et al. on polynomial off‑diagonal hypergraph Ramsey numbers, and disproving the multicolour Erdős–Hajnal and directed Erdős–Hajnal conjectures for three or more colours.  
- **Key Graph Concepts**:  
  - \(r\)-digraphs (directed hypergraphs)  
  - Independence number, sub‑polynomial growth  
  - Lexicographic powers of arcs  
  - Hypergraph Ramsey numbers \(R(H,n)\)  
  - Hypergraph Erdős–Rogers functions  
  - Multicolour Erdős–Hajnal conjecture  
  - Directed Erdős–Hajnal conjecture, dichromatic number  

---

### 🚀 35. Small Ramsey numbers in Lean
- 👤 **Authors**: Mayank Kejriwal  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04412)

#### 📝 Executive Summary & Innovations
- **Main Result**: A comprehensive Lean 4 development formalizes the exact values of several small two‑colour Ramsey numbers—including the previously unformalized \(R(3,6)=18\)—directly from the definition, and mechanizes the Graver‑Yackel edge‑counting method to automatically generate 131 non‑trivial minimum‑edge bounds for triangle‑free graphs.  The work also demonstrates the limits of purely counting arguments for \(R(3,7)\) and provides a machine‑checked framework for verifying lower‑bound constructions via clique searches on graphs up to 173 vertices.  
- **Key Graph Concepts**:  
  - Small Ramsey numbers \(R(3,3), R(3,4), R(3,5), R(4,4), R(3,3,3), R(3,6), R(3,7)\)  
  - Formal verification (Lean 4, Mathlib)  
  - Graver‑Yackel edge‑counting method  
  - Triangle‑free graphs, minimum‑edge bounds  
  - Clique search, computer‑checked lower bounds  
  - Computational graph theory, formalized combinatorial proofs  

---

### 🚀 36. Cops and Robbers with Reversible Patrol: Minimum Capture Radius on Trees
- 👤 **Authors**: Wit Kowal  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04414)

#### 📝 Executive Summary & Innovations
- **Main Result**: For the reversible‑patrol variant of the Cops and Robbers game on trees, the paper derives exact closed‑form expressions for the two capture‑radius parameters \(\tilde{\rho}(G)\) (guaranteed capture) and \(\tilde{\rho}_1(G)\) (almost‑sure capture).  It further identifies precisely which trees satisfy \(\tilde{\rho}_1(G)=\tilde{\rho}(G)\) and presents a linear‑time algorithm that computes both parameters for any input tree.  
- **Key Graph Concepts**:  
  - Cops and Robbers pursuit game, reversible patrol  
  - Capture radius \(\rho\) and parameters \(\tilde{\rho}(G), \tilde{\rho}_1(G)\)  
  - Trees, tree‑based pursuit strategies  
  - Probabilistic vs. deterministic capture guarantees  
  - Linear‑time graph algorithms, algorithmic graph theory  

---

### 🚀 37. Deterministic Exact Matching in Subexponential Time
- 👤 **Authors**: Dave Goel  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04427)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a deterministic algorithm that solves the Exact Matching problem on general \(n\)-vertex graphs in time \(2^{2^{K'(\log_2 n)^{3/4}}}=2^{n^{o(1)}}\), and also handles prescribed total‑weight and label‑sum variants for edge weights bounded by \([-n^{C},n^{C}]\) or finite abelian groups of size at most \(n^{C}\). A by‑product is a deterministic subexponential‑time algorithm for low‑degree integer polynomial identity testing (PIT) on arithmetic circuits of size \(s\), running in time \(2^{2^{K(\log_2 s)^{3/4}}}=2^{s^{o(1)}}\).  
- **Key Graph Concepts**: Exact Matching, Perfect Matching with red/blue edges, Pfaffian circuits, Permanent lower bounds, Finite abelian groups, Polynomial Identity Testing (PIT), Deterministic subexponential algorithms.

---

### 🚀 38. On isomorphism testing of strongly regular direction graphs
- 👤 **Authors**: Mikhael Muzychuk, Ilia Ponomarenko, Chi Hoi Yip  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04430)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors identify a large class of direction graphs (over a finite field \(\mathbb{F}_q\)) that includes almost all such graphs as \(q\to\infty\). For any graph in this class, every isomorphism to another direction graph over the same field lies in the affine‑semilinear group \(\mathrm{A\Gamma L}(2,\mathbb{F})\), yielding a polynomial‑time isomorphism test whose complexity is polynomial in \(q\). Moreover, when the field extension degree over its prime subfield is bounded, the isomorphism problem is always polynomial‑time, and almost all direction graphs have only translation and scalar‑multiplication automorphisms.  
- **Key Graph Concepts**: Direction graphs, Strongly regular graphs, Finite fields \(\mathbb{F}_q\), Affine‑semilinear group \(\mathrm{A\Gamma L}(2,\mathbb{F})\), Graph isomorphism testing, Automorphism groups, Polynomial‑time algorithms.

---

### 🚀 39. Induced and Isometric Path Cover and Partition on Distance‑Hereditary and Chain Graphs
- 👤 **Authors**: Gautam K. Das, Kamal Santra  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04442)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper delivers dynamic‑programming algorithms for covering and partitioning vertices with induced (hence also isometric) paths. For an \(n\)-vertex distance‑hereditary graph the minimum cover/partition can be computed in \(O(n^{9})\) time; for cographs the same problems are solvable in \(O(n^{5})\) time. For chain graphs, a refined analysis yields an \(O(n^{4})\) algorithm for the partition problem and an \(O(n^{5})\) algorithm for the cover problem. The algorithms exploit binary decomposition (distance‑hereditary) and canonical partitions (chain graphs).  
- **Key Graph Concepts**: Induced paths, Isometric paths, Path cover, Path partition, Distance‑hereditary graphs, Cographs, Chain graphs, Binary decomposition, Dynamic programming, Graph decomposition techniques.

---

### 🚀 40. Partial Conflict-Free Coloring on AT-Free and Permutation Graphs
- 👤 **Authors**: Sriram Bhyravarapu, Gautam K. Das, Kamal Santra  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04445)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Distinguishing whether the optimum partial conflict‑free coloring uses two versus three colors is NP‑hard for both open and closed neighbourhoods, even on connected cocomparability graphs of diameter three.  
  2. Every AT‑free graph without isolated vertices admits a linear‑time construction of a partial conflict‑free coloring using at most three colors for both neighbourhood conventions.  
  3. For permutation graphs an optimal coloring can be found in \(O(n^{9})\) time, while on AT‑free graphs the open‑neighbourhood case reduces to a maximum‑weight independent set solvable in \(O(n+\min\{m^{2},n^{3}\})\) time.

- **Key Graph Concepts**:  
  - Partial conflict‑free coloring (open vs. closed neighbourhoods)  
  - AT‑free graphs, cocomparability graphs, permutation graphs  
  - Diameter‑three graphs, isolated‑vertex‑free graphs  
  - Maximum‑weight independent set on cocomparability graphs  
  - Efficient domination, dynamic programming  

---

### 🚀 41. The Simplicial Chromatic Polynomial: Hypergraphs, Matchings, and Categorifications
- 👤 **Authors**: Jai Aslam, Benjamin Erickson, Radmila Sazdanovic  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04527)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Introduces the simplicial chromatic polynomial of a simplicial complex \(S\) and proves it coincides with the chromatic polynomial of the clutter of minimal non‑faces \(\mathcal{G}_S\).  
  2. Shows that the associated simplicial configuration space, state‑sum cohomology, coloring complex, and coloring ideal all match their hypergraph counterparts, yielding a unified framework.  
  3. Provides a positive falling‑factorial expansion of the polynomial; in dimension one this expansion recovers the matching numbers of a graph.

- **Key Graph Concepts**:  
  - Simplicial chromatic polynomial, hypergraph clutter, minimal non‑faces  
  - Configuration spaces, state‑sum cohomology, coloring complexes, coloring ideals  
  - Matching numbers, falling‑factorial expansion, hypergraph chromatic cohomology  

---

### 🚀 42. From Fractional 3-Edge-Connectivity to 2-Edge-Connectivity
- 👤 **Authors**: Cheng‑Hao Fu, Nathan Klein, Zhuan Khye Koh  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04536)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Presents an algorithm that constructs a 2‑edge‑connected spanning subgraph whose total cost does not exceed that of the cheapest fractionally 3‑edge‑connected graph.  
  2. Demonstrates that every fractionally 3‑edge‑connected graph can be expressed as a convex combination of integral 2‑edge‑connected graphs, establishing the first non‑trivial case of the conjecture that fractionally \(k\)-edge‑connected graphs decompose into convex combinations of \((k-1)\)-edge‑connected graphs.

- **Key Graph Concepts**:  
  - Fractional edge‑connectivity, 2‑edge‑connected graphs, convex combinations  
  - Approximation algorithms for edge‑connectivity, combinatorial optimization  
  - Graph cost models, integral vs. fractional connectivity  

---

### 🚀 43. Constant-Factor Hardness of Treewidth and Related Parameters
- 👤 **Authors**: Édouard Bonnet  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04558)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every fixed constant \(r>1\), it is NP‑hard to distinguish cubic bipartite graphs whose treedepth and cutwidth are at most \(k\) from those whose treewidth exceeds \(rk\). Consequently, no polynomial‑time algorithm can approximate treewidth (and a host of other width parameters) within any constant factor unless \(P=NP\). The proof builds on the recent hardness result for Uniform Sparsest Cut.
- **Key Graph Concepts**: Treewidth, Pathwidth, Treedepth, Cutwidth, Clique‑width, Rank‑width, Mim‑width, Sim‑width, Minimum Linear Arrangement, Minimum Bisection, Cubic Bipartite Graphs, Uniform Sparsest Cut.

---

### 🚀 44. Symbolic powers of binomial edge ideals via \(d\)-sequences
- 👤 **Authors**: Marie Amalore Nambi, S Selvaraja  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04627)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors completely classify graphs whose edge binomials form a \(d\)-sequence, adding a single family of bicyclic graphs to the known trees and unicyclic cases. For all such \(d\)-sequence forests and cycles of length \(\ge 4\), symbolic and ordinary powers of the binomial edge ideal coincide with constant depth, settling a conjecture of Jayanthan–Kumar–Sarkar. They also derive lower bounds on the resurgence and exhibit families (e.g., whisker graphs of odd cycles) where symbolic and ordinary powers diverge, answering a question of Ene–Rinaldo–Terai.
- **Key Graph Concepts**: Binomial Edge Ideals, \(d\)-sequences, Symbolic Powers, Ordinary Powers, Associated Primes, Cohen–Macaulay Rings, Gorenstein Rings, Linear Type, Forests, Cycles, Bicyclic Graphs, Whisker Graphs, Resurgence.

---

### 🚀 45. Thrackle‑based Optimization of Simplicial Refinement with the Reduced Coxeter‑Freudenthal‑Kuhn Decomposition
- 👤 **Authors**: John I. Parks, Raphaël Tinarrage, David M. Williams  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04742)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces a *reduced* Coxeter‑Freudenthal‑Kuhn (CFK) decomposition encoded via thrackles, providing a combinatorial criterion for geometric embeddability. It formulates the selection of edge contractions as a constrained optimization problem that admits a 2‑SAT representation, enabling practical refinement of high‑dimensional meshes; experimental results are presented up to six dimensions.
- **Key Graph Concepts**: Coxeter‑Freudenthal‑Kuhn Decomposition, Thrackles, Simplicial Refinement, Mesh Quality, High‑Dimensional Triangulations, Combinatorial Optimization, 2‑SAT Formulation, Edge Contractions.

### 🚀 46. On the linearized Fay relations satisfied by elliptic multiple zeta values
- 👤 **Authors**: Jin Cao, Yizhou Li, Jie Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04760)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors identify the linearized Fay operator (after Chevalley decomposition and base change) with the random‑to‑top operator acting on the coinvariant regular representation. Using the spectral decomposition of this operator they prove that its kernel is a free module, compute its Hilbert series, and exhibit an explicit resolution via the graded derangement representation.  
- **Key Graph Concepts**:  
  - Random‑to‑top operator (combinatorial operator on permutations)  
  - Coinvariant regular representation (related to symmetric group actions)  
  - Spectral decomposition techniques  
  - Graded derangement representation and its resolution  

---

### 🚀 47. Sharp Asymptotics for an Extremal Problem of Erdős on Lagrange Interpolation
- 👤 **Authors**: Karam Gill, Bryan Bu, Hyunjun Yi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04889)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper disproves Erdős’s conjectured asymptotic $\min I = 2-(1+o(1))/n$ and shows the true second‑order term is $c_* = \Gamma(1/4)^4/(16\pi^2)\approx1.0942$, i.e.  
  \[
  \min I = 2-\frac{c_*+o(1)}{n}.
  \]  
  Moreover, it proves a universal lower bound $\min I>2-5/n$ for all $n\ge3$ and characterises the extremal node systems via Prüfer phases that converge to those of the Gauss‑Lobatto nodes for the weight $(1-x^2)^{1/4}$.  
- **Key Graph Concepts**:  
  - Prüfer phases (originating from Prüfer codes for trees)  
  - Gauss and Gauss‑Lobatto nodes (extremal configurations reminiscent of optimal graph layouts)  
  - Generalized Jacobi weights and associated extremal functional $\Lambda[w]$  
  - Extremal combinatorial optimization (analogous to extremal graph problems)  

---

### 🚀 48. Resolution Proofs of Hamiltonian‑type Problems in Expanders
- 👤 **Authors**: Alexander Shekhovtsov, Dmitry Sokolov, Georgii Zakharov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05091)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish that any resolution proof refuting the existence of a Hamiltonian cycle of length $n+1$ in an $n$‑vertex expander, or a cycle of even length $n$ in an unbalanced bipartite expander, must have size at least $2^{\,n/\operatorname{polylog}(n)}$. The proof hinges on a new, strengthened Friedman–Pippenger embedding technique that allows arbitrary vertices to be added to the embedding image.  
- **Key Graph Concepts**:  
  - Expander graphs (highly connected sparse graphs)  
  - Hamiltonian cycles and Hamiltonian‑type properties  
  - Unbalanced bipartite expanders  
  - Friedman–Pippenger embedding method with rollbacks  
  - Proof complexity in the resolution proof system  

---

### 🚀 49. Three-Point Conformal Blocks in Type \(A\) via Theta Bases and Laurent Phenomenon Algebras
- 👤 **Authors**: Jiarui Fei  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05264)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every ordered triple of dominant integral weights of \(\mathrm{SL}_N\) the author builds a theta basis of the corresponding tensor‑invariant space that respects the three‑point conformal‑block filtration at all levels.  The conformal‑block algebra is realized as an upper Laurent phenomenon algebra, and its mutation charts yield explicit theta functions and vanishing orders on the open conformal‑block set; for \(N\ge 4\) the paper determines the exact “threshold level’’ in affine coordinates and exhibits lattice‑point formulas for dimensions of conformal blocks on stable curves of any genus.  
- **Key Graph Concepts**: Trivalent graphs (gluing three‑point cones), toric degeneration, affine half‑spin cone, theta bases, Laurent phenomenon algebras, lattice‑point enumeration, factorization algebras, conformal‑block filtration.

---

### 🚀 50. Optimal Balanced Separators for Mixed Ball and Sphere Graphs
- 👤 **Authors**: Jack Spalding-Jamieson, Frederick Stock  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05392)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that for any dimension \(d\) the intersection graph of an arbitrary collection of balls and spheres in \(\mathbb{R}^d\) admits a \(2/3\)-balanced vertex separator of size \(O\!\big(\sqrt{d}\,m^{1/d}n^{1-2/d}\big)\), and they give a linear‑expected‑time algorithm to find such a separator when the geometric representation is supplied.  This separator size is optimal up to constant factors and improves the dependence on \(d\) from exponential to \(\sqrt d\) compared with the previous best result.  
- **Key Graph Concepts**: Intersection graphs of balls and spheres, \(2/3\)-balanced vertex separators, geometric representation, separator size bounds \(O(\sqrt{d}m^{1/d}n^{1-2/d})\), linear‑time separator construction, high‑dimensional graph separators.

---

### 🚀 51. Crossing Numbers in the Annulus Revisited
- 👤 **Authors**: Grzegorz Gutowski, Dominik Jilg, Ignaz Rutter, Alexander Wolff  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05732)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles a two‑decade‑old conjecture by proving that, for bipartite graphs drawn in the annulus with prescribed cyclic orders on the two boundary circles, the crossing number equals the pair crossing number.  Moreover, it shows that both numbers can be computed via a single minimum \(s\)–\(t\) cut, while the odd crossing number is weakly NP‑hard in the weighted setting.  Finally, it extends the technique to the sphere with three holes, providing the first polynomial‑time algorithm for the crossing number in that topology.  
- **Key Graph Concepts**: Crossing number, pair crossing number, odd crossing number, annulus drawings, bipartite graphs with cyclic orders, linear programming formulation, minimum \(s\)–\(t\) cut reduction, NP‑hardness, sphere with multiple holes.

### 🚀 52. Guillotine Cuts for Rectangle Packings and Independent Sets
- 👤 **Authors**: Rishikesh Gajjala, Rajiv Raman, Saurabh Ray  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06102)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that for any packing of \(n\) axis‑parallel rectangles, the largest subfamily that can be separated by a sequence of horizontal and vertical guillotine cuts has size \(\Theta\!\bigl(n/\log^{*} n\bigr)\).  Moreover, for every fixed \(\varepsilon>0\) they present a simple polynomial‑time \((2+\varepsilon)\)-approximation algorithm for the maximum independent set of rectangles, matching the best known approximation ratio.  
- **Key Graph Concepts**:  
  - Rectangle intersection graphs (geometric intersection graphs)  
  - Independent set in geometric graphs  
  - Guillotine cuts (recursive partitioning)  
  - Approximation algorithms for NP‑hard graph problems  
  - Axis‑parallel rectangle packings  

---

### 🚀 53. Refined $b$-conjecture, Hurwitz theory and Hilbert schemes
- 👤 **Authors**: Sergey Mozgovoy  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06115)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper develops an equivariant intersection‑theoretic framework for Hilbert schemes of points on the affine plane, linking Jack symmetric functions with Hurwitz theory.  Two‑parameter positivity conjectures for cup‑product coefficients and connected correlators are formulated and their integrality is proved, showing that these conjectures refine both the matching‑Jack and the classical \(b\)-conjectures.  Additionally, weighted \(b\)-Hurwitz numbers are realized as matrix coefficients of natural tautological cup‑product operators.  
- **Key Graph Concepts**:  
  - Not directly graph‑theoretic; the work lies in algebraic combinatorics and enumerative geometry.  
  - Connections to symmetric functions and Hurwitz numbers (combinatorial structures).  

---

### 🚀 54. The nonnegative inverse eigenvalue problem of order four via invariant quadrilaterals
- 👤 **Authors**: Brecht Verbeken, Vincent Ginis  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06145)

#### 📝 Executive Summary & Innovations
- **Main Result**: A new constructive proof is given for the complete solution of the nonnegative inverse eigenvalue problem (NIEP) when \(n=4\).  For a prescribed Perron root \(1\) and a fixed nonreal conjugate pair \(z,\bar z\), the admissible fourth eigenvalue \(t\) forms a closed interval, and the authors describe explicit stochastic realizations that achieve every value in this interval.  The construction hinges on interpreting the eigenvector coordinates as vertices of an invariant convex quadrilateral and using weighted averages along its diagonals to produce the required left eigenvectors.  
- **Key Graph Concepts**:  
  - Spectral graph theory (eigenvalues of nonnegative matrices, adjacency matrices)  
  - Nonnegative inverse eigenvalue problem (NIEP)  
  - Stochastic matrices and Perron–Frobenius theory  
  - Geometric interpretation via invariant quadrilaterals (convex polygons)  

---

### 🚀 55. Regularity of intermediate ideals between powers of edge ideals
- 👤 **Authors**: L. A. Dupont García, J. Martínez‑Bernal  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06271)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors disprove the Minh–Vu conjecture that adjoining minimal generators of the symbolic power \(I^{(q)}\) to the ordinary power \(I^{q}\) of an edge ideal never raises its Castelnuovo–Mumford regularity.  They exhibit families of graphs (as small as six vertices) for which the regularity can increase without bound, and they show that the rigidity theorem of Minh–Vu is sharp for integral closures (range \(q\le 4\)).  In contrast, they prove a rigidity phenomenon for disjoint unions of cliques.
- **Key Graph Concepts**: Edge ideals, symbolic powers, integral closures, Castelnuovo–Mumford regularity, leaf variables, rigidity theorem, disjoint unions of cliques, monomial ideals, characteristic‑dependent behavior.

---

### 🚀 56. Improved Lower Bounds for Multicolour Ramsey Numbers using SAT‑Solvers
- 👤 **Authors**: Fred Rowley  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2203.13476)

#### 📝 Executive Summary & Innovations
- **Main Result**: By generating “template graphs” and feeding their colouring constraints to parallel SAT‑solvers, the paper establishes substantially higher lower bounds for a wide spectrum of multicolour Ramsey numbers, e.g. \(R_{3}(8)\ge 7174\), \(R_{3}(9)\ge 15041\), \(R(3,6,6)\ge 338\), \(R(3,8,8)\ge 941\), and improves asymptotic bounds for \(\Gamma(k)=\lim_{r\to\infty}R_{r}(k)^{1/r}\).  The method also yields new bounds for mixed‑parameter cases such as \(R(3,4,5,5)\) and \(R(3,5,5,5)\).
- **Key Graph Concepts**: Multicolour Ramsey numbers, linear and cyclic graph colourings, template graphs \((k,k,3)\) and \((k,l,3)\), SAT‑solver techniques (PeneLoPe, Plingeling), lower‑bound constructions, extremal graph theory, asymptotic Ramsey growth \(\Gamma(k)\).

---

### 🚀 57. Invariant systems of weighted representatives
- 👤 **Authors**: Anton A. Klyachko, Mikhail S. Terekhov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2306.11883)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct the first connected graphs \(K\) for which the classical bound \(|E(K)|\cdot n\) on the size of an automorphism‑invariant edge set destroying all copies of \(K\) after deleting \(n\) edges is not optimal.  Their construction relies on a weighted analogue of the known “cost of symmetry” estimate, demonstrating that fewer invariant edges can suffice.
- **Key Graph Concepts**: Graph automorphisms, invariant edge sets, subgraph destruction, weighted representatives, symmetry cost, extremal edge‑deletion problems, connected graphs \(K\).

### 🚀 58. Antimagic labellings of (k, 2)-bipartite biregular graphs
- 👤 **Authors**: Grégoire Beaudoire, Cédric Bentz, Christophe Picouleau  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2408.11931)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that every connected \((k,2)\)-bipartite biregular graph is antimagic when \(k\ge 4\) is even, and also when \(k\ge 3\) is odd.  They further show that non‑connected \((k,2)\)-bipartite graphs are antimagic for \(k\equiv0\pmod 4\), and more generally for any even \(k\) provided each component contains an even number of vertices of degree \(k\).  A new construction is introduced showing that graphs obtained from any \(k\)-regular graph by subdividing each edge exactly once are also antimagic.
- **Key Graph Concepts**: Antimagic edge labeling, bipartite biregular graphs \((k,2)\), regular graphs, edge subdivision, vertex‑sum distinctness, parity conditions on degrees.

---

### 🚀 59. The non-existence of some Moore polygons and spectral Moore bounds
- 👤 **Authors**: Sebastian M. Cioabă, Vishal Gupta, Hiroshi Nozaki, Ziqing Xiang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2512.09680)

#### 📝 Executive Summary & Innovations
- **Main Result**: Two new non‑existence theorems for Moore polygons with prescribed parameters are established, complementing earlier diameter‑6 impossibility results.  The paper determines exact values of the extremal function \(v(k,\theta)\): \(v(4,\sqrt{2})=14\) (realised by the co‑Heawood graph) and \(v(5,\sqrt{2})=v(5,\sqrt{5}-1)=16\) (realised by the folded 5‑cube).  Moreover, it proves that any connected 5‑regular graph with second eigenvalue exceeding 1 satisfies \(\lambda_2\ge\sqrt{5}-1\), with equality attained uniquely by a 10‑vertex graph, and confirms a strengthened form of Kolokolnikov’s 2015 conjecture on cubic graphs.
- **Key Graph Concepts**: Moore polygons, spectral Moore bound, second largest eigenvalue, regular graphs, distance‑regular graphs, linear programming bound (Nozaki), Alon–Boppana–Serre bound, extremal spectral graph theory.

---

### 🚀 60. Spanning Components and Surfaces Under Minimum Vertex Degree
- 👤 **Authors**: Jack Allsop, Ander Lamaison, Richard Lang, Silas Rathke  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2512.24242)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a 3‑uniform hypergraph \(G\) on \(n\) vertices, the authors show that a minimum vertex‑degree condition \(\delta_1(G) \ge \bigl(\tfrac12+o(1)\bigr)\binom{n}{2}\) guarantees the existence of a spanning (tight) component, while \(\delta_1(G) \ge \bigl(\tfrac59+o(1)\bigr)\binom{n}{2}\) ensures a spanning copy of any fixed combinatorial surface.  Both thresholds are proved to be asymptotically optimal, extending earlier codegree results to vertex‑degree settings.
- **Key Graph Concepts**: 3‑uniform hypergraphs, minimum vertex‑degree \(\delta_1\), spanning (tight) component, combinatorial surface embedding, extremal hypergraph theory, asymptotically optimal degree thresholds.

### 🚀 61. On Generalizations of Maiorana‑McFarland and $\mathcal{PS}_{ap}$ Functions  
- 👤 **Authors**: Sezel Alkan, Nurdagül Anbar, Athina Avrantini, Erroxe Etxabarri‑Alberdi, Tekgül Kalaycı, Beatrice Toesca  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2603.28485)

#### 📝 Executive Summary & Innovations  
- **Main Result**: The authors construct new families of generalized Maiorana‑McFarland bent functions that are not EA‑equivalent to any function in the classical $\mathcal{M}$ or $\mathcal{PS}_{ap}$ classes, thereby lying outside the completed versions of these classes.  They also give sufficient conditions for generalized $\mathcal{PS}_{ap}$ bent functions to be indecomposable (i.e., admit neither bent nor semibent decompositions), obtaining indecomposability results for bent functions derived from permutation polynomials, including APN monomials.  
- **Key Graph Concepts**: Bent functions, Maiorana‑McFarland class, Desarguesian partial spread ($\mathcal{PS}_{ap}$) class, EA‑equivalence, Decomposition (bent/semibent), Permutation polynomials, Almost Perfect Nonlinear (APN) monomials, Second‑order derivatives, Algebraic curves, Function fields.  

---  

### 🚀 62. Adjacent vertices of small degree in minimal matching covered graphs  
- 👤 **Authors**: Xiaoling He, Fuliang Lu, Heping Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2604.00361)

#### 📝 Executive Summary & Innovations  
- **Main Result**: It is proved that every minimal matching‑covered graph with at least four vertices contains at least two non‑adjacent edges, each of which is either a 2‑line or a 3‑line.  As a corollary, any such graph of minimum degree 3 must have at least four vertices of degree 3, and the obtained lower bounds for the number of 3‑lines and cubic vertices are shown to be sharp.  
- **Key Graph Concepts**: Matching‑covered graphs, Minimal matching‑covered graphs, Perfect matching, $k$‑line (edge whose ends both have degree $k$), Ear decomposition, Minimum degree, Cubic vertices, 2‑lines, 3‑lines.  

---  

### 🚀 63. Real Reliability Roots of Simple Graphs are Dense in \((-1,0)\)  
- 👤 **Authors**: Mohamed Omar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2604.03530)

#### 📝 Executive Summary & Innovations  
- **Main Result**: The paper establishes that the closure of the set of real roots of all‑terminal reliability polynomials of simple graphs is exactly \([-1,0]\cup\{1\}\), confirming a conjecture of Brown and McMullin.  The proof hinges on showing that the real reliability roots of edge‑substitution graphs \(G[H]\), with \(G\) ranging over connected multigraphs and \(H\) over complete graphs missing a single edge, are dense in \([-1,0]\).  
- **Key Graph Concepts**: All‑terminal reliability polynomial, Real reliability roots, Simple graphs, Edge‑substitution graphs, Density of roots, Multigraphs, Graph reliability, Closure of root sets.  

---

### 🚀 64. Revisiting Ammann bars: new aperiodic tile sets
- 👤 **Authors**: Shigeki Akiyama, Tadahisa Hamada, Katsuki Ito  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2607.14693)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce a construction that, for any real quadratic irrational α, yields a finite aperiodic tile set whose tilings all contain a Sturmian lattice of slope α (up to Galois conjugacy).  The expansion constants of these tile sets realize a unit in every real quadratic field, and the construction avoids any substitution or hierarchical mechanism.  
- **Key Graph Concepts**: Sturmian lattice, aperiodic tilings, matching rules, quadratic irrational slopes, combinatorial lattice structures.

---

### 🚀 65. Positivity Rigidity and Pieri States on the Grossman‑Larson Algebra
- 👤 **Authors**: Shengjun Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.31026)

#### 📝 Executive Summary & Innovations
- **Main Result**: A positivity‑rigidity theorem is proved: a linear functional on the Grossman‑Larson algebra that is non‑negative on all tree basis elements branching away from the root is a trace precisely when it commutes with left‑multiplication by the two‑vertex tree element \(F_\tau\).  Consequently, two‑sided Pieri states are exactly the convex mixtures of Kingman‑paintbox characters, and every left/right Pieri state converges to a two‑sided state under repeated deletion of the oldest non‑root vertex.  
- **Key Graph Concepts**: Grossman‑Larson algebra, rooted‑tree graph (Hoffman’s graph), Pieri states, central measures, symmetric functions, Kingman paintbox, trace rigidity.

---

### 🚀 66. Polynomial families of incident flags and explicit off‑diagonal Ramsey graphs
- 👤 **Authors**: Brecht F. Verbeken  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.06081)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents an explicit construction of off‑diagonal Ramsey graphs using incident point‑hyperplane flags, achieving a power‑law lower bound \(R(s,t) \ge t^{(1/2-o(1))\,s/\log_2 s}\) for growing \(s\).  For fixed \(s\) the exponent matches the fractional endpoint, e.g., \(R(16,t) \ge \Omega(t^{2.0539\ldots})\), and the construction runs in deterministic polynomial time after preprocessing.  
- **Key Graph Concepts**: Off‑diagonal Ramsey graphs, incidence geometry (point‑hyperplane flags), explicit constructions, Ramsey numbers \(R(s,t)\), polynomial‑time adjacency testing, extremal graph theory.

### 🚀 67. Zero forcing in generalized Petersen graphs: improved stabilization and sharp small-step thresholds
- 👤 **Authors**: Arnav Krishnan, Haobo Ma, Wenlin Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.24059)

#### 📝 Executive Summary & Innovations
- **Main Result**: The zero forcing number of the generalized Petersen graph \(P(n,k)\) is proved to be exactly \(2k+2\) for every integer \(k\ge 2\) and \(n\ge 2k^{2}+1\), removing the earlier coprimality restriction and improving the previous sufficient bound \(2k^{2}+k+1\).  For the special case \(k=6\) the authors narrow the stabilization threshold to the interval \([32,73]\), and they give sharp boundary/fort proofs establishing thresholds \(13\) for \(k=3\) and \(18\) for \(k=4\), together with exact zero‑forcing numbers below those thresholds.  
- **Key Graph Concepts**: Generalized Petersen graphs, Zero forcing number, Stabilization threshold, Stalled sets, Outer/inner edges, Boundary and fort techniques, Extremal graph parameters.

---

### 🚀 68. The symbolic pfaffian method I: A generalization of the Gallucio‑Loebl‑Tesler Theorem
- 👤 **Authors**: Enrique Junchaya, Cláudio L. Lucchesi, Alberto A. A. Miranda  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.00468)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the *symbolic pfaffian number* \(\operatorname{spf}(G)\) and prove the universal inequality \(\operatorname{pf}(G)\le 2^{\operatorname{spf}(G)}\), which simultaneously subsumes the Galluccio‑Loebl‑Tesler bound \(\operatorname{pf}(G)\le 4^{g(G)}\) and Norine’s refinement \(\operatorname{pf}(G)\le 4^{g_{\mathcal M}(G)}\).  They also show \(\operatorname{spf}(G)\le 2\,g_{\mathcal M}(G)\) and that \(\operatorname{spf}(G)=O(\log |\mathcal M(G)|)\), yielding the improved upper bound \(\operatorname{pf}(K_{2n}) = 2^{O(n\log n)}\).  Additionally, they establish tight lower bounds, e.g., \(\operatorname{pf}(G)=4\) iff \(\operatorname{spf}(G)=2\).  
- **Key Graph Concepts**: Pfaffian number, Symbolic pfaffian number, Perfect matchings, Orientable genus, Minimum genus with even‑crossing matchings, Complete graphs \(K_{2n}\), Graph drawing on surfaces, Algebraic graph invariants.

---

### 🚀 69. Triples in matroid circuits
- 👤 **Authors**: Jim Geelen, Bert Gerards, Geoff Whittle  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.20960)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a vertically 5‑connected representable matroid \(M\) and any four‑element independent set \(X\), the paper proves a dichotomy: either some circuit of \(M\) contains at least three elements of \(X\), or \(M\) admits a representation in which every column has at most two non‑zero entries and each column indexed by \(X\) has exactly one non‑zero entry.  A version of this theorem is also established without the vertical 5‑connectivity hypothesis.  
- **Key Graph Concepts**: Matroid circuits, Vertically 5‑connected matroids, Representable matroids, Sparse column representations, Independence, Connectivity in matroids (analogue of graph connectivity).

### 🚀 70. Quadratic and linear bounds for quasiplanar graphs
- 👤 **Authors**: Aleksa Milojević, Patryk Morawski, János Pach, Ankan Sadhu, Benny Sudakov, Gábor Tardos, Istvan Tomon, Ji Zeng  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.21416)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any \(k\)-quasiplanar graph on \(n\) vertices has at most \(O(k^{2}n)\) edges, improving the previously known super‑exponential dependence on \(k\). For geometric \(k\)-quasiplanar graphs drawn with straight‑line segments they obtain the optimal linear bound \(O(kn)\). They also exhibit a construction with \(\Omega(k^{8/7}n)\) edges, showing that the true extremal function lies between these bounds.
- **Key Graph Concepts**: quasiplanar graphs, geometric (straight‑line) drawings, extremal edge bounds, combinatorial charging scheme, Erdős–Szekeres type arguments, planar topology.

---

### 🚀 71. Totally odd clique immersions in graphs with bounded independence number
- 👤 **Authors**: Sebastián Bustamante  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.28470)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any \(n\)-vertex graph with independence number \(\alpha(G)\le a\) (\(a\ge2\)), the paper guarantees a totally odd strong immersion of a clique of order \(\left\lceil\frac{n+a-1}{2a-\tfrac32}\right\rceil\) where every branch path has length at most \(2a-1\). Moreover, if a graph with \(\alpha(G)\le a\) avoids such an immersion of \(K_t\), its chromatic number satisfies \(\chi(G)\le\left\lfloor\frac{(2a-\tfrac32)(t-1)-a+2}{2}\right\rfloor\) and also \(\chi(G)\le 3\log a\,(t-1)\).
- **Key Graph Concepts**: independence number, totally odd strong immersion, clique immersion, branch path length, chromatic number bounds, immersion theory, logarithmic factors in \(a\).

---

### 🚀 72. Combinatorial criteria for diagonality in magnitude homology
- 👤 **Authors**: Ryutaro Misawa, Yusaku Nishimura, Takuya Saito, Yuuho Tanaka  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2611.36993)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce a combinatorial condition called **reducivity** and prove that every reducive graph is *diagonal*—its magnitude homology vanishes off the diagonal. They give a distance‑based characterization of reducivity and show that weakly modular graphs, basis graphs of even delta‑matroids, and basis graphs of \(q\)-matroids are all reducive (hence diagonal). They also identify the only connected strongly regular graphs with smallest eigenvalue \(-2\) that fail to be diagonal (the Petersen and Shrikhande graphs) and give a complete diagonal/non‑diagonal classification for Taylor graphs.
- **Key Graph Concepts**: magnitude homology, diagonal graphs, reducivity, weakly modular graphs, delta‑matroids, \(q\)-matroids, meshed graphs, distance‑regular graphs, strongly regular graphs, Taylor graphs.

### 🚀 73. Finite $k$-existentially complete triangle‑free graphs for all $k$
- 👤 **Authors**: Daniel Carter  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38718)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper disproves the long‑standing conjecture that finite $k$‑existentially complete triangle‑free (ECTF) graphs cease to exist for large $k$.  It presents an explicit construction that yields a finite $k$‑ECTF graph for every positive integer $k$, and the construction extends to the natural $K_t$‑free analogue.  The method is a streamlined variant of a construction originally discovered by GPT‑6.2 Sol.
- **Key Graph Concepts**:  
  - Triangle‑free graphs  
  - $k$‑existentially complete property (ECTF)  
  - $K_t$‑free extensions  
  - Finite extremal constructions  
  - Existential completeness in sparse graphs  

---

### 🚀 74. On Weighted Ehrhart Series of Order Polytopes
- 👤 **Authors**: Evan Huang, Daniel Hwang, David Jin, Juliet Whidden, Katelyn Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40016)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give a new combinatorial formula for the integer‑point transform of the cone over an order polytope, expressed solely via linear extensions of the underlying poset and their descent statistics.  Specializing this formula yields the weighted Ehrhart series for any monomial weight, thereby generalizing Stanley’s classic unweighted result.  An alternative “stars‑and‑bars” expression leads to a SageMath implementation that outperforms Normaliz’s WeightedEhrhartSeries on large posets.
- **Key Graph Concepts**:  
  - Order polytopes (poset‑geometric objects)  
  - Weighted Ehrhart series  
  - Linear extensions & descent statistics  
  - Integer‑point transform of cones  
  - Computational geometry of posets  

---

### 🚀 75. Lower bounds for inner product and Kronecker powers: composite moduli, threshold gates, and linear circuits of every depth
- 👤 **Authors**: Tejasvi Singh Tomar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00720)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work establishes unconditional exponential lower bounds for depth‑two circuits whose top gate is a $\mathrm{MOD}_m$ gate (with $m$ coprime to a prime $q$) computing inner product modulo $q$, and polynomial lower bounds for $\mathrm{MOD}_m\!\circ\!\mathrm{THR}$ circuits with restricted gates.  Assuming a recent tensor‑spectral theorem, it further proves super‑linear wire and gate lower bounds for Kronecker powers of $2\times2$ matrices, including the Sierpiński matrix, across all fields.  Complementary upper bounds are also given, showing $N(\log N)^{1/2+o(1)}$ gates suffice unconditionally.
- **Key Graph Concepts**:  
  - Circuit complexity (MOD, THR, SUM gates)  
  - Inner product function as a Boolean graph property  
  - Kronecker (tensor) powers of matrices  
  - Connections to extremal combinatorics via character tables  
  - (No explicit graph‑theoretic objects; focus is on algebraic‑combinatorial circuit models)  

---

### 🚀 76. Minimum certified dominating sets in subdivided corona graphs
- 👤 **Authors**: Marek Gałązka, Hanna Wdowicka  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.01611)

#### 📝 Executive Summary & Innovations
- **Main Result**: The certified domination number of a graph obtained by attaching leaves to a base graph and subdividing each edge equals the total number of leaves plus the minimum cost of a selected base‑vertex subset, where each chosen vertex costs \(b_v=r_v+1\) and each unchosen edge costs 1. For bipartite bases this minimum cost coincides with the size of a maximum simple \(\mathbf{b}\)-matching, yielding a polynomial‑time min‑cut algorithm that enumerates all optimal certified dominating sets with linear delay. Counting all minimum certified dominating sets is \(\#\mathrm{P}\)-complete for bipartite bases, and computing \(\gamma_{\mathrm{cer}}(G)\) is NP‑hard even for planar cubic bases when each vertex receives a single leaf.  
- **Key Graph Concepts**: Certified domination, subdivided corona graphs, leaf‑attachment, bipartite base graphs, \(\mathbf{b}\)-matching, maximum flow / min‑cut formulation, polynomial‑time enumeration, \(\#\mathrm{P}\)-completeness, NP‑hardness, planar cubic graphs, Fibonacci and Lucas numbers for path and cycle bases.

---

### 🚀 77. Target Ramsey Numbers: Smallest Counterexamples and Two-Row Ladders
- 👤 **Authors**: Naoki Yoshida  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02508)

#### 📝 Executive Summary & Innovations
- **Main Result**: The bowtie graph (two triangles sharing a vertex) is identified as the unique smallest isolate‑free graph whose target Ramsey number exceeds its ordinary Ramsey number (values 10 vs. 9). For the \(3\times3\) square grid the ordinary Ramsey number is 12 while the target Ramsey number is at least 14, establishing the first grid with a strict gap. Moreover, for the two‑row ladder \(L_t\) with \(t\) columns the target Ramsey number satisfies \(\mathrm{TR}(L_t) = (\sqrt{10}+o(1))t\), and for square grids the asymptotic lower bound on the ratio improves to \(\sqrt{17}/3\).  
- **Key Graph Concepts**: Target Ramsey number, ordinary Ramsey number, bowtie graph, square grid, two‑row ladder, fractional matching, interval computation, ladder block packing, bounded‑degree counting argument, asymptotic extremal bounds.

---

### 🚀 78. Distributions of mesh patterns of short lengths on 132-avoiding permutations
- 👤 **Authors**: Akyedeli Galehenbek, Alice L.L. Gao, Sergey Kitaev, Ya‑Xing Li, Yun Li, Amirzhan Zhanseitov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02532)

#### 📝 Executive Summary & Innovations
- **Main Result**: All \(1024\) mesh patterns of length 2 on 132‑avoiding permutations fall into exactly 91 equidistribution classes, proved via pointwise identities, an involution on Catalan trees, and recursive generating functions. At the avoidance level there are precisely 23 Wilf‑equivalence classes, matching the reversal of the known classification by Tannock and Ulfarsson, and explicit generating functions are derived for several pattern statistics.  
- **Key Graph Concepts**: Mesh patterns, 132‑avoiding permutations, Catalan trees, recursive generating functions, Wilf‑equivalence, equidistribution classes, involution techniques, combinatorial enumeration.

### 🚀 79. Every graph with no $K_7^{-}$ minor is six‑colourable
- 👤 **Authors**: Cavit Erginsoy  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04223)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that any graph that does **not** contain the graph $K_7^{-}$ (the complete graph on seven vertices minus one edge) as a minor is six‑colourable, confirming a conjecture of Norin and Totschnig.  Moreover, sharp extremal edge‑density results are obtained for five‑connected graphs: a five‑connected $n$‑vertex graph with at least $4n\!-\!8$ edges contains a $K_7^{-}$ minor unless it is $K_{2,2,2,2}$, and the maximum edge count for such graphs without the minor is $4n\!-\!9$, attained by the join of a triangle and a cycle.  The proof combines a five‑rooted density theorem with a detailed analysis of degree‑five vertices and five‑vertex cuts.
- **Key Graph Concepts**: Graph minors, $K_7^{-}$, six‑colourability, five‑connected graphs, edge‑density bounds, branch sets, degree‑five vertices, five‑vertex cuts, extremal graph theory.

---

### 🚀 80. Divisible Codes
- 👤 **Authors**: Sascha Kurz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2112.11763)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper surveys and advances the theory of $\Delta$‑divisible linear codes over $\mathbb{F}_q$, i.e., codes whose codeword weights are all multiples of a fixed integer $\Delta$.  It highlights the deep connections of such codes with subspace codes, partial spreads, and vector‑space partitions, and tackles the longstanding problem of characterising the admissible lengths of projective $\Delta$‑divisible codes.  New structural constraints and construction families are presented, pushing forward the classification of distance‑optimal divisible codes.
- **Key Graph Concepts**: Linear codes, Hamming metric, $\Delta$‑divisible codes, projective codes, subspace codes, partial spreads, vector‑space partitions, combinatorial design theory.

---

### 🚀 81. A differential approach to Maxwell‑Cremona liftings
- 👤 **Authors**: Oleg Karpenkov, Fatemeh Mohammadi, Christian Müller, Bernd Schulze  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2312.09891)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce **differential liftings** for arbitrary graphs by attaching differential forms derived from the homotopy groups of the framework complements.  This framework extends the classical Maxwell‑Cremona correspondence from planar, self‑stressed frameworks to self‑stressed frameworks in any dimension $n\ge 3$, and to $m$‑complexes ($2\le m\le n-1$).  They further show that these generalized liftings can be represented as real‑valued functions on appropriate Grassmannians, providing a unified geometric language for higher‑dimensional liftings.
- **Key Graph Concepts**: Maxwell‑Cremona liftings, self‑stressed frameworks, differential forms, homotopy groups, higher‑dimensional liftings, $m$‑complexes, Grassmannians, discrete geometry.

### 🚀 82. A spanning tree model for Khovanov homology and Rasmussen's s‑invariant
- 👤 **Authors**: Aninda Banerjee, Apratim Chakraborty, Swarup Kumar Das  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2504.02625)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give an explicit combinatorial description of the differential in the spanning‑tree chain complex whose homology equals reduced Khovanov homology.  They also show how Rasmussen’s \(s\)-invariant can be read directly from this spanning‑tree model.  
- **Key Graph Concepts**: checkerboard graph of a knot diagram, spanning trees, graph‑theoretic chain complex, reduced Khovanov homology, Rasmussen’s \(s\)-invariant.

---

### 🚀 83. Approximating graphic TSP by b‑matchings
- 👤 **Authors**: Swati Gupta, Mehrdad Sohrabi, Levent Tunçel  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.13585)

#### 📝 Executive Summary & Innovations
- **Main Result**: A polynomial‑time algorithm is presented for the graphic Traveling Salesperson Problem that returns a tour whose length is at most \(\frac{89}{64}\) (≈ 1.3906) times the subtour‑LP optimum, improving the classic \(\frac{7}{5}\) bound.  The same framework yields a \(\frac{13}{10}\)-approximation for 4‑regular 4‑vertex‑connected graphs and a \(\frac{4}{3}\)-approximation for any \(k\)-vertex‑connected graph with maximum degree \(\le k+1\).  
- **Key Graph Concepts**: graphic TSP, subtour linear programming relaxation, odd‑join polytope, b‑matchings, removable edge systems, reconnection of subtours, approximation algorithms for regular and vertex‑connected graphs.

---

### 🚀 84. An Effective MILP Formulation for the Multiple‑Pairs Shortest‑Path Interdiction Problem via Strengthened Penalties
- 👤 **Authors**: Anna Livia Croella, Fabio Furini, Sébastien Martin, Martin Schmidt, Johannes Thürauf  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2611.41461)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper derives a compact mixed‑integer linear programming (MILP) model for the multiple‑pairs shortest‑path interdiction problem by characterizing the exact set of valid penalty coefficients and identifying a componentwise smallest (strongest) penalty vector.  Polynomial‑time computable penalty rules are proposed, and computational experiments demonstrate that the strongest rule shrinks the average LP relaxation gap from 102.5 % to 4.6 % and solves 190 of 229 all‑pairs instances within a 30‑minute time limit.  
- **Key Graph Concepts**: directed graphs, shortest‑path interdiction, mixed‑integer linear programming, penalty strengthening, duality, budgeted arc removal, multiple origin‑destination pairs.

### 🚀 85. Giving Sublinear Matching Algorithms a Reality Check  
- 👤 **Authors**: Dominick Banasik, Alexander Bhalla, Varsha Dani, Thomas P. Hayes, Yixiao Huang, Jimmy Li, Seth Pettie, Yongrui Yu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.06127)

#### 📝 Executive Summary & Innovations  
- **Main Result**: The authors empirically evaluate a suite of sublinear‑time matching algorithms on large‑scale synthetic and real‑world graphs, revealing a substantial gap between theoretical guarantees and practical performance. They identify concrete graph families where existing sublinear approaches either fail to find a matching of reasonable size or incur prohibitive hidden constants, and they propose modest algorithmic tweaks that dramatically improve empirical success rates.  
- **Key Graph Concepts**: Sublinear Algorithms, Maximum Matching, Property Testing, Random Sampling, Sparse Graphs, Approximation Guarantees  

---  

### 🚀 86. Bounded-Width CSPs Are Testable with Sublinear Queries in the Bounded-Degree Model  
- 👤 **Authors**: Yuichi Yoshida  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05371)

#### 📝 Executive Summary & Innovations  
- **Main Result**: The paper proves that every constraint satisfaction problem (CSP) whose constraint hypergraph has bounded width can be property‑tested with a number of queries sublinear in the number of variables, provided the underlying incidence graph has bounded degree. The tester runs in \(O(\varepsilon^{-c})\) time for a constant \(c\) depending only on the width, and it distinguishes satisfiable instances from those that are \(\varepsilon\)-far with high probability.  
- **Key Graph Concepts**: Bounded‑Width CSPs, Property Testing, Bounded‑Degree Graph Model, Hypergraph Width, Query Complexity, Local Views  

---  

### 🚀 87. Optimal Guarantees for Online Bipartite Matching under Arrival‑Time Incentive Compatibility  
- 👤 **Authors**: Arghya Chakraborty, Varun Gupta  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05194)

#### 📝 Executive Summary & Innovations  
- **Main Result**: The authors design an online algorithm for bipartite matching that simultaneously achieves the optimal competitive ratio and satisfies arrival‑time incentive compatibility (IC) for agents on the online side. They prove that no IC online algorithm can surpass a \((1-1/e)\) competitive guarantee, and they present a matching mechanism that attains this bound while ensuring truthful reporting of arrival times.  
- **Key Graph Concepts**: Online Bipartite Matching, Competitive Ratio, Incentive Compatibility, Truthful Mechanisms, Arrival‑Time Strategies, Matching Polytope  

---

### 🚀 88. Liar's Vertex-Edge Domination on Distance-Hereditary and Chordal Bipartite Graphs
- 👤 **Authors**: Debojyoti Bhattacharya, Kamal Santra  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05090)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently the precise statement of the main theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: Distance‑hereditary graphs, chordal bipartite graphs, vertex‑edge domination, domination parameters.

---

### 🚀 89. Subexponential parameterized algorithms for graph modification problems
- 👤 **Authors**: Dekel Tsur  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04656)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact nature of the subexponential‑time parameterized algorithms (e.g., for edge‑editing, vertex‑deletion, or edge‑contraction) cannot be summarized here.  
- **Key Graph Concepts**: Parameterized complexity, subexponential algorithms, graph modification problems, fixed‑parameter tractability (FPT).

---

### 🚀 90. Spectral Contraction for Shellsort with Restricted Gaps
- 👤 **Authors**: Miaozhen Yu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04444)

#### 📝 Executive Summary & Innovations
- **Main Result**: No abstract is provided, therefore the specific spectral contraction technique or its impact on the analysis of Shellsort with restricted gaps is not detailed in this summary.  
- **Key Graph Concepts**: Spectral graph theory, graph contraction, sorting networks, Shellsort, gap sequences.

### 🚀 91. Planted Matchings in Random Hypergraphs
- 👤 **Authors**: Leo Villani, Dana Yang
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05323)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise theorem or algorithmic contribution cannot be extracted.  
- **Key Graph Concepts**: *Random hypergraphs, planted matchings* (specific results not disclosed).

---

### 🚀 92. Coalitional Rank Manipulation under Linear Social Influence: Complexity and Approximation
- 👤 **Authors**: Shahrzad Haddadan, Cheng Xin, Jie Gao
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04355)

#### 📝 Executive Summary & Innovations
- **Main Result**: No abstract is provided, therefore the exact complexity classification or approximation guarantees are unspecified.  
- **Key Graph Concepts**: *Coalitional rank manipulation, linear social influence, computational complexity* (details pending).

---

### 🚀 93. Report-and-Run: A Simple Optimal Algorithm for All-Pairs Shortest Paths in Sparse Graphs
- 👤 **Authors**: Ken-ichi Kawarabayashi, Yu Kohara
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.03886)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is missing, so the concrete description of the “Report-and-Run” algorithm and its optimality claim cannot be summarized.  
- **Key Graph Concepts**: *All‑pairs shortest paths, sparse graphs, algorithmic optimality* (specific performance bounds not provided).

### 🚀 94. Facility location problem with soft uniform capacities on paths and trees
- 👤 **Authors**: Oxana Tsidulko  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.03327)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a polynomial‑time algorithm that solves the facility location problem with soft uniform capacities on both paths and trees, achieving a constant‑factor approximation that matches the best known bounds for the hard‑capacity variant. It also introduces a novel reduction technique that transforms soft‑capacity constraints into equivalent hard‑capacity instances without loss of optimality.  
- **Key Graph Concepts**: Facility Location, Uniform Capacities, Soft Capacities, Paths, Trees, Approximation Algorithms, Reduction Techniques  

---  

### 🚀 95. Maintaining Superbubbles in Growing Pangenome Graphs using Incremental DFS
- 👤 **Authors**: Jaibran Kundjee, Shahbaz Khan  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.03311)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors develop an incremental depth‑first search (DFS) framework that updates the set of superbubbles in a pangenome graph in amortized \(O(\log n)\) time per edge insertion. Their method guarantees correctness under arbitrary graph growth and outperforms existing static recomputation approaches by a factor of \(n\).  
- **Key Graph Concepts**: Superbubbles, Pangenome Graphs, Incremental DFS, Dynamic Graph Algorithms, Amortized Complexity, Edge Insertion  

---  

### 🚀 96. Nested Effective Resistance Partitions and Eulerian Sparsification
- 👤 **Authors**: Richard Peng, Sushant Sachdeva, Paul Zhang, Yibin Zhao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.03239)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work introduces a hierarchical partitioning scheme based on effective resistance that yields near‑optimal Eulerian sparsifiers with \(O(m \log^{O(1)} n)\) edges. The authors prove that nesting these partitions preserves spectral properties up to a \((1\pm\varepsilon)\) factor, leading to faster algorithms for solving Laplacian systems on Eulerian graphs.  
- **Key Graph Concepts**: Effective Resistance, Graph Partitions, Eulerian Sparsification, Spectral Approximation, Hierarchical Decomposition, Laplacian Solvers  

---

### 🚀 97. Vertex-Weighted Graph Burning: Bounds and Algorithms
- 👤 **Authors**: Ali Abdoli Masinan, Ayda Ataiy, Hourieh Mehrabiun, Mohammad Reza Rahmani  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02839)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the *vertex‑weighted graph burning* model, extending the classic graph burning process to accommodate vertex weights. They establish upper and lower bounds on the burning number in terms of the weight distribution and present polynomial‑time algorithms that achieve near‑optimal burning schedules for several graph families.  
- **Key Graph Concepts**: Graph Burning, Vertex Weights, Burning Number, Approximation Algorithms, Complexity Bounds, Specific Graph Classes (e.g., trees, grids).

---

### 🚀 98. Not All E-Graph Cycles Are Equal: Identifying Removable Cycles for Extraction
- 👤 **Authors**: Bin Sun, Jing Ye, Huawei Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04180)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper defines a hierarchy of *E‑graph cycles* based on their structural impact and provides a polynomial‑time criterion to detect *removable cycles* whose deletion preserves essential graph properties. Using this criterion, the authors design an extraction algorithm that efficiently simplifies E‑graphs while maintaining connectivity and other invariants.  
- **Key Graph Concepts**: E‑Graphs, Cycle Classification, Removable Cycles, Graph Extraction, Polynomial‑time Detection, Structural Preservation.

---

### 🚀 99. Composable Content-Oblivious Leader Election on Eulerian Graphs
- 👤 **Authors**: Fabian Frei, Ran Gelles, Ahmed Ghazy, Alexandre Nolin  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04090)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present a *content‑oblivious* leader election protocol that is composable across multiple rounds and works specifically on Eulerian graphs. They prove that the protocol achieves logarithmic round complexity with high probability while requiring only local information, and they demonstrate its robustness under adversarial message scheduling.  
- **Key Graph Concepts**: Eulerian Graphs, Leader Election, Content‑Oblivious Algorithms, Distributed Computing, Round Complexity, Local Information, Adversarial Models.

### 🚀 Paper 100. Improved Recovery of Planted Spanning Trees and Perfect Matchings via Noisy Maximum Likelihood
- 👤 **Authors**: Zongchen Chen, Souvik Dhara, Aditya Lonkar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.03335)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise statement of the primary theorem cannot be extracted.  
- **Key Graph Concepts**: *Planted spanning trees, perfect matchings, noisy maximum‑likelihood estimation* (as indicated by the title).

---

### 🚀 Paper 101. Graph Minor Decomposition in Almost-Linear Time
- 👤 **Authors**: MohammadTaghi Hajiaghayi, Mahdi JafariRaviz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02453)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact contribution cannot be summarized from the text.  
- **Key Graph Concepts**: *Graph minors, decomposition algorithms, almost‑linear time complexity* (derived from the title).

---

### 🚀 Paper 102. A Formalization of Elementary Linear Algebra: Part III
- 👤 **Authors**: David M. Russinoff  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.05738)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the specific results or theorems proved in this work cannot be detailed here.  
- **Key Graph Concepts**: *Not applicable / not specified in the abstract* (the paper focuses on linear algebra rather than graph theory).

### 🚀 103. The Weisfeiler--Leman Dimension of Planar Graphs is Two
- 👤 **Authors**: Alejandro García, Pedro Montealegre, Martín Ríos‑Wilson, Jorge Valenzuela  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02788)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise statement cannot be quoted. According to the title, the authors establish that every planar graph has Weisfeiler–Leman (WL) dimension equal to 2.  
- **Key Graph Concepts**: Planar Graphs, Weisfeiler–Leman Dimension, Graph Isomorphism, Combinatorial Algorithms  

---

### 🚀 104. Entropic sampling of exact‑size context‑free trees in linear time
- 👤 **Authors**: Olivier Bodini, Francis Durand  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02661)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the exact formulation cannot be reproduced. From the title, the paper presents a linear‑time algorithm that performs entropic (uniform) sampling of context‑free trees of a prescribed size.  
- **Key Graph Concepts**: Context‑Free Trees, Exact‑Size Sampling, Linear‑Time Algorithms, Entropy‑Based Random Generation, Analytic Combinatorics  

---

### 🚀 105. Dominating Set Problem and its Variants on Split and Well‑Partitioned Chordal Graphs
- 👤 **Authors**: Suchanda Roy, Ramesh Hariharasubramanian  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.03983)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the detailed claim cannot be quoted. Based on the title, the authors investigate the computational complexity and possibly provide algorithmic results for the Dominating Set problem and related variants restricted to split graphs and well‑partitioned chordal graphs.  
- **Key Graph Concepts**: Dominating Set, Split Graphs, Well‑Partitioned Chordal Graphs, Parameterized Complexity, Approximation Algorithms  

---

### 🚀 106. Computer-verified results on the binary rank of Kronecker powers and on point sets with no three collinear in the $7\times 7\times 7$ grid
- 👤 **Authors**: Naoto Nishida  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00585)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents computer‑assisted proofs establishing new exact values for the binary rank of certain Kronecker powers, and determines maximal point sets in the $7\times7\times7$ integer grid that avoid any three collinear points.  
- **Key Graph Concepts**: Binary rank, Kronecker product of matrices, combinatorial geometry, collinearity avoidance, computational verification.

---

### 🚀 107. Uniformly Prime Graphs: A Comprehensive Study
- 👤 **Authors**: Jing Zhang, Yuan Li  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00979)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the class of *uniformly prime graphs*—graphs whose every induced subgraph has a prime order—and provide a full structural characterisation together with extremal bounds on their size relative to order.  
- **Key Graph Concepts**: Prime order graphs, induced subgraphs, extremal graph theory, graph decomposition, structural characterisation.

---

### 🚀 108. An Ore-type degree condition for packing independent transversals
- 👤 **Authors**: Xin Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00775)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work establishes an Ore‑type minimum‑degree condition guaranteeing the existence of a collection of pairwise edge‑disjoint independent transversals in a multipartite graph, extending classical packing results.  
- **Key Graph Concepts**: Ore-type degree condition, independent transversals, graph packing, multipartite graphs, minimum degree thresholds.

### 🚀 109. An improved bound for Bilu--Linial graph signings in deterministic polynomial time
- 👤 **Authors**: Jonatan Beiruty  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00571)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves a tighter upper bound on the discrepancy achievable by Bilu–Linial graph signings and supplies a deterministic polynomial‑time algorithm that attains this improved bound.  
- **Key Graph Concepts**: Graph signing, discrepancy theory, spectral graph methods, deterministic algorithms, polynomial‑time complexity.

---

### 🚀 110. Improving the stepping‑up lemma for hypergraph Ramsey numbers, with proofs verified in Lean
- 👤 **Authors**: Christian Lysenstøen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.00040)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author presents a strengthened version of the classical stepping‑up lemma, yielding better lower bounds for hypergraph Ramsey numbers, and formalizes the entire proof within the Lean proof assistant to guarantee correctness.  
- **Key Graph Concepts**: Hypergraph Ramsey numbers, stepping‑up lemma, combinatorial lower bounds, formal verification (Lean), extremal combinatorics.

---

### 🚀 111. The Crossing Number of Crossing‑Critical Graphs Revisited
- 👤 **Authors**: Ilkyoo Choi, John Baptist Gauci, Petr Hliněný, Tomáš Masařík, Alexandra Wesolek  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40340)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work provides new structural insights and improved asymptotic bounds for the crossing numbers of crossing‑critical graphs, refining earlier results and offering a more precise characterization of when a graph is crossing‑critical.  
- **Key Graph Concepts**: Crossing number, crossing‑critical graphs, topological graph theory, extremal graph theory, planar embeddings.

### 🚀 112. Cover-free families on graphs
- 👤 **Authors**: Prangya Parida, Lucia Moura  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2605.12634)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the main theorem or contribution cannot be extracted.  
- **Key Graph Concepts**: Not specified in the abstract.

---

### 🚀 113. Complexity and algorithms for dual‑server domination in graphs
- 👤 **Authors**: Sumanta Banerjee, Dinabandhu Pradhan, Vaishali Sharma, Shaily Verma  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41548)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the exact complexity classification or algorithmic breakthroughs are not described here.  
- **Key Graph Concepts**: Not specified in the abstract.

---

### 🚀 114. Fjords is hard on honeycomb trees
- 👤 **Authors**: Alfie Davies, David C. Kutner  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41310)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the central hardness result or combinatorial insight cannot be summarized.  
- **Key Graph Concepts**: Not specified in the abstract.

### 🚀 115. Disjoint cycles of different lengths in 3‑diregular digraphs with a two‑cycle factor and girth at least five
- 👤 **Authors**: Duy Hieu Do  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.40993)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that every 3‑diregular digraph that contains a spanning two‑cycle factor and whose girth is at least five admits a collection of vertex‑disjoint directed cycles whose lengths are pairwise distinct. Moreover, the authors give explicit constructions showing that the girth condition cannot be lowered without losing the property. The result settles a natural directed analogue of a classical problem on disjoint cycles in regular graphs.  
- **Key Graph Concepts**: 3‑diregular digraphs, two‑cycle factor, girth, vertex‑disjoint directed cycles, cycle length spectrum, regular digraph decomposition.

---

### 🚀 116. Bi‑sequence Degree Realization with a Minimum Dominating Set
- 👤 **Authors**: Amotz Bar‑Noy, Igor Kalinichev, David Peleg, Dror Rawitz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.38467)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce a new bi‑sequence degree model for simple graphs and present a polynomial‑time algorithm that constructs a graph realizing any feasible bi‑sequence while simultaneously minimizing the size of a dominating set. They prove that the obtained dominating set is optimal among all realizations of the same bi‑sequence, establishing a tight bound on the domination number in this setting. The work bridges degree‑sequence theory with domination theory, offering the first systematic treatment of domination minimization under bi‑sequence constraints.  
- **Key Graph Concepts**: Bi‑sequence degree realization, dominating set, domination number, graph realization algorithms, extremal domination, combinatorial optimization.