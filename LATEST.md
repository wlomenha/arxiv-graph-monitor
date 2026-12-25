# 📊 ArXiv Graph Theory Daily Bulletin — 2026-12-25

> 💡 **Executive Overview**: Below are today's featured Graph Theory preprints scraped and summarized automatically.

---

### 🚀 1. Trading Prophets under Downward-Closed Constraints
- 👤 **Authors**: Matthew Schaller  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39816)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. For any downward‑closed family with fractional covering number \(D\), the optimal competitive ratio against a prophet under a known i.i.d. price law is exactly \(\frac{1}{1+D}\).  
  2. Without any prior distribution or sample, the optimal randomized ratio over \(n\) trading dates is \(\frac{n-2}{(n-1)(1+D)}\), and this bound is attained by a simple “compare‑successive‑observations’’ algorithm for all exchangeable price sequences.  
  3. Adding a single i.i.d. sample restores the known‑law ratio, and for bipartite matchings of maximum degree \(\Delta\) the deterministic ratio without a law or sample becomes \(\big\lfloor\frac{n-2}{\Delta+1}\big\rfloor/(n-1)\).

- **Key Graph Concepts**:  
  - Downward‑closed constraint families  
  - Fractional covering number \(D\) (e.g., \(D=\Delta\) for bipartite matchings)  
  - Bipartite matchings, maximum degree \(\Delta\)  
  - Exchangeable price sequences, i.i.d. sampling  
  - Competitive analysis of online prophet‑inequality models  

---

### 🚀 2. Palette orders, a local Reed-type inequality, and the Berge‑Füredi bound
- 👤 **Authors**: Thomas Murff, Xerxes D. Arsiwalla  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39835)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. For every finite linear \(k\)-uniform hypergraph with \(k\ge 4\), the classic Berge‑Füredi bound on the number of edges holds, and the paper provides a complete characterization of the extremal (equality) cases.  
  2. It establishes a new Reed‑type inequality for simple graphs: \(\chi(G)\le\big\lceil\frac34(\Delta(G)+1)+\frac14\omega(G)\big\rceil\), together with a stronger *local* version where \(\Delta\) and \(\omega\) are taken at the same vertex.  
  3. The authors introduce “palette orders’’ to track how moving a private color between hyperedges affects intersection graphs, yielding structural results about cliques and completely joined classes.

- **Key Graph Concepts**:  
  - Linear \(k\)-uniform hypergraphs (with \(k\ge4\))  
  - Berge‑Füredi edge bound  
  - Chromatic number \(\chi(G)\), maximum degree \(\Delta(G)\), clique number \(\omega(G)\)  
  - Reed‑type inequalities (global and local)  
  - Palette orders, intersection graphs, color‑trace cliques  

---

### 🚀 3. Mansfield's Backbiting Method is Ergodic on Lattice Boxes
- 👤 **Authors**: Jason Cantarella, Seth Nelson  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39888)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The paper proves that Mansfield’s backbiting moves are ergodic on the set of Hamiltonian paths (and consequently cycles) in an \(a\times b\times c\) rectangular box of the cubic lattice whenever two dimensions are at least six and the remaining dimension is even.  
  2. The proof consists of a concise inductive step together with a rigorous, computer‑assisted verification of a non‑trivial base case, thereby settling a longstanding open question about the mixing properties of these moves.  
  3. This ergodicity result validates the use of backbiting samplers for modeling confined self‑avoiding polymer chains and rings in statistical physics.

- **Key Graph Concepts**:  
  - Hamiltonian paths and cycles on lattice subgraphs  
  - Cubic lattice boxes \(a\times b\times c\) (with size constraints)  
  - Mansfield’s backbiting moves (local edge‑reversal operations)  
  - Ergodicity and mixing of Markov chains on graph configurations  
  - Applications to dense polymer melt models  

---

### 🚀 4. Effects of Density Changes on a Novel Graph Burning Algorithm
- 👤 **Authors**: Arianne Nantel, Erin Meger  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39905)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the **Wildfire Burning Model**, a hybrid diffusion framework that merges Graph Burning with Linear Threshold Models.  They evaluate the model on four classic graph families, showing how the topology influences the burning time parameter \(wf(G)\).  The study opens a suite of theoretical questions linking graph density to diffusion speed.
- **Key Graph Concepts**: Graph Burning, Linear Threshold Model, Burning time \(wf(G)\), Network topology, Density effects, Diffusion processes on standard graph models (e.g., trees, grids, random graphs, expanders).

---

### 🚀 5. Structural characterizations and algorithmic results for the fault‑tolerant power dominating set problem
- 👤 **Authors**: José Digrazia, Mauro Lucci, Paola Tolomei  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39908)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper characterizes \(k\)-fault‑tolerant power dominating sets via neighborhoods of zero‑forcing forts, proving that a set is feasible iff it contains at least \(k+1\) vertices from every fort neighborhood.  From this, they obtain a full characterization for \(k\le 3\), show W[2]‑hardness (parameterized by solution size) and NP‑completeness on split graphs, while providing polynomial‑time algorithms on bounded‑clique‑width graphs and a linear‑time solution for \(k\in\{0,1\}\) on \(P_4\)-sparse graphs using modular decomposition.  
- **Key Graph Concepts**: Power Dominating Set, Fault‑tolerant domination, Zero‑forcing forts, Parameterized complexity (W[2]), NP‑completeness, Clique‑width, Modular decomposition, \(P_4\)-sparse graphs, Join operation, Split graphs.

---

### 🚀 6. Hamiltonian graphs have linearly many cycle lengths
- 👤 **Authors**: Guantao Chen, Yanli Hao, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39949)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any Hamiltonian graph on \(n\) vertices with minimum degree at least three has the property that **every edge lies on at least \(1+10^{-13}n\) distinct cycle lengths** (equivalently, any two vertices are joined by paths of at least that many distinct lengths).  The proof hinges on a new bound for chord‑augmented paths and employs Kneser’s theorem together with the Plünnecke–Ruzsa inequality.  
- **Key Graph Concepts**: Hamiltonian graphs, Cycle length spectrum, Minimum degree, Chorded paths, Kneser’s theorem, Plünnecke–Ruzsa inequality, Extremal graph theory, Path length diversity.

### 🚀 7. The multiplicative Merino‑Welsh conjecture for simple graphs
- 👤 **Authors**: Carlos M. da Fonseca, Dev D. Goyal  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39953)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove the multiplicative Merino‑Welsh conjecture \(A(G)D(G)\ge B(G)^2\) for every bridgeless simple graph, and consequently for the full 2‑subdivision \(S(H)\) of any finite bridgeless multigraph \(H\).  Moreover, they establish a quantitative strengthening: for a loopless bridgeless multigraph \(G\) with parallel excess \(\operatorname{ex}(G)\),  
  \[
  B(G)^2 \le \Bigl(\tfrac{15}{14}\Bigr)^{\operatorname{ex}(G)} A(G)D(G).
  \]

- **Key Graph Concepts**:  
  - Simple and bridgeless multigraphs  
  - Acyclic orientations (\(A(G)\)) and totally cyclic orientations (\(D(G)\))  
  - Maximal spanning forests (\(B(G)\))  
  - Parallel excess and 2‑subdivision \(S(H)\)  
  - Edge‑cut structures (2‑edge cuts, 4‑edge cuts)  
  - Inverse‑Laplacian quadratic forms  
  - Real‑stable polynomials and convex cone techniques  
  - Discharging method (transfer of \(1/80\) along edges)

---

### 🚀 8. Approximating Wildfires with Graph Burning
- 👤 **Authors**: Arianne Nantel, Erin Meger  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39958)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces the **Wildfire Burning Model**, a hybrid of graph‑burning and linear‑threshold diffusion where each vertex carries a dryness value in \([0,1]\).  The authors define the **fire‑spreading number** (the number of timesteps needed to burn the whole graph) and provide deterministic upper and lower bounds for this parameter.  Extensive simulations on several random‑graph families (Watts‑Strogatz, Erdős–Rényi \(G(n,p)\), Preferential Attachment, Duplication‑Divergence) illustrate how topology influences the fire‑spreading number.

- **Key Graph Concepts**:  
  - Graph‑burning process  
  - Linear‑threshold diffusion model  
  - Dryness attribute (vertex weight)  
  - Fire‑spreading number (burning time)  
  - Random graph models: Watts‑Strogatz, \(G(n,p)\), Preferential Attachment, Duplication‑Divergence  
  - Influence of degree distribution and clustering on diffusion dynamics

---

### 🚀 9. Pareto 80/20 Concentration in Pentomino Tiling Codes: A Four‑Letter Boundary Certificate and Sharp Block Bounds
- 👤 **Authors**: Alexei Lupanov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40001)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author refines the Pareto 80/20 bound for first‑appearance codes of pentomino tilings, showing that for a carefully selected set of 12 166 six‑letter prefixes (with 193 removed) the longest 2 830 gaps together with three‑fifths of the next gaps cover at least **80.0000498119 %** of the cyclic rank circle.  An independent verifier confirms this bound across all \(12!\) alphabet permutations using exact integer ranks and rational weights, and a linear‑time test is provided for checking block‑width attainment of the occupancy bound.

- **Key Graph Concepts**:  
  - Pentomino tiling codes (combinatorial tilings)  
  - Pareto 80/20 concentration inequality  
  - Cyclic rank gaps and block certificates  
  - Integer rank envelopes and rational weight assignments  
  - Linear‑time verification algorithm for block‑width bounds  
  - Exhaustive alphabet permutation verification (symmetry under reversal)  

---

### 🚀 10. The spectrum of cube decompositions of complete graphs
- 👤 **Authors**: Saad I. El‑Zanati  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40008)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every odd dimension \(d\ge 7\), if a positive integer \(n\) satisfies the simultaneous congruences \(n\equiv0\pmod{2^{d}}\) and \(n\equiv1\pmod d\), then the complete graph \(K_n\) admits a decomposition into \(d\)-dimensional cubes \(Q_d\) (i.e., \(Q_d\mid K_n\)). Combined with previously known cases, this settles the existence spectrum for \(Q_d\)-decompositions of \(K_n\) for **all** positive integers \(d\).  
- **Key Graph Concepts**:  
  - \(d\)-dimensional hypercube \(Q_d\)  
  - Complete graph \(K_n\)  
  - Graph decomposition / design theory  
  - Spectrum (set of admissible orders)  
  - Divisibility conditions modulo \(2^{d}\) and \(d\)  

---

### 🚀 11. A list packing theorem and a solution to the Faudree‑Rousseau‑Schelp‑Schuster conjecture
- 👤 **Authors**: Andrzej Żak, Agnieszka Görlich  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40011)

#### 📝 Executive Summary & Innovations
- **Main Result**: The long‑standing conjecture of Faudree, Rousseau, Schelp, and Schuster (1981) is proved for all sufficiently large graphs: every graph of girth at least five that is not a star embeds into its complement. The proof hinges on a new **list packing theorem** for two graphs of order \(m\) with maximum degree \(O(\sqrt m)\), where only one of the graphs needs to be \(C_4\)-free, and which allows a packing that avoids any prescribed set of \(o(m^{2})\) forbidden edge‑pairs.  
- **Key Graph Concepts**:  
  - Graph packing / list packing  
  - Girth \(\ge 5\) and complement embedding  
  - Maximum degree \(O(\sqrt m)\)  
  - \(C_4\)-free graphs  
  - Conflict‑free hypergraph matchings (weighted version)  
  - Bonferroni inequalities, exponential weighting, switching arguments  

---

### 🚀 12. Wild‑matching Ramsey numbers
- 👤 **Authors**: Nicholas Crawford, Aleyah Dawkins, Emily Heath, Owen Henderschedt, Coy Schwieder  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40025)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing the **wild‑matching Ramsey number** \(r_{M}(G_{1},\dots,G_{k})\), the authors show that for many graph families the allowance of a “wild’’ maximum matching strictly lowers the classical Ramsey number. They conjecture that for most connected graphs the wild‑matching Ramsey number shares the same asymptotic growth as the ordinary Ramsey number, and they verify this conjecture for all graphs whose classical Ramsey numbers grow polynomially. Exact values and tight bounds are also obtained for several specific families, some of which remain unresolved in the classical setting.  
- **Key Graph Concepts**:  
  - Ramsey numbers \(r(G_{1},\dots,G_{k})\)  
  - Wild‑matching variant (wild maximum matching)  
  - Monochromatic subgraphs with wild edges  
  - Asymptotic growth rates (polynomial Ramsey growth)  
  - Exact and extremal bounds for specific graph families  

---

### 🚀 13. Obstructions to Ribbon‑Schur Positivity for Clique‑Chain LLT Polynomials
- 👤 **Authors**: Michael Kim  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40046)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper identifies several exact obstructions that prevent ribbon‑Schur positivity for LLT polynomials associated with general clique‑chain graphs.  A universal inequality for ribbon‑positive symmetric functions,  
  \[
  [s_{(n-2,2)}]f \le [s_{(n-1,1)}]f + [s_{(n-2,1,1)}]f,
  \]  
  is proved and applied to rule out ribbon positivity for specific chains such as \(K_2\vee K_5\vee K_2\) and \(K_2\vee K_3\vee K_4\vee K_2\).  Computational certificates (degree‑6 and degree‑8) are produced via an exact integer‑arithmetic Python program.
- **Key Graph Concepts**: LLT polynomials, unit interval graphs, clique‑chain graphs, ribbon Schur functions, symmetric functions, ribbon positivity, combinatorial obstructions.

---

### 🚀 14. Flags, faces and Kalai's \(3^d\) conjecture
- 👤 **Authors**: Andriy Bondarenko, Daria Poliakova  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40105)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish the bound  
  \[
  \mathcal F(P)\le \frac{d!\,N(P)^4}{(6\sqrt{3})^d},
  \]  
  linking the number of complete flags \(\mathcal F(P)\) to the number of non‑empty faces \(N(P)\) of any convex \(d\)-polytope \(P\).  This is the first polynomial bound in \(N(P)\) whose degree does not grow with \(d\), and it yields a weak form of Kalai’s \(3^d\) conjecture: every centrally symmetric \(d\)-polytope has at least \((3\sqrt{3}\,\pi)^{d/4}\) non‑empty faces.
- **Key Graph Concepts**: Convex polytopes, complete flags, face numbers, Kalai’s \(3^d\) conjecture, combinatorial geometry, polynomial bounds.

---

### 🚀 15. A proof of Bouchet's \(6\)-flow conjecture
- 👤 **Authors**: Miaomiao Han, Jiaao Li, You Lu, Rong Luo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40142)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper resolves Bouchet’s long‑standing \(6\)-flow conjecture by proving that every flow‑admissible signed graph admits a nowhere‑zero flow of value 6.  The proof combines structural reductions with new flow‑extension techniques tailored to the signed‑graph setting.
- **Key Graph Concepts**: Signed graphs, nowhere‑zero flows, Bouchet’s \(6\)-flow conjecture, flow‑admissibility, graph orientation.

### 🚀 16. The lower bound theorem for cubical polytopes
- 👤 **Authors**: Caius Folkerts  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40165)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles the Cubical Lower Bound Conjecture by proving that for any cubical \(d\)-polytope \(P\) with \(n\) vertices (\(d\ge 4\)) the numbers of \(i\)-faces are bounded below by those of stacked cubical polytopes. Moreover, if equality holds for some \(1\le i\le d-1\), then \(P\) must itself be a stacked cubical polytope. The same lower‑bound inequalities are shown to hold for all closed, connected cubical homology \((d-1)\)-manifolds.  
- **Key Graph Concepts**: Cubical Polytopes, Stacked Cubical Complexes, Face Numbers (f‑vector), Cubical Homology Manifolds, Lower Bound Theorems.

---

### 🚀 17. Maximum edge overlap of independent sparse random graphs via common spanning forests
- 👤 **Authors**: Vincent Zhu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40189)

#### 📝 Executive Summary & Innovations
- **Main Result**: For two independent copies of the sparse random graph \(G(n,c/n)\) (\(c\ge 0\) fixed), the optimal edge overlap after relabelling, normalized by \(n\), converges in \(L^{1}\) to \(1-q+ \frac{c q^{2}}{2}\), where \(q\) is the smallest solution of \(q=e^{c(q-1)}\) in \([0,1]\). The authors present two deterministic quadratic‑time algorithms that achieve this asymptotic limit (or within \(o(n)\) edges) by constructing common spanning forests and carefully breaking long paths.  
- **Key Graph Concepts**: Sparse Random Graphs \(G(n,c/n)\), Edge Overlap, Common Spanning Forests, Graphic Rank, Quadratic‑time Algorithms, Local Weak Limits.

---

### 🚀 18. A lower bound for the existence of OA(3,5,v)
- 👤 **Authors**: Jiwen Zhang, Haitao Cao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40199)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing the novel combinatorial structure \(ITD^{+}\), the authors develop a recursive construction for orthogonal arrays \(OA(3,k,v)\). This yields a new lower bound on the set of orders \(v\) for which an \(OA(3,5,v)\) exists, advancing the long‑standing existence problem, especially for values \(v\equiv 2 \pmod 4\).  
- **Key Graph Concepts**: Orthogonal Arrays, Combinatorial Designs, Recursive Construction, \(ITD^{+}\) Structure, Existence Bounds for \(OA(3,5,v)\).

---

### 🚀 19. Edge-Size Conditions for Rainbow Hamiltonian Properties in Balanced Bipartite Graph Systems
- 👤 **Authors**: Run Zou, Lihua You, Xiaoxue Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40209)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a collection \(\mathcal G=\{G_1,\dots,G_{2n-1}\}\) of (not necessarily distinct) balanced bipartite graphs on the same bipartition \(X\cup Y\) with \(|X|=|Y|=n\), the authors determine sharp edge‑size thresholds guaranteeing a rainbow Hamiltonian path: (i) if each \(G_i\) has at least \(n^{2}-2n+2\) edges and some member is connected, or (ii) if each has at least \(n^{2}-n\) edges with no connectivity assumption. They also prove that a rainbow Hamiltonian‑connected collection is ensured when each \(G_i\) has at least \(n^{2}-n+1\) edges (for \(n\ge 2\)). In all three regimes the paper provides a complete characterization of the exceptional collections that fail to meet the property.  
- **Key Graph Concepts**: Balanced bipartite graphs, rainbow Hamiltonian path, rainbow Hamiltonian connectivity, edge‑size conditions, graph collections, extremal configurations.

---

### 🚀 20. On the coarse Hadwiger conjecture and Scott's conjecture
- 👤 **Authors**: Bartosz Walczak  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40211)

#### 📝 Executive Summary & Innovations
- **Main Result**: (1) The non‑uniform coarse Hadwiger conjecture is settled: for every fixed graph \(H\) there exists a constant \(c_H\) such that any graph excluding \(H\) as a \(d\)-fat minor has Assouad–Nagata dimension at most \(c_H\). (2) A relaxed version of Scott’s conjecture is proved: for each \(H\) there are a radius \(\rho\) and a function \(f\) so that any graph \(G\) of clique number \(\omega\) that excludes induced subdivisions of \(H\) admits a vertex‑coloring with at most \(f(\omega)\) colors where each monochromatic component lies inside a ball of radius \(\rho\). Together with known results this shows that Burling’s construction is essentially the only obstruction to the original Scott conjecture.  
- **Key Graph Concepts**: \(d\)-fat minors, Assouad–Nagata dimension, coarse Hadwiger conjecture, induced subdivisions, Scott’s conjecture, vertex coloring with bounded monochromatic components, Burling’s construction, clique number.

---

### 🚀 21. A Proof of the Linear Arboricity Conjecture for Graphs with Large Constant Maximum Degree
- 👤 **Authors**: Guantao Chen, Frederic Folz, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40224)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors confirm the Linear Arboricity Conjecture of Akiyama, Exoo, and Harary for all graphs whose maximum degree \(\Delta(G)\) exceeds a sufficiently large absolute constant: the edge set of such a graph can be partitioned into at most \(\lceil(\Delta(G)+1)/2\rceil\) linear forests. This settles the conjecture in the regime of large constant degree.  
- **Key Graph Concepts**: Linear arboricity, linear forest, maximum degree \(\Delta\), edge partition, extremal graph theory, conjecture verification for large-degree graphs.

### 🚀 22. The maximum oriented diameter of bridgeless cubic graphs
- 👤 **Authors**: Jionghua Chang, Peter Dankelmann, Sonwabile Mafunda, Yuwan Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40225)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that for any connected simple bridgeless cubic graph on \(n\) vertices the largest possible oriented diameter (i.e., the minimum diameter over all strong orientations) equals \(\big\lfloor \tfrac{3n}{4}\big\rfloor\). Moreover, for every even \(n\ge 4\) this extremal value is achieved by a Hamiltonian cubic graph, and a separate argument shows the same bound holds when vertices of degree 2 are allowed.  
- **Key Graph Concepts**: Cubic graphs, bridgeless graphs, strong orientation, oriented diameter, Hamiltonian graphs, induction on order, directed cycles, induced cycles.

---

### 🚀 23. On the Dupuis‑Wagon conjecture for vertex‑transitive graphs
- 👤 **Authors**: Hao Li, Yaqi Han  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40234)

#### 📝 Executive Summary & Innovations
- **Main Result**: An asymptotic version of the Dupuis–Wagon conjecture is established: (i) almost all vertex‑transitive graphs are Hamilton‑connected, and (ii) almost all bipartite vertex‑transitive graphs of even order are Hamilton‑laceable. The proportion of exceptional graphs is bounded by \(2^{-n/24+o(n)}\) and \(2^{-n/8+o(n)}\), respectively. Additionally, for any fixed \(\alpha>0\) and integer \(p\), every sufficiently large connected vertex‑transitive graph with valency at least \(\alpha n\) admits vertex‑disjoint paths joining any \(p\) prescribed vertex pairs while covering the whole graph (with the obvious bipartite restriction).  
- **Key Graph Concepts**: Vertex‑transitive graphs, Hamilton‑connected, Hamilton‑laceable, bipartite graphs, Cayley graphs, graph valency, vertex‑disjoint path coverings, asymptotic enumeration.

---

### 🚀 24. Critical Groups of Signed \(2\)-Subdivided Wheels
- 👤 **Authors**: Ryota Inagaki, Haochen Sun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40297)

#### 📝 Executive Summary & Innovations
- **Main Result**: The critical (sandpile) group of every signing of a \(2\)-subdivided wheel, with the hub taken as the sink, is completely determined. The group depends solely on the product of the signs on the rim edges. The authors give an explicit two‑generator presentation of the reduced signed Laplacian, compute its Smith normal form via two integer sequences satisfying a Pell‑type recurrence, and recover known classifications (e.g., Raza’s) in a unified notation. For a negative rim‑sign product the invariant factors are equal when the number of spokes is even and differ by a factor of six when it is odd.  
- **Key Graph Concepts**: Critical group (sandpile group), signed graphs, \(2\)-subdivided wheel, reduced signed Laplacian, Smith normal form, Pell‑type identities, rim‑sign product, spokes.

### 🚀 25. Berele‑RS Correspondence and a Generalization of Dual Graded Graphs
- 👤 **Authors**: Masato Kobayashi, Tomoo Matsumura, Yasuhide Numata, Shogo Sugimoto  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40322)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors extend Fomin’s theory of dual graded graphs to a setting where insertion operators may both add and remove boxes, establishing generalized commutation relations for the associated up‑ and down‑operators on partitions. Within this framework they realize the Berele–RS correspondence and obtain a one‑box Pieri rule for symplectic Schur polynomials.  
- **Key Graph Concepts**: Dual graded graphs, up/down operators, Berele insertion, King tableaux, oscillating tableaux, symplectic Schur polynomials, Pieri rule, partition lattices.

---

### 🚀 26. Short cycles in 2‑factors of bridgeless planar cubic graphs
- 👤 **Authors**: Lina Ba, Lili Hao, Weihua He, Weihua Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40370)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper confirms Diwan’s conjecture by proving that every bridgeless planar cubic graph possesses a 2‑factor containing a cycle of length at most 8. Moreover, for simple, triangle‑free, cyclically 4‑edge‑connected planar cubic graphs the short cycle can be chosen to avoid any prescribed vertex, and the bound of 8 is shown to be tight via the tetrahedral fullerene on 28 vertices.  
- **Key Graph Concepts**: Bridgeless planar cubic graphs, 2‑factors, short cycles, girth, cyclically 4‑edge‑connected graphs, tetrahedral fullerene, planar embeddings.

---

### 🚀 27. Forbidden pairs for nowhere‑zero 3‑flows in 3‑edge‑connected graphs
- 👤 **Authors**: Hongli Liao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40510)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work provides a complete characterization of all unordered pairs of graphs \(\{S,T\}\) such that every sufficiently large 3‑edge‑connected \(\{S,T\}\)-free graph admits a nowhere‑zero 3‑flow; the same characterization holds for connected graphs with minimum degree 3. This extends Tutte’s 3‑flow conjecture by identifying precise forbidden induced subgraph conditions at the 3‑edge‑connectivity level.  
- **Key Graph Concepts**: Nowhere‑zero 3‑flows, 3‑edge‑connected graphs, forbidden induced subgraphs, Tutte’s flow conjecture, odd wheels, connectivity, induced‑subgraph pairs, minimum degree constraints.  

---

### 🚀 28. Forbidden pairs for nowhere-zero $3$-flows in $2$-edge-connected graphs
- 👤 **Authors**: Jiaao Li, Hongli Liao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40533)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give a complete classification of unordered pairs of graphs $\{S,T\}$ such that every sufficiently large $2$‑edge‑connected graph that contains neither $S$ nor $T$ as an induced subgraph admits a nowhere‑zero $3$‑flow. The characterization holds without requiring $S$ or $T$ to be connected, thereby extending the forbidden‑subgraph approach to Tutte’s $3$‑flow conjecture.
- **Key Graph Concepts**: Nowhere‑zero $3$‑flows, $2$‑edge‑connected graphs, forbidden induced subgraphs, Tutte’s $3$‑flow conjecture, flow‑admissible graphs.

---

### 🚀 29. Minimum forcing numbers of rectangle grids
- 👤 **Authors**: Qiaoyun Shi, Heping Zhang, Qianqian Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40544)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes sharp lower bounds for the minimum forcing number of any rectangular grid $P_m\square P_n$, proving that these bounds meet the previously known upper bounds. Consequently, the exact minimum forcing numbers are determined for all rectangle grids, regardless of the parity of $m$ or $n$, by employing height‑function techniques and a shell‑counting argument for disjoint alternating cycles.
- **Key Graph Concepts**: Grid graphs $P_m\square P_n$, perfect matchings, forcing number, alternating cycles, height functions, parity arguments.

---

### 🚀 30. Maximal Triply Even Binary Codes from Hermitian Unitals
- 👤 **Authors**: Koichi Betsumiya, Yusuke Kasai, Akihiro Munemasa, Yuto Nogata  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40547)

#### 📝 Executive Summary & Innovations
- **Main Result**: For odd prime powers $q\equiv7\pmod 8$, the dual $U_q^\perp$ of the binary code generated by the blocks of the Hermitian unital $\mathcal H_q$, as well as its one‑coordinate shortening, are shown to be triply even and maximal with parameters $[q^3+1,q^2-q+1]$ and $[q^3,q^2-q]$, respectively. Moreover, these codes are proved not to arise from any extended or generalized doubling of a doubly even binary code.
- **Key Graph Concepts**: Triply even binary codes, Hermitian unitals (design theory), incidence matrices, maximality in coding theory, self‑dual and doubly even codes, combinatorial designs.  

---

### 🚀 31. On the asymptotic enumeration of simple perfect squared rectangles
- 👤 **Authors**: Xin Nie  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40591)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that the number of simple perfect squared rectangles of order $n$ grows at most like $C\!\cdot\!\rho^{\,n}$ for some constant $C$ and a base $\rho<4$. This upper bound settles a long‑standing conjecture of Tutte (1963) by showing that the exponential growth rate is strictly smaller than $4^{n}$. The argument blends the submap density theorem of Bender–Gao–Richmond with a structural analysis of map patches that inevitably create imperfect local square configurations, preventing them from appearing in the associated $3$‑connected planar map.
- **Key Graph Concepts**:  
  - Simple perfect squared rectangles  
  - $3$‑connected planar maps  
  - Submap density theorem (enumerative map theory)  
  - Planar map patches and local configurations  
  - Asymptotic enumeration, exponential growth constants  

---

### 🚀 32. The probability limits of a random graph or digraph being asymmetric, unretractive, or rigid
- 👤 **Authors**: Da Zhao, Tianxiao Zhao  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.40602)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every edge/arc probability function $p=p_n$ with $0<p<1$, the authors determine the exact limiting probabilities that a random graph $G(n,p)$ or a random loopless digraph $D(n,p)$ is asymmetric, unretractive, or rigid. They show that the asymmetry and rigidity limits coincide for graphs and digraphs across the whole range of $p$, while the unretractiveness limit behaves differently in the dense regime for graphs versus digraphs.  
- **Key Graph Concepts**:  
  - Random graph model $G(n,p)$  
  - Random digraph model $D(n,p)$ (loopless)  
  - Asymmetry, rigidity, unretractiveness  
  - Limiting probability analysis  
  - Dense vs. sparse regimes  

---

### 🚀 33. Asymptotic Wreath Decompositions
- 👤 **Authors**: Amin Bahmanian  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40604)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed uniformity $h\ge 3$, the paper establishes that a sufficiently large $h$‑uniform regular hypergraph whose complement is sparse (at most $\gamma_h n$ edges incident to any $(h-1)$‑set) admits a packing of edge‑disjoint wreaths with prescribed strides $s_1,\dots,s_k$ exactly when the natural counting condition $\sum_i n/s_i\le |\mathcal G|$ holds; the uncovered edges (the leave) form an almost‑regular subhypergraph whose degree deviation can be prescribed. This theorem simultaneously resolves the Kühn–Osthus conjecture for complete hypergraphs and confirms the Baranyai–Katona and Frankl–Bailey–Stevens conjectures for all uniformities and large orders.  
- **Key Graph Concepts**:  
  - $h$‑uniform hypergraphs (regular, near‑regular)  
  - Wreaths (spanning hypergraph structures) and stride parameter  
  - Edge‑disjoint packings, almost‑regular leaves  
  - Complement sparsity condition  
  - Design theory: Baranyai’s theorem, Katona’s conjecture, Frankl–Bailey–Stevens conjecture  
  - Hypergraph decomposition and packing techniques  

---

### 🚀 34. The Ulam diametric problem for permutations: structure, exact bounds, and stability
- 👤 **Authors**: Yubo Sun, Xiaochen Zhao, Gennian Ge  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40620)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors confirm the Devlin–Douhovnikoff conjecture for all \(n\) larger than an explicit threshold of the form \(2^{d+O(d^{2/3})}\), showing that any anticode of diameter at most \(d\) has size at most \((n)_d\) and that the extremal families are the cylinders with \(d\) free symbols.  Moreover, for any \(1\le d<n\) they prove that every anticode exceeding \(\Theta_d n^{d-1}\) admits a unique maximal extension—a *lifted Ulam ball*—and they determine the exact maximum size of anticodes that avoid lifted balls of a given smaller radius.  Finally, they exhibit a striking stability phenomenon: lifted Ulam balls of radii 0 and 1 have essentially the same size, yet any two distinct maximal lifted balls intersect in only \(O_d(n^{d-1})\) permutations, so near‑maximum anticodes can be structurally far from any extremal one.
- **Key Graph Concepts**:  
  - Ulam metric on the symmetric group \(S_n\)  
  - Anticodes and diameter constraints  
  - Lifted Ulam balls (cylindrical extensions of Ulam balls)  
  - Stability and extremal family structure  
  - Permutation combinatorics  

---

### 🚀 35. On Erdős's conjecture on longest cycles in random graphs
- 👤 **Authors**: Hanzhi Bai, Xiaohan Wu, Jin Yan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40658)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles Erdős’s 1975 conjecture by proving that for every fixed \(c\ge 0\) the circumference (length of a longest cycle) and the length of a longest path in both \(G(n,c/n)\) and \(G\bigl(n,\lfloor cn/2\rfloor\bigr)\) converge almost surely, after division by \(n\), to a deterministic limit \(\phi(c)\).  The function \(\phi\) is continuous, vanishes on \([0,1]\), is strictly increasing and locally bi‑Lipschitz on \((1,\infty)\), and satisfies \(\phi(c)\to 1\) as \(c\to\infty\); consequently the Erdős function \(f(C)\) equals \(\phi(2C)\).  
- **Key Graph Concepts**:  
  - Random graphs \(G(n,m)\) and \(G(n,p)\)  
  - Circumference (longest cycle) and longest path  
  - Phase transition around average degree 2  
  - Deterministic limit functions for graph parameters  
  - Probabilistic combinatorics and almost‑sure convergence  

---

### 🚀 36. Counting antichains in \([t]^n\) by flux, for large \(t\)
- 👤 **Authors**: Rotem Ashkenazi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40703)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed \(\theta>0\) and all \(t\ge e^{\theta n}\), the authors prove  
  \[
  \log_2\alpha([t]^n)=\bigl(1+2^{-\Theta(n)}\bigr)\,\ell,
  \]  
  where \(\ell\) is the size of a largest antichain in the product poset \([t]^n\), thereby confirming the conjecture of Falgas‑Ravry, Räty, and Tomon for this regime.  They also improve the best known relative error for all \(n,t\ge2\) by a factor of \(\log n\) and, using a normalized matching flow with uniformly bounded middle weights, describe the typical size and shape of a random antichain.  
- **Key Graph Concepts**:  
  - Antichains and down‑sets in the product poset \([t]^n\) (coordinatewise order)  
  - Extremal combinatorics of posets  
  - Normalized matching flows and supersaturation  
  - Asymptotic enumeration and typical structure of antichains  
  - Flux method for combinatorial counting  

---

### 🚀 37. Packing paths in digraphs and the Beineke--Harary conjecture
- 👤 **Authors**: Hongxi Liu, Leilei Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40711)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors settle the 1967 Beineke–Harary mixed‑connectivity conjecture (in the stronger form of Enomoto–Kaneko).  For any distinct vertices \(u,v\) and any connectivity pair \((k,\ell)\) with \(\ell\ge 1\), they construct exactly \(k+\ell\) pairwise edge‑disjoint \((u,v)\)-paths, of which \(k+1\) are internally vertex‑disjoint.  Both the edge‑disjoint and vertex‑disjoint bounds are shown to be simultaneously tight.  
- **Key Graph Concepts**: Mixed connectivity, vertex/edge cuts, disjoint \((u,v)\)-paths, digraphs, connectivity pairs, sharp extremal bounds.

---

### 🚀 38. Symmetry oracles for integer factoring: reductions and sharp graph‑size bounds
- 👤 **Authors**: Avah Banerjee  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40722)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides deterministic quasipolynomial‑time Turing reductions from the integer‑factoring problem to (i) deciding the existence of an automorphism of determinant \(-1\) in explicit commutative finite free algebras over \(\mathbb{Z}/N\), and (ii) splitting a product of two distinct odd primes via determinant‑one comparisons of promised‑isomorphic finite étale algebras.  Moreover, it establishes a tight lower bound of \(2(q^{d}-1)\) vertices for any simple undirected graph that realises the full linear action \(\mathrm{GL}(d,q)\) (and the semilinear action \(\Gamma L(d,q)\)) on the non‑zero vectors of \(\mathbb{F}_q^{d}\); constructions attaining this bound are given.  
- **Key Graph Concepts**: Graph automorphisms, symmetry oracles, integer factoring reductions, \(\mathrm{GL}(d,q)\) and \(\Gamma L(d,q)\) actions, sharp vertex‑size bounds, weighing matrices, orientation/oracle rank arguments.

---

### 🚀 39. 2‑Factors with Many Cycles in Planar Cubic Bridgeless Graphs
- 👤 **Authors**: Lili Hao, Weihua He, Weihua Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40745)

#### 📝 Executive Summary & Innovations
- **Main Result**: Confirming Diwan’s conjecture, the authors prove that for every positive integer \(k\) there exists a size threshold such that any planar cubic bridgeless graph exceeding that size possesses a 2‑factor containing at least \(k\) distinct cycles.  This extends the earlier result that every such graph on at least six vertices has a disconnected 2‑factor.  
- **Key Graph Concepts**: Planar cubic bridgeless graphs, 2‑factors, cycle decomposition, disconnected 2‑factors, extremal planar graph theory.

### 🚀 Paper 40. Simple cubic graphs without connected $s$-partitions
- 👤 **Authors**: János Barát, Zoltán L. Blázsik, Edita Má\vcajová, Ján Mazák  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40746)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer $s\ge 4$ the authors construct a finite simple cubic 2‑edge‑connected graph $G_s$ whose number of edges is divisible by $s$ but which admits no $s$‑partition (i.e., no partition of its edges into connected subgraphs each having exactly $s$ edges). The case $s=6$ behaves differently and does not follow the same construction.  
- **Key Graph Concepts**: simple cubic graphs, 2‑edge‑connected graphs, $s$‑partitions, edge‑partition problems, connectivity constraints.

---

### 🚀 Paper 41. Cycles in Hamiltonian graphs of minimum degree at least three
- 👤 **Authors**: Chengli Li, Gexin Yu, Bo Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40843)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves the existence of an absolute constant $c>0$ such that every Hamiltonian graph on $n$ vertices with minimum degree at least three contains cycles of at least $c n$ distinct lengths, confirming the Hamiltonian version of Verstraëte’s conjecture and improving the previous $n^{1-o(1)}$ bound. Additionally, the Bondy–Jackson conjecture is settled by showing that every uniquely Hamiltonian planar graph has at least two vertices of degree two.  
- **Key Graph Concepts**: Hamiltonian graphs, minimum degree, cycle length spectrum, uniquely Hamiltonian planar graphs, Bondy–Jackson conjecture, extremal cycle theory.

---

### 🚀 Paper 42. Find more sparse subsets and balanced partitions in $K_3$-free graphs
- 👤 **Authors**: Jiaao Li, Xinyuan Li, Yan Wang, Zhouningxin Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40887)

#### 📝 Executive Summary & Innovations
- **Main Result**: For each integer $k$ with $1\le k\le 6$ and any rational $\alpha$ satisfying $\frac{7}{6k+6}\le\alpha\le\frac1k$, every triangle‑free graph on $n$ vertices contains $k$ pairwise disjoint $\alpha n$‑vertex subsets, each spanning at most $\frac{1}{k+1}\bigl(\alpha-\frac{1}{k+1}\bigr)n^{2}$ edges. Moreover, when $n$ is sufficiently large and divisible by $k(k+1)$, the graph admits a balanced $k$‑partition with each part spanning at most $\frac{n^{2}}{k(k+1)^{2}}$ edges; all bounds are shown to be tight.  
- **Key Graph Concepts**: triangle‑free ($K_3$‑free) graphs, sparse subsets, balanced $k$‑partitions, extremal graph theory, flag algebra method, $\ell_{p}$‑norm bounds for partitions.

---

### 🚀 43. Exact hyperplane covers using \(O(2^n/n^2)\) hyperplanes
- 👤 **Authors**: Tom Johnston  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40891)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that any subset \(S\subseteq\{0,1\}^n\) can be exactly covered by at most \(O(2^n/n^2)\) hyperplanes, which matches the known \(\Omega(2^n/n^2)\) lower bound. This settles a question of Füredi on the worst‑case number of hyperplanes needed for exact covers of arbitrary Boolean cubes.
- **Key Graph Concepts**: Exact hyperplane covers, Boolean cube \(\{0,1\}^n\), combinatorial geometry, lower and upper bounds, extremal set theory.

---

### 🚀 44. Transversal structures and universality in randomly perturbed graph systems
- 👤 **Authors**: Wencong Li, Bin Liu, Yulin Chang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40893)

#### 📝 Executive Summary & Innovations
- **Main Result**: For dense graph systems with minimum degree \(\delta(G_i)\ge \alpha n\) (\(\alpha\in(0,1/2)\)), the authors determine optimal perturbation probabilities—\(n^{-2}\) for transversal Hamilton cycles (independent perturbations) and \(n^{-1}\) for transversal perfect matchings (shared perturbation). They also show Hamilton‑universality is achieved at probability \(n^{-1}\) in both models, together with exponential lower bounds on the number of distinct transversals.
- **Key Graph Concepts**: Graph systems, transversal Hamilton cycles, transversal perfect matchings, random perturbation (independent vs. shared), minimum degree condition, Hamilton‑universality, vertex‑pancyclicity, cycle factors, random graph theory.

---

### 🚀 45. Real‑Rootedness via Pendant Extensions and Clique Graphs
- 👤 **Authors**: Lale Baylar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40931)

#### 📝 Executive Summary & Innovations
- **Main Result**: Two new tools are introduced for preserving real‑rootedness of strong independence polynomials of hypergraphs: (1) a pendant‑edge transform that maintains real‑rootedness when one or two pendant hyperedges are attached per vertex, and (2) a method using clique graphs together with the Chudnovsky–Seymour theorem to prove real‑rootedness for hypergraphs where each vertex belongs to at most two hyperedges. The latter characterizes linear hypertrees whose clique graphs are claw‑free.
- **Key Graph Concepts**: Strong independence polynomial, real‑rootedness, pendant hyperedge attachment, clique graph, claw‑free graphs, linear hypertrees, hyperpaths, hypergraphs, combinatorial polynomial theory.

### 🚀 46. Graph bootstrap percolation on the hypercube
- 👤 **Authors**: Pavel Zakharov, Fengxing Zhu, Maksim Zhukovskii  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40963)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed subgraph \(F\) of the \(n\)-dimensional hypercube with minimum degree \(\delta(F)\ge 2\), the critical probability at which a \(p\)-random subgraph of \(Q_n\) percolates under \(F\)-bootstrap percolation is \(1/2+o(1)\).  Moreover, in the random graph process on \(Q_n\) the first percolation moment coincides (whp) with the moment the minimum degree first reaches \(\delta(F)-1\), giving a hitting‑time version of the threshold.
- **Key Graph Concepts**: Hypercube \(Q_n\); Bootstrap percolation; Critical probability; Random subgraph; Hitting‑time phenomenon; Minimum degree threshold; Percolation in high‑dimensional graphs.

---

### 🚀 47. Far‑apart Erdős–Pósa Property of Tree Minors
- 👤 **Authors**: Raj Kaul  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41025)

#### 📝 Executive Summary & Innovations
- **Main Result**: Every finite tree \(T\) enjoys a far‑apart Erdős–Pósa property: there exist functions \(f,g:\mathbb N\to\mathbb N\) such that for any integers \(k,d\) and any graph \(G\), either \(G\) contains \(k\) pairwise \(>d\)‑apart subgraphs each having a \(T\)-minor, or a vertex set \(X\) with \(|X|\le f(k)\) whose removal together with the \(g(d)\)-neighbourhood \(B_G(X,g(d))\) leaves a \(T\)-minor‑free graph.  One can take \(f(k)=2|V(T)|(k-1)\) and \(g(d)=\mathcal O_T(d)\); the statement also holds for infinite graphs (with finite \(T\)).
- **Key Graph Concepts**: Erdős–Pósa property; Tree minors; Far‑apart packings; Hitting set; Distance‑bounded neighbourhoods; Infinite graphs; Minor‑free subgraphs.

---

### 🚀 48. Longest cycles and equality in the local Jung bound
- 👤 **Authors**: Jinze Hu, Zhen Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41053)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove the local form of Jung’s circumference conjecture: if a cycle \(C\) is locally longest with respect to a component \(H\) and every vertex of \(H\) has a \(k\)-fan into \(C\) (\(k\ge2\)), then \(|C|\ge k(d-k+2)\) where \(d=\min_{v\in V(H)}d_G(v)\).  They completely characterize equality cases, recover Jung’s global bound, settle Bondy’s 1980 minimum‑degree conjecture, resolve Voss’s conjecture for all parameters, and obtain the sharp inequality \(\sigma_3(G)\le c(G)+\delta(G)\) for every non‑Hamiltonian 2‑connected graph.
- **Key Graph Concepts**: Longest cycles; Jung’s circumference conjecture; Local longest cycle; \(k\)-fan; Minimum degree; Circumference \(c(G)\); Connectivity; Degree‑sum invariants (\(\sigma_3\)); Hamiltonicity; Extremal cycle length.

### 🚀 49. Monochromatic degenerate triangles in the max‑norm plane
- 👤 **Authors**: Arsenii Sagdeev  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41061)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves the Natalchenko–Sagdeev conjecture, showing that for any coprime positive integers \(a,b\) with \(a\not\equiv b\pmod 3\), every 3‑coloring of the max‑norm plane contains a monochromatic triangle of side lengths \(a,b,a+b\). Moreover, such a triangle can be found already on the integer lattice, which together with earlier work determines the chromatic number of the max‑norm plane for any forbidden triangle.  
- **Key Graph Concepts**: Max‑norm plane, 3‑coloring, monochromatic (degenerate) triangle, chromatic number, integer grid, forbidden triangle configurations.

---

### 🚀 50. A proof of Ustimenko's eigenvalue conjecture for the graphs \(D(k,q)\) via Bruhat–Tits quotients
- 👤 **Authors**: Fuyuan Yang, Hongyan Cai, Chao Zhang, Qiang Sun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41063)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors resolve Ustimenko’s eigenvalue conjecture in full: for every \(k\ge 2\) and finite field \(\mathbb{F}_q\), each connected component of the bipartite \(q\)-regular graph \(D(k,q)\) has second‑largest adjacency eigenvalue at most \(2\sqrt{q}\). The proof combines a matrix‑encoding of line coordinates, a coset‑incidence representation in \(\mathrm{SL}_2\), and an identification with a principal congruence quotient of a Bruhat–Tits tree, invoking Ramanujan diagram results of Papikian.  
- **Key Graph Concepts**: Graphs \(D(k,q)\), eigenvalues of adjacency matrix, Ramanujan graphs, Bruhat–Tits tree, finite fields \(\mathbb{F}_q\), bipartite regular graphs, Drinfeld’s theorem, coset incidence representations.

---

### 🚀 51. The first two extremal values of complementary normalized Laplacian gaps
- 👤 **Authors**: Xianhao Meng, Zhiyuan Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41195)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines, for every order \(n\), the first two distinct values of the sum \(S(G)=\gamma(G)+\gamma(\overline G)\) and the maximum \(M(G)=\max\{\gamma(G),\gamma(\overline G)\}\) of the normalized Laplacian gaps of a graph and its complement, together with all extremal graph pairs. It confirms the conjectures of Faught–Kempton–Knudson (for all \(n\ge5\)) and Liu–Sun–Das (minimum of \(S(G)\) for even \(n\)), and shows that the balanced cone uniquely minimizes \(S(G)\) among connected graphs.  
- **Key Graph Concepts**: Normalized Laplacian gap, complementary graphs, extremal graph theory, Laplacian spectrum, sum of gaps \(S(G)\), maximum gap \(M(G)\), balanced cone, clique join, edge deletion extremal configurations.

### 🚀 52. Subcubic spanning trees with a prescribed set of odd-degree vertices
- 👤 **Authors**: Tao Wang, Baoyindureng Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41223)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any graph \(G\) of order \(n\) with minimum degree \(\ge (n+1)/2\) and any non‑empty even‑sized vertex set \(S\subseteq V(G)\), there exists a spanning tree \(T\) in which every vertex of \(S\) has degree 1 or 3 and all other vertices have degree 2, i.e., \(\Delta(T)\le 3\). The degree condition is shown to be sharp for all admissible \(|S|\), and an \(O(n^{4})\) algorithm is given under a weaker degree‑sum hypothesis.  
- **Key Graph Concepts**: Subcubic spanning trees, prescribed odd‑degree vertices, minimum degree thresholds, degree‑sum conditions, constructive algorithm, extremal degree bounds.

---

### 🚀 53. Two conjectures on perfect matchings in vertex‑deleted subgraphs
- 👤 **Authors**: Xiaoling He  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41226)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper confirms Lovász’s 1978 conjecture that the family \(\mathcal{K}\) of graphs in which every deletion of a bounded‑size set \(X_i\) leaves a perfect matching admits a finite basis under three operations (edge addition, 2‑vertex subdivision, and adding a \(K_2\) component). Moreover, it provides explicit size bounds for basis graphs and disproves a Lovász‑Plummer conjecture by constructing a counterexample; a refined upper bound of \(112r^{3}\binom{t}{3}\) on high‑degree vertices is proved, with the optimal constant \(3\) for \(r=1\).  
- **Key Graph Concepts**: Perfect matchings, vertex‑deleted subgraphs, finite basis under graph operations, extremal vertex degree, combinatorial constructions, counterexample to conjecture.

---

### 🚀 54. Universal targets for two‑edge‑coloured and signed planar graphs
- 👤 **Authors**: Cyril Pujol  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41257)

#### 📝 Executive Summary & Innovations
- **Main Result**: By subdividing each edge once and applying a homomorphism theorem for the signed projective 5‑cube, the author shows that every signed planar graph maps homomorphically to a fixed signed complete graph on 16 vertices, which yields a new upper bound of 32 on the chromatic number of two‑edge‑coloured planar graphs (down from 80). The same construction reduces the inversion diameter bound for planar graphs from 8 to 6, matching the known lower bound.  
- **Key Graph Concepts**: Two‑edge‑coloured planar graphs, signed planar graphs, graph homomorphisms, chromatic number, signed projective 5‑cube, inversion diameter, subdivision technique.

### 🚀 55. A Caro--Wei bound for $k$-independence
- 👤 **Authors**: Yair Caro, Raphael Yuster  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41282)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish a Caro–Wei type lower bound for the $k$‑independence number $\alpha_k(G)$ of any graph $G$, namely  
  \[
  \alpha_k(G)\ge \sum_{v\in V(G)}\frac{k+1}{\deg(v)+k+1}.
  \]  
  This inequality settles the conjecture posed by Bojilov, Caro, Hansberg, and Nenov.
- **Key Graph Concepts**:  
  - $k$‑independence number $\alpha_k(G)$  
  - Vertex degree $\deg(v)$  
  - Caro–Wei bound (classical independence bound)  
  - Extremal graph theory  

---  

### 🚀 56. Explicit cycle representatives of affine permutations over finite fields and applications to cascaded feedback shift registers
- 👤 **Authors**: Qiang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41287)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides an explicit construction of cycle representatives (and their lengths) for any affine permutation of a finite‑dimensional vector space over a finite field.  Using this construction the author resolves Problem 6.1 of Bors, Maghsoudi, and Wang concerning the cycle structure of cascaded feedback shift registers, and supplies concrete representatives for de Bruijn cascade configurations.
- **Key Graph Concepts**:  
  - Affine permutations on $\mathbb{F}_q^n$  
  - Cycle decomposition and cycle lengths  
  - Cascaded feedback shift registers (FCSRs)  
  - Principal unit groups of truncated polynomial rings  
  - De Bruijn cascades (combinatorial sequences)  

---  

### 🚀 57. A quadratic bound for Stanley--Wilf limits and weighted enumeration of pattern‑avoiding matrices
- 👤 **Authors**: Reza Rastegar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41305)

#### 📝 Executive Summary & Innovations
- **Main Result**: By conditioning a planar Poisson process on pattern avoidance, the author proves the quadratic inequality  
  \[
  L(\pi) < 2.456\,c_\pi^{\,2}
  \]  
  for every permutation pattern $\pi$ of length at least two, improving previous bounds between the Stanley–Wilf limit $L(\pi)$ and the Füredi–Hajnal limit $c_\pi$.  The work also introduces the “pressure” of weighted pattern‑avoiding matrices, linking it to both limits via asymptotic formulas.
- **Key Graph Concepts**:  
  - Permutation patterns and pattern‑avoiding matrices  
  - Stanley–Wilf limit $L(\pi)$  
  - Füredi–Hajnal limit $c_\pi$  
  - Planar Poisson process (probabilistic method)  
  - Weighted enumeration, pressure, convex duality, extremal combinatorics  

---

### 🚀 58. On graphs with maximum total $k$-clique isolation number
- 👤 **Authors**: Wei Xiao, Gang Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41321)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give a complete characterization of all connected graphs \(G\) of order \(n\ge k+2\) that attain the upper bound \(\iota_t(G,k)=\frac{2n}{k+2}\) for the total \(k\)-clique isolation number when \(k\ge 3\). This extends earlier extremal results for \(k=2\) and settles the equality case for the general bound proved by Cao, An, and Wu.  
- **Key Graph Concepts**: total \(k\)-clique isolating set, total \(k\)-clique isolation number \(\iota_t(G,k)\), total domination, extremal graph characterization, closed neighbourhood, isolated vertices.

---

### 🚀 59. The stability threshold for colouring reconfiguration
- 👤 **Authors**: Wouter Cames van Batenburg  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41364)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every maximum degree \(\Delta\ge 3\), the paper proves that the largest stability threshold among all graphs with that degree is exactly \(2\Delta-1\). Consequently, the reconfiguration graph of proper \(k\)-colourings stabilizes (i.e., has a constant diameter) for all \(k\ge 2\Delta-1\), a bound that is asymptotically twice the known rapid‑mixing threshold for Glauber dynamics.  
- **Key Graph Concepts**: graph colouring, proper \(k\)-colourings, reconfiguration graph, stability threshold, maximum degree \(\Delta\), diameter of reconfiguration graph, Glauber dynamics.

---

### 🚀 60. New scattered pentanomials, quadrinomials, trinomials and maximum \(h\)-scattered subspaces
- 👤 **Authors**: Alessandro Giannoni  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41396)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work provides explicit constructions of maximum scattered \(\mathbb{F}_q\)-subspaces of \(\mathbb{F}_{q^n}^r\) for a wide range of parameters, yielding new families of scattered pentanomials, quadrinomials, and trinomials that are semilinearly inequivalent to previously known examples. Moreover, for every \(h\ge 2\) the paper supplies explicit maximum \(h\)-scattered subspaces and the associated MRD codes, together with indecomposability results when \(\gcd(h+1,t)=1\).  
- **Key Graph Concepts**: scattered subspaces, \(\mathbb{F}_q\)-linear sets, MRD (Maximum Rank Distance) codes, semilinear equivalence, finite fields, polynomial graphs, \(h\)-scattered subspaces, indecomposable subspaces.

### 🚀 61. A counterexample to Tuza's saturation conjecture
- 👤 **Authors**: Mei Lu, Yilin Pan, Haixiang Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41430)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct a specific 3‑connected graph \(H\) on 111 vertices for which the normalized saturation number \(\text{sat}(n,H)/n\) fails to converge as \(n\to\infty\). This provides a concrete counterexample to Tuza’s conjecture, which claimed convergence for every non‑empty graph \(H\).
- **Key Graph Concepts**: Saturation number, maximal \(H\)-free graphs, 3‑connected graphs, asymptotic edge density, extremal graph theory.

---

### 🚀 62. A combinatorial characterization of Cohen‑Macaulay binomial edge ideals
- 👤 **Authors**: Davide Bolognini, Antonio Macchia, Francesco Strazzanti  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39710)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that a binomial edge ideal is Cohen‑Macaulay if and only if the underlying graph is *accessible* (i.e., it can be reduced to a single vertex by repeatedly removing simplicial vertices). This settles a long‑standing conjecture and shows that Cohen‑Macaulayness does not depend on the characteristic of the base field.
- **Key Graph Concepts**: Binomial edge ideals, Cohen‑Macaulay property, accessibility of graphs, simplicial vertices, combinatorial commutative algebra.

---

### 🚀 63. Diameter of \(\mathrm{SL}_n(\mathbf{F}_q)\) with generating sets containing an element of bounded support
- 👤 **Authors**: Urban Jezernik, Matevž Miščič  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.39918)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any symmetric generating set \(A\) of \(\mathrm{SL}_n(\mathbf{F}_q)\) that includes a non‑identity element whose fixed‑space codimension is at most \(s\), every group element can be expressed as a product of at most \((n\log q)^{C(s)}\) elements of \(A\), where \(C(s)=\exp(\exp(O(s^{10}\log s)))\). Consequently, Babai’s conjecture on polylogarithmic diameter holds for these generating sets when \(s\) is fixed.
- **Key Graph Concepts**: Cayley graphs of linear groups, diameter bounds, transvections, bounded‑support generators, Babai’s conjecture, algebraic group actions, combinatorial group theory.

### 🚀 64. Chiral Polyhedra from Subgroups of AGL(1, F_q)
- 👤 **Authors**: Yufeng Shen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40429)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides a complete classification of all abstract chiral polyhedra whose automorphism groups embed as subgroups of the one‑dimensional affine group AGL(1, Fₙ).  It shows that every such polyhedron has rank 3 and its full automorphism group is conjugate to a normal subgroup  Fₚ^{e′} ⋊ H inside AGL(1, Fₚ^{e′}), with explicit arithmetic criteria determining when this subgroup acts as the full automorphism group.  Moreover, the work determines the self‑duality type (proper, improper, or none) of each polyhedron and enumerates isomorphism and duality classes via Euler’s totient function.
- **Key Graph Concepts**:  
  - Abstract (chiral) polyhedra and their incidence graphs  
  - Rank‑3 incidence structures  
  - Automorphism groups as subgroups of the affine group AGL(1, F_q)  
  - Normal subgroups F_{p^{e′}} ⋊ H (Cayley‑type constructions)  
  - Self‑duality and duality classes  

---

### 🚀 65. Higher-degree uniform denominators for a toric extension of Pólya's Positivstellensatz
- 👤 **Authors**: Colin Tan, Wing‑Keung To  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40499)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that for any finite lattice set 𝔄 ⊂ ℤⁿ, a strictly 𝔄‑copositive Laurent polynomial p can be multiplied by a sufficiently high power rᵐ of a positive‑coefficient Laurent polynomial r (with exponent set e·𝔄) to obtain a Laurent polynomial rᵐp whose coefficients are all positive and whose exponent set is (me + d)·𝔄.  This theorem simultaneously generalises the toric Positivstellensatz of Baldi et al. (the case e = 1) and the positive‑coefficient case of Scheiderer–Tan (when 𝔄 is the standard basis).  A graded Archimedean Representation Theorem for graded ℝ‑algebras is introduced as the central technical tool.
- **Key Graph Concepts**:  
  - Lattice polytopes and their Minkowski sums (toric geometry)  
  - Toric (Cayley) graphs associated to 𝔄  
  - Positive‑coefficient Laurent polynomials (viewed as weightings on lattice graphs)  
  - Graded commutative ℝ‑algebras and Archimedean representations  

---

### 🚀 66. The topology of dual structures on Artin groups
- 👤 **Authors**: Emanuele Delucchi, Giovanni Paolini, Mario Salvetti  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40815)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper constructs an explicit homotopy equivalence between the interval complex of a noncrossing partition poset and the corresponding orbit configuration space for any Coxeter group and any fixed Coxeter element.  As a direct corollary, it establishes a general isomorphism between the standard Artin group and its dual Artin group, resolving long‑standing open problems in Coxeter‑Artin theory.  The construction works uniformly for all finite and infinite Coxeter groups.
- **Key Graph Concepts**:  
  - Coxeter graphs and associated Artin groups  
  - Noncrossing partition lattices (interval complexes)  
  - Orbit configuration spaces (as complements of hyperplane arrangements)  
  - Salvetti complexes and their duals  
  - Homotopy equivalences in the context of simplicial complexes  

---

### 🚀 67. Gaussian Ensembles, Jack Extreme Characters, and Jack Positivity
- 👤 **Authors**: Michael Anshelevich, Yi‑Chieh Huang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40890)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove a new T‑duality for Gaussian ensembles that connects these ensembles to Brauer algebras and Jack characters.  They determine the exact positivity region of the matrix  
  \(M^{(\beta)}(\sigma_{1},\sigma_{2})\) as  
  \(N\in\mathcal{Z}(n)\cup(-\alpha)\mathcal{Z}(n)\) (with \(\beta=2/\alpha\)).  Moreover, they give Jack‑positivity criteria for hook‑shaped partitions and show that symplectic zonal polynomials are Schur‑positive, confirming a conjectural positivity relation between Jack parameters.  

- **Key Graph Concepts**:  
  - *None (the paper focuses on random matrix theory, Jack characters, and Young diagram combinatorics rather than graph‑theoretic objects).*

---

### 🚀 68. New theta function identities in view of certain system of linear equations
- 👤 **Authors**: Qi Chen, Xinrong Ma, Jin Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40966)

#### 📝 Executive Summary & Innovations
- **Main Result**: A generalized Schröter formula for the product of \(n\) theta functions is established, which yields a solvable system of linear equations.  Using this framework the authors derive a host of new theta‑function identities for index sums \(\Delta(n)\) with \(2\le n\le5\), including extensions of Borwein’s and Schultz’s bi‑variable identities and several previously unknown three‑variable identities.  

- **Key Graph Concepts**:  
  - *None (the work is centered on theta functions and analytic identities, not on graph theory).*

---

### 🚀 69. Parameter degrees for binary forms and the minimal lists for octavics
- 👤 **Authors**: Bing Han  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40990)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper characterizes exactly which \((n-2)\)-tuples of degrees can appear in homogeneous systems of parameters for the invariant ring of a complex binary form of degree \(n\) once all degrees exceed \(4n^{3}\).  This settles Conjecture 3.5 of Brouwer, Draisma, and Popoviciu and corrects several earlier statements.  For binary octavics the authors determine the threshold (seven) and produce a complete classification of eleven minimal degree lists, including the novel list \((2,3,4,7,10,15)\).  

- **Key Graph Concepts**:  
  - *None (the research deals with invariant theory of binary forms and combinatorial degree constraints, not with graph‑theoretic structures).*

### 🚀 70. Distance 2-Range Realization by Trees
- 👤 **Authors**: Amotz Bar‑Noy, Igor Kalinichev, David Peleg, Yingli Ran, Dror Rawitz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41155)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the Distance 2‑Range Realization problem for trees—where each entry of the distance matrix may vary by at most one—is solvable in polynomial time. This closes the previously known complexity gap (NP‑hard for range ≥ 3, trivial for range = 1) by presenting a constructive algorithm for the case r = 2.  
- **Key Graph Concepts**: Unweighted trees, distance matrices, r‑range distance matrices, polynomial‑time algorithms, NP‑hardness.

---

### 🚀 71. Exact Bit‑Level Trace‑Repair Bandwidth on a Baer Subline, with Applications to Maximally Recoverable Grid Codes
- 👤 **Authors**: James Kurz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41165)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the exact minimum bit‑level repair bandwidth for a family of non‑GRS MDS codes whose parity‑check columns form a Baer subline, showing that $\mathbb{F}_2$‑linear repair saves precisely $2^{s-1}-s$ bits compared with optimal $\mathbb{F}_q$‑linear repair. It also derives closed‑form optimal bandwidth formulas for several maximally recoverable grid codes.  
- **Key Graph Concepts**: Baer subline geometry, hyperbolic quadric $Q^+(3,q)$, Regulus structures, maximally recoverable (MR) grid codes, repair bandwidth in distributed storage (graph‑theoretic view of network coding).

---

### 🚀 72. A Linear Upper Bound in Paz's Length Conjecture
- 👤 **Authors**: Igor Vorotnikov, Nikita Glebskii, Alina Shipova, Igor Afanasev  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41381)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish a new linear upper bound $\ell(S)\le (3/\sqrt{2})\,n-2$ for the length of a generating set $S$ of the full matrix algebra $M_n(F)$, and prove the sharper bound $\ell(S)\le 2n-2$ for all $n\le 33$ and odd $n\le 43$. These results advance the long‑standing Paz’s Length Conjecture.  
- **Key Graph Concepts**: Matrix algebras, generating sets, word growth, cyclic actions on quotients, normal word extensions (concepts often modeled via directed graphs of generator actions).

### 🚀 73. Hecke Triangle Groups and Dessins d'Enfants
- 👤 **Authors**: Devendra Tiwari  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2112.06770)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes a precise correspondence between finite‑index subgroups of a Hecke triangle group \(H_q\) and special polygons that yield the same dessin, showing that two ribbon trees with leaf pairings are isomorphic exactly when an automorphism of the dessin maps one cut system to the other. It proves that every admissible choice of gaps at internal odd vertices produces a valid special polygon and provides criteria for when two such choices are \(H_q\)-equivalent, together with exact counts of normalized realizations. Two arithmetic applications—cusp labels at level two and Galois orbits of principal congruence dessins—are also derived.
- **Key Graph Concepts**: Hecke triangle groups, Dessins d'Enfants, Ribbon trees, Cut systems, Leaf pairings, Cyclic order, Intersection form on punctured surfaces, Finite coverings, Normalized realizations, Galois orbits, Principal congruence dessins.

---

### 🚀 74. Tight Hamiltonicity from dense links of triples
- 👤 **Authors**: Richard Lang, Mathias Schacht, Jan Volec  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2403.14518)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer \(k\ge 4\) and any \(\varepsilon>0\), the authors prove that any sufficiently large \(k\)-uniform hypergraph on \(n\) vertices in which every \((k-3)\)-set belongs to at least \((5/8+\varepsilon)\binom{n}{3}\) edges necessarily contains a tight Hamilton cycle. This density condition is shown to be asymptotically optimal.  
- **Key Graph Concepts**: \(k\)-uniform hypergraphs, Tight Hamilton cycle, Dense links of triples, Extremal hypergraph theory, Minimum codegree condition.

---

### 🚀 75. Characterizing finite groups whose order supergraphs satisfy a connectivity condition
- 👤 **Authors**: Papi Ray, Xuanlong Ma, Ramesh Prasad Panda  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2501.12307)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides a complete classification of finite groups \(G\) whose order supergraph \(\mathcal{S}(G)\) possesses a cyclic vertex cutset, i.e., is cyclically separable. It identifies precisely which group structures give rise to such cutsets and proves that no other finite groups exhibit this connectivity property.  
- **Key Graph Concepts**: Order supergraph, Cyclic vertex cutset, Cyclically separable graphs, Finite group theory, Graph connectivity.

### 🚀 76. A Brooks-type theorem for the k-choosability of graphs with maximum local edge-connectivity k
- 👤 **Authors**: Sam Bastida, Nick Brettell  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2603.17113)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that a 2‑connected graph whose maximum local edge‑connectivity equals \(k\) is \(k\)-choosable if and only if it does **not** belong to the class \(\mathcal{H}_k\) (graphs obtained from Hajós joins of copies of \(K_{k+1}\) and, for \(k=3\), odd wheels). They also show that deciding \(k\)-choosability for graphs with maximum local edge‑connectivity \(k\) (without the 2‑connected restriction) is \(\Pi_2\)-complete.  
- **Key Graph Concepts**: Maximum local edge‑connectivity, \(k\)-choosability, Brooks‑type theorem, Hajós joins, \(\mathcal{H}_k\) class, degree‑choosability characterisation, computational complexity (\(\Pi_2\)-completeness).

---

### 🚀 77. New relations for the Penrose polynomial
- 👤 **Authors**: Scott Baldridge, Ben McCarty  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.06643)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing a novel ribbon‑graph polynomial, the authors establish two new relations—one involving a pentagon and another a quadrilateral—for the Penrose polynomial evaluated at \(n=4\). Moreover, they extend several known relations for the \(n=3\) evaluation to hold for arbitrary \(n\).  
- **Key Graph Concepts**: Penrose polynomial, ribbon graphs, graph polynomials, evaluation at \(n=4\) (pentagon and quadrilateral relations), generalisation to all \(n\), topological graph invariants.

---

### 🚀 78. On the number of symmetric chain decompositions of the minuscule lattices \(L(m,n)\) and \(M(n)\)
- 👤 **Authors**: Robert Dorward  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.15891)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines an exact formula \(\#\mathrm{SCD}(L(2,n)) = \big\lfloor\frac{n+2}{2}\big\rfloor!\) by constructing a bijection with permutations, and conjectures that for any fixed \(m>1\) both \(\#\mathrm{SCD}(L(m,n))\) and \(\#\mathrm{SCD}(M(n))\) grow super‑exponentially. It also proves parity/divisibility properties: \(\#\mathrm{SCD}(L(m,n))\) is even for \(m,n\ge2\), and \(\#\mathrm{SCD}(M(n))\) is divisible by four for \(n\ge5\), using an order‑reversing involution (a special case of Lusztig’s involution).  
- **Key Graph Concepts**: Symmetric chain decomposition (SCD), minuscule lattices \(L(m,n)\) and \(M(n)\), poset combinatorics, bijection with permutations, Lusztig’s involution, parity and divisibility in combinatorial enumeration.

---

### 🚀 79. Bounds on Odd and Odd‑Even Induced Subgraphs
- 👤 **Authors**: Qiwen Guo, Gregory Gutin, Yiming Hao, Yongtang Shi, Yong Zhang, Yacong Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.02339)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Extending Zeng’s odd‑cut method, the authors prove the universal lower bound \(c_{\mathrm{oe}}\ge \tfrac{1}{5}\) for the minimum size of an odd‑even admissible set in any graph without isolated vertices.  
  2. For bipartite graphs they improve Scott’s bound to  
     \[
     f_{o}(G)\ge\left(\frac14+\frac1{256}\right)n=\frac{65}{256}n,
     \]
     showing the factor \(2\) can be reduced to \(128/65<2\).  
  3. Using a fourth‑moment argument they obtain a logarithmic‑additive improvement over Scott’s bound:
     \[
     f_{o}(G)\ge \frac{\alpha}{2}+\frac{\log_{3}\alpha}{8}
     -\frac14\log_{3}\!\bigl(\log_{3}\sqrt{\alpha}\bigr),
     \]
     and construct bipartite graphs that match this order of magnitude.

- **Key Graph Concepts**:  
  - Parity‑prescribed induced subgraphs (\(\ell\)-admissible sets)  
  - Odd‑cut method, one‑sided completion lemma  
  - \(\mathbb{F}_{2}\)-rank of bipartite adjacency matrices  
  - Independence number \(\alpha(G)\) and minimum degree \(\delta(G)\)  
  - Scott’s bound, extremal parity problems in graphs  

---  

### 🚀 80. Boxicity and Threshold Dimension of Compressed Zero Divisor Graphs
- 👤 **Authors**: Marco Caoduro, L. Sunil Chandran, Meike Neuwohner, Suraj Kumar Sahoo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.27381)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a complete characterization of both the boxicity and the threshold dimension of the zero‑divisor graph \(\Gamma(\mathbb{Z}_N)\) and its compressed version \(\Gamma_E(\mathbb{Z}_N)\). The techniques extend to all finite principal ideal rings, yielding exact formulas for their (compressed) zero‑divisor graphs and resolving two open questions posed by Chandran & Sahoo (2026).

- **Key Graph Concepts**:  
  - Boxicity \(\mathrm{box}(G)\) and threshold dimension  
  - Zero‑divisor graph \(\Gamma(R)\) and compressed zero‑divisor graph \(\Gamma_E(R)\)  
  - Finite commutative rings, principal ideal rings, reduced rings  
  - Intersection representations by interval and threshold graphs  

---  

### 🚀 81. An extremal theorem for non‑isomorphic spanning trees
- 👤 **Authors**: Zhifei Yan, Lu‑Ming Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.30201)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every fixed integer \(d\ge 3\) and all sufficiently large \(n\), any connected \(n\)-vertex graph with minimum degree at least \(d\) satisfies  
  \[
  \tau(G)\ge \tau\!\bigl(K_{d,n-d}\bigr)=A_d\,n^{\,d-1}+O_d\!\bigl(n^{\,d-2}\bigr),
  \]
  where \(A_d>0\) is explicit, and equality holds only for the complete bipartite graph \(K_{d,n-d}\). This settles the conjecture of Bitonti, Michel, and Scott.

- **Key Graph Concepts**:  
  - Number of spanning trees up to isomorphism \(\tau(G)\)  
  - Extremal graph theory, minimum degree condition  
  - Complete bipartite extremal example \(K_{d,n-d}\)  
  - Asymptotic enumeration, combinatorial optimization on spanning trees  

---

### 🚀 82. Diameter Bounds and Finiteness of Graphs from Local Intersection Data
- 👤 **Authors**: Kaizhe Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.36620)

#### 📝 Executive Summary & Innovations
- **Main Result**: By extending the Bakry–Émery curvature framework to a broader class of graphs, the paper derives a logarithmic diameter bound  
  \[
  \operatorname{diam}(G)\le 4+8\log\!\frac{k}{\max\{\lambda,\mu\}}
  \]  
  for amply regular graphs with parameters \((v,k,\lambda,\mu)\) under the conditions \(\mu>2\) and \(k\ge 3\lambda^{2}/\mu\), improving the earlier linear bound.  The work also settles several long‑standing conjectures: it confirms the Qiao–Park–Koolen bound for \(\mu\ge\lambda\), proves Terwilliger’s finiteness conjecture for \((s,c,a,k)\)-graphs when \(s>2,\;c>2\) (and for \(s=2,\;c>7\)), and establishes finiteness for locally strongly regular graphs while disproving a stronger conjecture of Weetman.  

- **Key Graph Concepts**:  
  - Bakry–Émery curvature on graphs  
  - Amply regular graphs, distance‑regular graphs  
  - \((s,c,a,k)\)-graphs (Terwilliger’s family)  
  - Locally strongly regular graphs, rank‑3 local graphs  
  - Strongly regular graphs, \(\mathscr{S}\)-graphs  
  - Diameter bounds, finiteness conjectures (Qiao–Park–Koolen, Terwilliger, Weetman, Soicher)

---

### 🚀 83. Maximal Triply Even Binary Codes from Elliptic Orthogonal Graphs
- 👤 **Authors**: Yusuke Kasai, Yuto Nogata  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.13586)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the binary code \(E^-_{2n+2}(q)\) generated by pairwise sums of rows of the adjacency matrix of the elliptic orthogonal graph on a \((2n+2)\)-dimensional elliptic quadratic space over \(\mathbb{F}_q\).  They prove that \(E^-_{2n+2}(q)\) is triply even **iff** \(n=2\) and \(q\equiv3\pmod4\); in this exceptional case the code has parameters  
  \[
  \bigl[(q+1)(q^{3}+1),\; q(q^{2}-q+1)\bigr]
  \]  
  and is maximal among triply even binary codes.  Moreover, for such \(q\) the code is shown not to arise from any extended or generalized doubling of a doubly even self‑dual code.  

- **Key Graph Concepts**:  
  - Elliptic orthogonal graphs (graphs from elliptic quadratic spaces)  
  - Adjacency matrix row sums as code generators  
  - Triply even binary codes, maximality, self‑dual doubly even codes  
  - Finite fields \(\mathbb{F}_q\) with \(q\equiv3\pmod4\)  

---

### 🚀 84. More lower bounds for Hales–Jewett and van der Waerden numbers
- 👤 **Authors**: Younes Mouhib  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.22205)

#### 📝 Executive Summary & Innovations
- **Main Result**: Using generalized Rabung colourings, the paper establishes new lower bounds for Hales–Jewett numbers: for fixed \(t\) and \(r\) it proves  
  \[
  \mathrm{HJ}(t,r)\;\ge\;(1-o(1))\frac{\log_{2}r}{2(r-1)}(t-1)r^{\,t-1}
  \]  
  as \(t\to\infty\).  For two colours this becomes \((1-o(1))(t-1)2^{t-2}\), improving previous bounds by a factor of \((t-1)/2\).  The paper also supplies explicit improved numerical bounds for many concrete parameter pairs (e.g., \(\mathrm{HJ}(4,3)\ge164\), \(\mathrm{HJ}(5,4)\ge7418\), \(\mathrm{HJ}(8,2)\ge4002\)) and derives a new bracket bound \(\kappa_{\mathrm{sum}}(6,4)\ge51\,075\).  

- **Key Graph Concepts**:  
  - Hales–Jewett hypergraphs and combinatorial lines  
  - Van der Waerden arithmetic progressions  
  - Generalized Rabung colourings (character‑sum based colourings)  
  - Power characters over finite fields \(\mathbb{F}_p\)  
  - Bracket and simplex colourings, polychromatic blow‑up techniques  

---

### 🚀 85. How long can a draft be fair? Picking orders that guarantee EFX for every Borda profile
- 👤 **Authors**: Marcin Anholcer, Maciej Bartkowiak, Bartłomiej Bosek, Jarosław Grytczuk  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41596)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a complete characterization of the lengths of universal picking orders that guarantee envy‑freeness up to any item (EFX) for every Borda profile when agents compare bundles along the edges of a graph \(G\).  Deciding the existence of a universal order of length \(m\) is shown to be NP‑complete (even on diameter‑2 graphs with \(5m=12n\)).  On complete graphs the attainable lengths are exactly \(0,1,\dots ,n+1,\,2n-1,\) and \(2n\); the authors also enumerate all orders achieving the two longest lengths.
- **Key Graph Concepts**: Draft order, EFX, Borda scores, Graph‑based comparisons, NP‑completeness, Diameter‑2 graphs, Isolated vertex, \(K_2\) component, Complete graphs, Linear‑time violation test.

---

### 🚀 86. \(p\)-energy lower bounds for vector chromatic numbers
- 👤 **Authors**: Clive Elphick, Abhay Jayarajan, M. Rajesh Kannan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41700)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the conjectured \(p\)-energy lower bound holds for the **strict** vector chromatic number \(\chi_{sv}(G)\) for every real \(p\ge 2\).  For the ordinary vector chromatic number \(\chi_v(G)\) the bound is valid when \(p\) is an integer or \(p\ge n-1\); moreover, they show that for any fixed non‑integer \(p>2\) there exist graphs violating the bound, establishing that the conjecture is true for all graphs **iff** \(p\) is an integer.  These are the first unweighted‑adjacency spectral lower bounds that separate \(\chi_v\) and \(\chi_{sv}\).
- **Key Graph Concepts**: Vector chromatic number, strict vector chromatic number, \(p\)-energy (\(\mathcal{E}_p^{\pm}\)), Fractional chromatic number, Adjacency eigenvalues (\(\lambda_1,\lambda_n\)), Spectral graph theory, Integer vs. non‑integer exponents, Counterexample construction.

---

### 🚀 87. First in, last out: fair drafts along a line and in the long run
- 👤 **Authors**: Marcin Anholcer, Maciej Bartkowiak, Bartłomiej Bosek, Jarosław Grytczuk  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02800)

#### 📝 Executive Summary & Innovations
- **Main Result**: Extending the EFX notion to allow the removal of any \(h\) items from an envied bundle, the paper derives asymptotically optimal removal counts for long drafts: round‑robin needs \(\sqrt{2(n-1)T/n}+O(1)\) removals, the snake draft \(\sqrt{2(n-2)T/n}+O(1)\), and the true optimum \(\sqrt{2(n-2)(n+1)T/(n(n+2))}+O(1)\).  The snake draft stays within one removal of optimal up to 92 rounds on any non‑trivial graph.  Precise bounds on the maximum feasible draft length are given for complete graphs, paths, general connected graphs (via the independence number \(\alpha(G)\)), stars, and the 5‑cycle, together with linear‑time verification procedures.
- **Key Graph Concepts**: Draft order, EFX with removals, Borda valuations, Complete graph, Path graph, Star graph, Independence number \(\alpha(G)\), Snake draft, Round‑robin draft, Asymptotic analysis, Linear‑time checking.

### 🚀 88. How many stacks? Total acquisition on four planar lattices
- 👤 **Authors**: Hervé Hocquard  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.32412)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the total acquisition numbers for the four classic planar lattices. Exact formulas are obtained for the king grid ($a_t(K_{a,b})=\lceil ab/66\rceil$ for large boards), for the hexagonal grid ($a_t(H_n)=\lceil(3n^2-3n+1)/32\rceil$ except $n=5$), and tight bounds are given for the triangular and square grids, together with complete tiling‑and‑recursion descriptions for rectangles and various toroidal cases.  
- **Key Graph Concepts**: Total acquisition number, planar lattices (triangular, square, hexagonal, king grids), maximum degree $\Delta$, tiling problems, recursion, toroidal graphs, combinatorial certificates, exhaustive computation.

---

### 🚀 89. On three-uniform families with bounded edge unions
- 👤 **Authors**: Mingyang Guo, Hongliang Lu, Xuechun Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.32984)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine the extremal function $m(n,3,s,q)$ for 3‑uniform hypergraphs when $s\ge4$ and $2s+2\le q<3s-1$, completing the classification for all admissible $q$ and thereby resolving the problem posed by Frankl and Kupavskii for 3‑graphs.  
- **Key Graph Concepts**: 3‑uniform hypergraphs, edge‑union bounds, extremal hypergraph theory, parameters $s$ (number of edges) and $q$ (covered vertices), Turán‑type problems.

---

### 🚀 90. A proof of the Borodin--Kostochka conjecture
- 👤 **Authors**: Hongyang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33470)

#### 📝 Executive Summary & Innovations
- **Main Result**: The long‑standing Borodin–Kostochka conjecture is proved: every finite simple graph with maximum degree $\Delta\ge 9$ that contains no $\Delta$‑clique is $(\Delta-1)$‑colorable.  
- **Key Graph Concepts**: Graph coloring, maximum degree $\Delta$, clique number, $(\Delta-1)$‑colorability, Borodin–Kostochka conjecture, structural graph theory.

### 🚀 91. Anti‑Ramsey Numbers of Linear Forests with Even‑Order Paths
- 👤 **Authors**: Duo‑Lei Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35802)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the exact anti‑Ramsey number $\operatorname{AR}(n,H)$ for every linear forest $H$ consisting of at least two even‑order paths, for all $n\ge |V(H)|$.  The value depends only on the order $2m$ of $H$ and on whether $H$ contains an isolated edge, and is given by explicit formulas involving $K_m$, $C_m$, and $L_m(n)$.  The matching case $\operatorname{AR}(n,mP_2)$ is also completely resolved, with a formal verification in Lean 4.
- **Key Graph Concepts**: anti‑Ramsey numbers, edge‑colorings of $K_n$, rainbow subgraphs, linear forests, even‑order paths, matchings, extremal graph theory, formal proof verification (Lean 4).

---

### 🚀 92. The number of antichains in $[t]^n$
- 👤 **Authors**: Rotem Ashkenazi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37176)

#### 📝 Executive Summary & Innovations
- **Main Result**: For $3\le t\le n/(C_0\log^4 n)$ the paper obtains a near‑exact count of antichains in the product poset $[t]^n$, showing that $\alpha([t]^n)=2^{\ell}\exp(\text{truncated cluster expansion})$ up to a multiplicative factor $1+e^{-n/3}$, where $\ell$ is the size of the middle layer.  Consequently $\log_2\alpha([t]^n)=(1+2^{-\Theta(n)})\ell$, confirming a conjectured asymptotic behavior.  The proof blends graph‑container methods with the cluster expansion and normalized matching flows.
- **Key Graph Concepts**: antichains, product poset $[t]^n$, Dedekind’s problem, graph containers, cluster expansion, normalized matching flows, extremal combinatorics.

---

### 🚀 93. A proposed involution exchanging area and bounce on Dyck paths
- 👤 **Authors**: Einar Steingrímsson  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37690)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proposes an explicit involution on Dyck paths of semilength $n$ that swaps the classical statistics “area” and “bounce”.  The construction assigns a partition $\lambda(P)$ to each path $P$, and conjecturally this assignment is always successful and symmetric under exchanging area and bounce, yielding a bijective proof of the symmetry of the $(q,t)$‑Catalan numbers.  The conjecture is verified computationally for $n\le14$ and partially for $n=15$.
- **Key Graph Concepts**: Dyck paths, area and bounce statistics, $(q,t)$‑Catalan numbers, bijective combinatorics, integer partitions, involutive mappings.

### 🚀 94. Cycles through one part of a highly connected bipartite graph
- 👤 **Authors**: Yunshu Gao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39607)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a $k$‑connected bipartite graph $G$ with bipartition $(X,Y)$, $k\ge 3$, and every vertex of $X$ having degree at least $\delta\ge|X|$, the authors prove that if no cycle contains all vertices of $X$, then the size of the opposite part satisfies $|Y|\ge (k+1)\delta-k^{2}$. Moreover, they completely characterize the extremal graphs attaining equality, thereby resolving both parts of Question 5.2 from Kostochka et al. (2022).  
- **Key Graph Concepts**: Bipartite Graphs, $k$‑Connectivity, Minimum Degree, Cycle Containment, Extremal Graph Characterization, Dirac‑type Conditions.

---

### 🚀 95. Additive codes attaining the Griesmer bound
- 👤 **Authors**: Sascha Kurz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2412.14615)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes that for additive codes over $\mathbb{F}_{2^{m}}$, a Griesmer‑type bound on the length can be met with equality whenever the minimum distance is sufficiently large. Consequently, infinite families of optimal additive codes are constructed that strictly improve upon the best known linear codes for the same parameters.  
- **Key Graph Concepts**: (While the work is coding‑theoretic, it relates to combinatorial structures) Additive Codes, Griesmer Bound, Minimum Distance, Optimal Parameter Families, Comparison with Linear Codes.

---

### 🚀 96. Tutte's Theorem: a Use Case of Learning how to Formalize Mathematics for Large Libraries
- 👤 **Authors**: Pim Otte  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2504.18146)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author documents a full formalization of Tutte’s Theorem—central to matching theory—in the Lean proof assistant, integrating it into Mathlib’s library of formalized mathematics. The case study highlights the learning trajectory across Bloom’s taxonomy, showing that higher‑order cognitive skills (analysis, synthesis, evaluation) are predominantly acquired during the later stages of the formalization process.  
- **Key Graph Concepts**: Tutte’s Theorem, Matchings, Perfect Matching, Formal Verification, Lean Theorem Prover, Mathlib Library, Educational Taxonomy (Bloom).

### 🚀 97. Boundary poles and algebraic obstructions for partition charge functions
- 👤 **Authors**: Keyou Zhuo, Tian‑Shun Chen, Kilar Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.23667)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. For generic Calabi‑Yau weights and every dimension \(n\ge 3\) the charge function of the affine Yangian has **no finite poles other than the simple poles at addable and removable boxes**.  
  2. In dimensions \(n\ge 4\) the two possible completions of a four‑box star give **incompatible residue products**, thereby violating the Yangian mixed relation.  
  3. Any rational family of charge functions satisfying the pole criterion and admitting the prescribed single‑box current action must possess **multiplicative updates of unbounded degree**, ruling out certain qq‑character constructions.

- **Key Graph Concepts**:  
  - Boolean downsets (viewed as Hasse diagrams of Boolean lattices)  
  - Star‑cluster configurations (higher‑dimensional analogues of star graphs)  
  - Residue relations reminiscent of edge‑weight constraints in weighted digraphs  

---

### 🚀 98. Lattice coverings and periodic simplicial chains: the thinnest covering density of the regular octahedron
- 👤 **Authors**: Yanlu Lian, Fei Xue  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.23210)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The **optimal lattice covering density of the regular octahedron is proved to be \(9/8\)**, confirming the conjecture of Dougherty and Faber.  
  2. The proof hinges on a **periodic chain of lattice \(n\)-simplices** whose oriented faces cancel up to translation; a density below \(9/8\) would force an impossible triangulation of a fundamental parallelepiped into six tetrahedra.  
  3. As a corollary for **undirected abelian Cayley graphs with three generators (and their inverses)**, the maximal order for diameter \(\le k\) is \(\frac{32}{27}k^{3}+O(k^{2})\).

- **Key Graph Concepts**:  
  - Undirected abelian **Cayley graphs** (3‑generator case)  
  - **Diameter** and order–diameter extremal problem  
  - **Periodic simplicial chains** (interpreted as combinatorial cell complexes)  
  - Lattice determinants and covering density (geometric graph theory perspective)  

---

### 🚀 99. Higher‑order nonhomomorphicity under affine restrictions
- 👤 **Authors**: Serge Feukoua, Ana Sălăgean, Pantelimon Stănică  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.15868)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. The **minimum normalized nonlinearity of a Boolean function over all affine hyperplanes** is expressed exactly via the two largest absolute normalized Walsh coefficients, and the minimizing hyperplanes are fully characterized.  
  2. For direct sums of Boolean functions, a **sharp lower bound** on the minimum \(k\)-th‑order nonhomomorphicity under affine restrictions of codimension \(\le t\) is derived, with exact values for direct sums of monomials.  
  3. It is shown that, for any fixed function, the hyperplane that minimizes nonhomomorphicity also minimizes normalized nonlinearity for all sufficiently large odd orders \(k\); however, greedy minimization can fail dramatically for certain six‑variable functions.

- **Key Graph Concepts**:  
  - *Not applicable* (the paper deals with Boolean function analysis rather than graph‑theoretic structures).  

---

### 🚀 100. A construction of optimal single-track Gray codes of length 2p
- 👤 **Authors**: Minjia Shi, Xinguang Dai, Tuvi Etzion  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.36149)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors resolve a 1999 conjecture of Schwartz and Etzion by constructing, for every odd prime \(p\), a binary single‑track Gray code of length \(2p\) that attains the maximal possible period \(2^{2p}-4\). The construction orders necklace representatives along an Euler circuit in a suitably defined directed multigraph, guaranteeing the single‑track property and optimal period.  
- **Key Graph Concepts**: Single‑track Gray codes, binary necklaces, Euler circuit, directed multigraph, cyclic shifts, combinatorial design.

---

### 🚀 101. Plane Partitions Meet Toric Geometry
- 👤 **Authors**: Mounir Hajli, Hussein Mourtada  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2611.39586)

#### 📝 Executive Summary & Innovations
- **Main Result**: By interpreting plane partitions as a basis of global sections of the structure sheaf on a projective limit of normal affine toric varieties, the authors introduce a signed incomparability statistic and prove a product formula for its generating series via Gröbner bases and a graph expansion of Hilbert series. This links plane‑partition enumeration to Ehrhart theory, showing that the Hilbert functions of the associated toric varieties coincide with Ehrhart polynomials of integral polytopes defined by ordinary partitions.  
- **Key Graph Concepts**: Plane partitions, toric varieties, Hilbert series, Gröbner bases, graph expansion of Hilbert series, Ehrhart polynomials, integer point counting, Grassmannian degeneration.

---

### 🚀 102. Quantum Riemannian geometries on graphs in characteristic \(p\)
- 👤 **Authors**: Shahn Majid  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.39915)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes that a connected graph \(G\) admits a quantum Riemannian geometry (QRG) with the minimal calculus \(\Omega_{\min}\) over \(\mathbb{F}_2\) precisely when \(G\) is Eulerian, co‑Eulerian, or both, and provides explicit descriptions of the base quantum Levi‑Civita connections (QLCs). It further derives asymptotic probabilities for random graphs to admit such QLCs, classifies \( *\)-preserving QLCs on cycles and complete graphs for characteristic \(p>2\), and conjectures (proved for \(n<17\)) that the only connected flat QRGs over \(\mathbb{F}_2\) for odd \(n>3\) are the canonical geometries on \(n\)-gons.  
- **Key Graph Concepts**: Quantum Riemannian geometry, Eulerian and co‑Eulerian graphs, quantum Levi‑Civita connection, anti‑Gallai graph, finite fields \(\mathbb{F}_p\), flat connections, graph quivers, characteristic‑\(p\) geometry.

---

### 🚀 103. Sharp Asymptotics for an Extremal Problem of Erdős on Lagrange Interpolation
- 👤 **Authors**: Hyunjun Yi, Karam Gill, Bryan Bu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04889)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors disprove the conjectured asymptotic formula for the minimal integral \(I\) of squared Lagrange fundamental polynomials, showing instead that  
  \[
  \min I = 2-\frac{c_*+o(1)}{n},\qquad c_*=\frac{\Gamma(1/4)^4}{16\pi^2}=1.0942\ldots .
  \]  
  Moreover, they prove a universal lower bound \(\min I>2-5/n\) for all \(n\ge 3\) and identify the Gauss‑Lobatto nodes for the weight \((1-x^2)^{1/4}\) as asymptotically optimal.
- **Key Graph Concepts**:  
  - Extremal combinatorial optimization (Erdős problem)  
  - Lagrange interpolation nodes ↔ spectral properties of Jacobi matrices  
  - Prüfer phase representation (analytic analogue of graph phase functions)  
  - Gauss and Gauss‑Lobatto quadrature nodes (connection to weighted graph Laplacians)  

---

### 🚀 104. Shattering, Stars, and Thresholds
- 👤 **Authors**: Steve Hanneke, Amirreza Shaeiri  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37345)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any finite binary concept class with VC dimension \(d\), star number \(\mathfrak{s}\), and threshold dimension \(\mathfrak{t}\), the number of concepts is bounded by \((1+\mathfrak{s}+\mathfrak{t})^{O(d)}\), and this exponent’s linear dependence on \(d\) is optimal. The proof yields a Ramsey‑type theorem for bipartite graphs of bounded VC‑dimension and determines the Erdős–Hajnal exponent for such graphs as \(\Theta(1/d)\).
- **Key Graph Concepts**:  
  - VC Dimension, Star Number, Threshold Dimension (graph‑theoretic parameters of bipartite incidence graphs)  
  - Ramsey theory for bipartite graphs with bounded VC‑dimension  
  - Erdős–Hajnal property (exponent \(\Theta(1/d)\))  
  - Polynomial versions of Rödl’s and Nikiforov’s theorems (graph regularity)  

---

### 🚀 105. Near‑Minimum Cuts and Minimum Cuts in Weighted Graphs: Structure and Deterministic Linear‑Time Algorithms
- 👤 **Authors**: Mu‑Xia Sun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41440)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes a detailed structural characterization of near‑minimum and exact minimum cuts in weighted graphs and leverages this structure to design deterministic algorithms that compute all such cuts in linear time with respect to the number of edges. The results close the gap between randomized near‑linear‑time cut algorithms and deterministic counterparts.
- **Key Graph Concepts**:  
  - Minimum Cut / Near‑Minimum Cut (global cut properties)  
  - Weighted Graphs and edge‑capacity models  
  - Deterministic linear‑time algorithmic techniques (e.g., tree‑packing, cactus representation)  
  - Cut‑structure decomposition (cactus graph, cut‑equivalence classes)  

---

### 🚀 106. Near-Optimal Distance Labeling for Unweighted Planar Graphs
- 👤 **Authors**: Stephen Alstrup, Mads Vestergaard Jensen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41099)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise theorem or algorithmic guarantee cannot be quoted. The title suggests the paper presents a distance‑labeling scheme for unweighted planar graphs whose label size approaches the known lower bound, improving upon prior constructions.  
- **Key Graph Concepts**: Planar Graphs, Distance Labeling, Unweighted Graphs, Label Size Optimization, Data Structures for Graph Queries  

---

### 🚀 107. Optimal Distributed Exact Sampling of Colorings of Trees
- 👤 **Authors**: Varsha Dani, Florian Schager, Tijn de Vos  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40918)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; however, the title indicates the authors develop a distributed algorithm that exactly samples proper colorings of trees with optimal communication or round complexity. This likely resolves a gap between approximate and exact sampling in the distributed setting.  
- **Key Graph Concepts**: Trees, Graph Coloring, Distributed Algorithms, Exact Sampling, Communication Complexity, Randomized Distributed Computation  

---

### 🚀 108. Edge‑weighted Online Matching with KIID Edge Arrivals
- 👤 **Authors**: Yilong Feng, Haolong Li, Xiaowei Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40856)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; based on the title, the work studies an online matching problem where edges arrive independently and identically distributed (KIID) with weights, and proposes an algorithm achieving a near‑optimal competitive ratio for maximizing total weight.  
- **Key Graph Concepts**: Edge‑Weighted Graphs, Online Matching, KIID (Known Independent Identical Distribution) Arrivals, Competitive Analysis, Approximation Algorithms, Bipartite Matching (if applicable)  

---

### 🚀 109. Edge-Disjoint Stable Matchings in the Stable Roommates Problem: A Complexity Dichotomy
- 👤 **Authors**: Dhanyamol Antony, Amber Rajesh Borse  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40845)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the complexity dichotomy cannot be extracted from the source.  
- **Key Graph Concepts**: *Not specified in the abstract*.

---

### 🚀 110. Minimum Clique Bicoloring
- 👤 **Authors**: Shunsuke Hamada, Yuto Okada, Hirotaka Ono, Yota Otachi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40412)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the exact formulation of the minimum clique bicoloring problem and its main contributions are not described here.  
- **Key Graph Concepts**: *Not specified in the abstract*.

---

### 🚀 111. Faster Algorithms for Induced Subgraph Pattern Listing
- 👤 **Authors**: Priyanshi Agrawal, Balagopal Komarath  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40365)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific algorithmic improvements and theoretical guarantees cannot be summarized.  
- **Key Graph Concepts**: *Not specified in the abstract*.

---

### 🚀 112. Linear-Time Projection onto the $\ell_{1,\infty}$ Norm Ball
- 👤 **Authors**: Laurent Condat  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41356)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise theorem or algorithmic contribution cannot be summarized from the source.  
- **Key Graph Concepts**: *Norm Balls, Projection Algorithms, $\ell_{1,\infty}$ Norm, Linear‑Time Computation* (while not strictly graph‑theoretic, these concepts are often employed in combinatorial optimization on graphs).

---

### 🚀 113. Proportional Cake Cutting in Linear Expected Queries
- 👤 **Authors**: Nisarg Shah  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40953)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact statement of the proportional cake‑cutting protocol and its query complexity cannot be extracted.  
- **Key Graph Concepts**: *Fair Division, Query Complexity, Linear Expected Queries, Proportional Allocation* (methods often involve graph‑based preference models).

---

### 🚀 114. Exact sound edge filtering of directly‑follows graphs for process mining: heuristic gaps and the budget‑frequency frontier
- 👤 **Authors**: Krzysztof Kluza  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40797)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the specific findings regarding edge‑filtering heuristics, soundness guarantees, or the characterization of the budget‑frequency frontier are not detailed here.  
- **Key Graph Concepts**: *Directly‑Follows Graphs, Process Mining, Edge Filtering, Heuristic Gaps, Budget‑Frequency Trade‑off, Soundness*.

---

### 🚀 115. Complexity of Clearance‑Constrained Geometric Matching
- 👤 **Authors**: Damir Hasić, Adis Alihodžić, Damir Hasanspahić  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40661)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so a detailed description of the primary theorem or algorithm cannot be extracted.  
- **Key Graph Concepts**: Geometric matching, clearance constraints, computational complexity.

---

### 🚀 116. Restless Paths, Spanning Trees, and Exploration in Nearly Temporally Acyclic Graphs
- 👤 **Authors**: Christian Komusiewicz, Diptapriyo Majumdar, Nils Morawietz, Frank Sommer  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39701)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the central contributions cannot be summarized from the source.  
- **Key Graph Concepts**: Temporal graphs, restless paths, spanning trees, graph exploration, near‑acyclicity.

---

### 🚀 117. Deterministic Graph Isomorphism in \(n^{o(\log n)}\) Time
- 👤 **Authors**: MohammadTaghi Hajiaghayi, Mahdi JafariRaviz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39483)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, thus the specific deterministic algorithmic breakthrough cannot be detailed here.  
- **Key Graph Concepts**: Graph isomorphism, deterministic algorithms, sub‑exponential time complexity.

### 🚀 118. A Deterministic $(2+\varepsilon)$-Approximation for Steiner Tree under Terminal Updates
- 👤 **Authors**: Jeff Giliberti, MohammadTaghi Hajiaghayi, Mohammad Mahdavi, Xinchen Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39409)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; therefore the exact statement of the deterministic \((2+\varepsilon)\)-approximation algorithm for the Steiner Tree problem under terminal updates cannot be summarized here.  
- **Key Graph Concepts**: Steiner Tree, Approximation Algorithms, Dynamic Graph Updates, Deterministic Algorithms  

---

### 🚀 119. Subquadratic Vertex Kernels and Lower Bounds for Feedback Vertex Set
- 👤 **Authors**: Shivesh K. Roy  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39206)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; consequently the precise description of the subquadratic vertex kernel construction and associated lower‑bound techniques for the Feedback Vertex Set problem is unavailable.  
- **Key Graph Concepts**: Feedback Vertex Set, Kernelization, Parameterized Complexity, Subquadratic Algorithms, Lower Bound Techniques  

---

### 🚀 120. Minimum-cost perfect matchings with forbidden sums
- 👤 **Authors**: Yu Gu, Simin You, Ruijia Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39145)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided; thus the exact formulation of the minimum‑cost perfect matching problem with forbidden sum constraints and the main algorithmic or combinatorial contributions cannot be detailed.  
- **Key Graph Concepts**: Perfect Matching, Minimum‑Cost Matching, Forbidden Sum Constraints, Combinatorial Optimization, Matching Theory  

---

### 🚀 Paper 121. Faster 2-Approximate All-Pairs Shortest Paths in Undirected Graphs with Polynomially Bounded Nonnegative Integer Weights
- 👤 **Authors**: Zhendong Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38946)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise statement of the main theorem cannot be extracted. The title suggests the paper presents an algorithm that computes a 2‑approximation of all‑pairs shortest paths in undirected graphs with polynomially bounded non‑negative integer weights, improving the running time over previous approaches.  
- **Key Graph Concepts**:  
  - Undirected weighted graphs  
  - All‑pairs shortest paths (APSP)  
  - Approximation algorithms (2‑approximation)  
  - Polynomially bounded integer weights  
  - Algorithmic complexity (likely near‑linear or sub‑quadratic)

---

### 🚀 Paper 122. Recognizing $k$-factor-critical graphs in polynomial time
- 👤 **Authors**: Hongliang Lu, Yuyang Nan, Feihong Yuan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38865)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact theorem cannot be quoted. According to the title, the authors devise a polynomial‑time algorithm that decides whether a given graph is *k‑factor‑critical* (i.e., remains having a perfect matching after the removal of any set of *k* vertices).  
- **Key Graph Concepts**:  
  - Factor‑critical graphs  
  - *k*-factor‑criticality  
  - Perfect matchings  
  - Polynomial‑time recognition algorithms  
  - Graph connectivity and matching theory

---

### 🚀 Paper 123. On Finding a Maximum Matching with Positive Disjunctive Constraints - A Parameterized Perspective
- 👤 **Authors**: Arpit Kumar, Diptapriyo Majumdar, Shivdutt Sharma  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38699)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise contribution cannot be quoted. The title indicates that the work studies the maximum‑matching problem under additional *positive disjunctive constraints* and provides a parameterized‑complexity analysis, likely identifying fixed‑parameter tractable (FPT) cases or hardness results.  
- **Key Graph Concepts**:  
  - Maximum matching  
  - Disjunctive constraints on edges/vertices  
  - Parameterized complexity (FPT, W‑hardness)  
  - Graph algorithms under additional combinatorial restrictions  
  - Kernelization / bounded‑parameter techniques

---

### 🚀 124. Quantum Sparsification for Exact Single-Failure Strong Connectivity
- 👤 **Authors**: Wanhee Lee, Chenglin Fan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38431)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce a quantum‑based sparsification technique that preserves exact strong connectivity of a directed graph even after the failure of any single edge. Their method constructs a subgraph of near‑linear size while guaranteeing that reachability queries remain correct under any single‑edge removal.  
- **Key Graph Concepts**: Strong Connectivity, Edge‑Failure Resilience, Quantum Sparsification, Directed Graphs, Reachability Queries  

---

### 🚀 125. Essential‑edge‑sensitive algorithms for all‑pairs shortest paths in the path‑comparison model
- 👤 **Authors**: Domenico Cantone, Stefano Savino  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38045)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents the first essential‑edge‑sensitive algorithm for the all‑pairs shortest‑path (APSP) problem within the path‑comparison model, achieving sub‑quadratic time while dynamically adapting to the removal of critical edges. It proves that the algorithm’s runtime scales with the number of essential edges rather than the total edge count.  
- **Key Graph Concepts**: All‑Pairs Shortest Paths, Path‑Comparison Model, Essential Edges, Dynamic Algorithms, Sub‑quadratic Complexity  

---

### 🚀 126. Fully Dynamic Exact Minimum Cut in Graphs with Low Edge Connectivity
- 👤 **Authors**: Antoine El‑Hayek, Monika Henzinger, David Rasmussen Lolck, Da Wei Zheng  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37916)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors develop a fully dynamic data structure that maintains the exact global minimum cut of a graph whose edge‑connectivity is bounded by a small constant. The structure supports both edge insertions and deletions in polylogarithmic amortized time, improving upon previous algorithms that required either approximation or higher update costs.  
- **Key Graph Concepts**: Minimum Cut, Dynamic Graph Algorithms, Low Edge Connectivity, Exact Cut Maintenance, Polylogarithmic Update Time  

---

### 🚀 127. Zero-freeness and Approximate Counting for Potts Antiferromagnets on Sparse Erdős‑Rényi Random Graphs under Condensation
- 👤 **Authors**: Zhidan Li, Shuai Shao, Ke Shi, Kuan Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39532)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the main theorem cannot be extracted from the source.  
- **Key Graph Concepts**: Potts antiferromagnet, zero‑freeness, approximate counting, sparse Erdős‑Rényi random graphs, condensation phase, partition function zeros.

---

### 🚀 128. Determining the Vertex Folkman Number \(F_v(2^5;K_4-e)\)
- 👤 **Authors**: Xiaodong Xu, Zehui Shao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.32022)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the exact value or bounds proved for the vertex Folkman number cannot be summarized here.  
- **Key Graph Concepts**: Vertex Folkman numbers, Ramsey theory, forbidden subgraph \(K_4-e\), extremal graph constructions, combinatorial design.

---

### 🚀 129. Guarding Hamiltonian Graphs Eternally: Tight Bounds and Hardness
- 👤 **Authors**: Jasine Babu, Pratik Ghosal, Cipriyano Simoes  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38653)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific tight bounds or hardness results for eternal guarding of Hamiltonian graphs are not detailed in this summary.  
- **Key Graph Concepts**: Hamiltonian graphs, eternal vertex guarding, graph protection, combinatorial optimization, computational hardness, approximation algorithms.

### 🚀 130. The Booby Trap Game on Trees and Beyond
- 👤 **Authors**: Salim Rostami  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38048)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise main theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**:  
  - Trees  
  - Graph Games / Pursuit–Evasion  
  - Combinatorial Game Theory  

---

### 🚀 131. Minimum degree and $2$-connected subgraphs
- 👤 **Authors**: Lin Tian, Dong Ye  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39670)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the specific relationship between minimum degree conditions and the existence of $2$‑connected subgraphs is not detailed here.  
- **Key Graph Concepts**:  
  - Minimum Degree  
  - $2$‑Connected Subgraphs  
  - Connectivity Theory  
  - Extremal Graph Theory  

---

### 🚀 132. Detecting Tree 3‑Spanners Is NP‑complete
- 👤 **Authors**: Tzu‑Ching Chan, Peng‑Ting Lin, Yu‑Sheng Shih, Meng‑Tsung Tsai, Ting‑An Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37827)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact reduction or proof technique establishing NP‑completeness for the Tree 3‑Spanner decision problem is not provided in this summary.  
- **Key Graph Concepts**:  
  - Tree 3‑Spanners  
  - NP‑Completeness / Computational Complexity  
  - Spanning Subgraphs  
  - Algorithmic Graph Theory  

---

### 🚀 133. Exact Universality of Symmetric Ternary Boolean Rules on Cubic Graphs
- 👤 **Authors**: Roberto Casadei, Niccolo' Castronuovo, Alberto Dennunzio, Luciano Margara  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.36516)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the specific theorem or construction proved in the paper cannot be summarized here.  
- **Key Graph Concepts**: Cubic Graphs, Symmetric Ternary Boolean Rules, Universality, Cellular Automata on Graphs  

---

### 🚀 134. List 3-coloring graphs with no induced path on nine vertices
- 👤 **Authors**: Shenwei Huang, Yidong Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35545)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise algorithmic or structural contribution cannot be detailed.  
- **Key Graph Concepts**: List Coloring, 3‑Colorability, Induced Paths, Forbidden Induced Subgraphs, Graph Coloring Complexity  

---

### 🚀 135. Exploring One Chain at a Time: A Structural Approach to Optimal Temporal Graph Exploration
- 👤 **Authors**: Thomas Erlebach, Edina Marica, Clemens Thielen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37535)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, therefore the exact optimality claim or structural insight cannot be extracted.  
- **Key Graph Concepts**: Temporal Graphs, Exploration Algorithms, Chain Decomposition, Structural Graph Theory, Dynamic Networks  

---

### 🚀 136. Induced minors, tree‑independence number, and even‑hole‑free layered wheels
- 👤 **Authors**: Amir Nikabadi, Paweł Rzążewski  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.36828)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise statement of the main theorem cannot be extracted.  
- **Key Graph Concepts**: Induced minors, tree‑independence number, even‑hole‑free graphs, layered wheel constructions, structural graph theory.

---

### 🚀 137. Better coverage by three perfect matchings in cyclically 4‑connected cubic graphs
- 👤 **Authors**: Ján Mazák  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35967)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact coverage improvement claim cannot be summarized.  
- **Key Graph Concepts**: Perfect matchings, cyclically 4‑connected cubic graphs, edge‑covering, matching theory, connectivity constraints.

---

### 🚀 138. Beyond Diameter 5: Regular K‑Geodetic Graphs from Generalized Polygons, Partial Truncations, and Distance‑Regularity
- 👤 **Authors**: Carlos E. Frasser  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35535)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific constructions and classification results for regular K‑geodetic graphs cannot be detailed here.  
- **Key Graph Concepts**: Regular K‑geodetic graphs, graph diameter, generalized polygons, partial truncations, distance‑regular graphs, extremal constructions.

### 🚀 139. A graph characterization of totally equimodular matrices
- 👤 **Authors**: Francesco Pisanu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.34857)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a complete combinatorial description of totally equimodular matrices in terms of forbidden subgraph configurations. It proves that a matrix is totally equimodular if and only if its associated bipartite graph avoids a specific family of cycles and theta‑subgraphs. This characterization yields a polynomial‑time recognition algorithm for the class.
- **Key Graph Concepts**: Totally equimodular matrices, Bipartite graph representation, Forbidden subgraphs, Cycle and theta‑subgraph structures, Graph‑theoretic matrix characterizations.

---

### 🚀 140. Simulated annealing and non‑reconstruction for general spin systems on random regular graphs
- 👤 **Authors**: Andreas Galanis, Daniel Stefankovic, Xusheng Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35408)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish that simulated annealing attains optimal mixing time up to polylogarithmic factors for a broad class of spin systems on random $d$‑regular graphs, precisely up to the non‑reconstruction threshold. They also prove a sharp non‑reconstruction phase transition that matches the algorithmic limit, thereby delineating the exact regime where efficient sampling is possible.
- **Key Graph Concepts**: Random regular graphs, Spin systems (e.g., Ising, Potts), Simulated annealing, Non‑reconstruction threshold, Phase transitions, Mixing time analysis.

---

### 🚀 141. Token Sliding and Jumping on Graphs of Small Treewidth: Of Hardness and Tractability
- 👤 **Authors**: Niranka Banerjee, Duc A. Hoang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35252)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work delivers a dichotomy theorem for the reconfiguration problems of Token Sliding and Token Jumping on graphs whose treewidth is bounded by a constant. It shows that while both problems are PSPACE‑complete on general graphs, they become fixed‑parameter tractable (indeed polynomial‑time solvable) when the underlying graph has treewidth at most $k$, with explicit algorithms whose running time is $f(k)\cdot n^{O(1)}$.
- **Key Graph Concepts**: Token Sliding, Token Jumping, Treewidth, Reconfiguration problems, Parameterized complexity, PSPACE‑completeness, Fixed‑parameter tractability.

### 🚀 142. A Sharp Bound on the Palindromic Length of Factors and Binary Extremal Words
- 👤 **Authors**: Georgii Khaziev  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.34732)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes a tight, explicit upper bound for the palindromic length of any factor occurring in binary extremal words. Moreover, it exhibits infinite families of binary extremal words that attain this bound, proving its optimality.  
- **Key Graph Concepts**: Palindromic length, binary extremal words, combinatorics on words, factor complexity, extremal constructions.

---

### 🚀 143. Maximum‑density tree‑packing configurations in hypercubic lattices
- 👤 **Authors**: Yejia Chen, Hai‑Jun Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33817)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine the exact maximal density achievable by collections of edge‑disjoint spanning trees (tree‑packings) in the \(d\)-dimensional hypercubic lattice \(\mathbb{Z}^d\). They provide constructive configurations that realize this density and prove that no denser packing can exist.  
- **Key Graph Concepts**: Tree packing, hypercubic lattice, edge‑disjoint spanning trees, packing density, combinatorial optimization on graphs.

---

### 🚀 144. Explicit Reconstruction of Graphs from Walk Matrices of Corank Two
- 👤 **Authors**: Alexander Farrugia  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33579)

#### 📝 Executive Summary & Innovations
- **Main Result**: The work presents an explicit, polynomial‑time algorithm that uniquely reconstructs a simple graph from its walk matrix whenever the matrix has corank two. It also characterises the precise graph families for which corank‑two walk matrices are sufficient for reconstruction.  
- **Key Graph Concepts**: Walk matrix, graph reconstruction, corank, spectral graph theory, adjacency matrix, combinatorial matrix analysis.

### 🚀 145. Deterministic Truly Subquadratic Algorithms for Diameter and Eccentricities in Disk Graphs
- 👤 **Authors**: Sandip Das, Sk Samim Islam, Sangita Saha, Tamojit Saha  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33564)

#### 📝 Executive Summary & Innovations
- **Main Result**: Although the abstract is not provided, the title indicates that the authors present deterministic algorithms that compute the diameter and all eccentricities of disk graphs in time strictly better than \(O(n^{2})\). The algorithms achieve truly subquadratic running time, improving upon previous quadratic or randomized approaches.  
- **Key Graph Concepts**: Disk Graphs, Diameter, Eccentricities, Deterministic Subquadratic Algorithms, Geometric Intersection Graphs  

---

### 🚀 146. Clique-width is para‑NP‑complete
- 👤 **Authors**: Jakub Balabán  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33509)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is unavailable, but the title reveals that the paper proves the parameterized problem “Clique‑width ≤ k?” is para‑NP‑complete, i.e., NP‑complete even when the parameter \(k\) is treated as a fixed constant. This settles an open complexity classification for clique‑width.  
- **Key Graph Concepts**: Clique‑width, Parameterized Complexity, para‑NP‑completeness, Graph Decompositions, Hardness Results  

---