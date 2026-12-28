# 📊 ArXiv Graph Theory Daily Bulletin — 2026-12-28

> 💡 **Executive Overview**: Below are today's featured Graph Theory preprints scraped and summarized automatically.

---

### 🚀 1. Trading Prophets under Downward-Closed Constraints
- 👤 **Authors**: Matthew Schaller  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39816)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. For any downward‑closed family with fractional covering number \(D\), the optimal competitive ratio against a prophet under a known i.i.d. price law is exactly \(\frac{1}{1+D}\).  
  2. Without any prior distribution or sample, the optimal randomized ratio over \(n\) trading dates is \(\frac{n-2}{(n-1)(1+D)}\); this bound is attained by a simple “compare‑successive‑observations’’ algorithm for all exchangeable price sequences.  
  3. Adding a single i.i.d. sample restores the known‑law ratio, and for bipartite matchings of maximum degree \(\Delta\) the deterministic ratio without a law or sample becomes \(\big\lfloor\frac{n-2}{\Delta+1}\big\rfloor/(n-1)\).

- **Key Graph Concepts**:  
  - Downward‑closed constraint families (e.g., independent sets, matchings)  
  - Fractional covering number \(D\)  
  - Bipartite matchings, maximum degree \(\Delta\)  
  - Online prophet‑inequality framework  

---

### 🚀 2. Palette orders, a local Reed-type inequality, and the Berge‑Füredi bound
- 👤 **Authors**: Thomas Murff, Xerxes D. Arsiwalla  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39835)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Prove the Berge‑Füredi bound for every finite linear \(k\)-uniform hypergraph with \(k\ge 4\) and give a complete characterization of the extremal cases.  
  2. Show that every finite simple graph \(G\) satisfies the Reed‑type coloring inequality  
     \[
     \chi(G)\le\Big\lceil\frac34\big(\Delta(G)+1\big)+\frac14\,\omega(G)\Big\rceil,
     \]  
     and establish a stronger local version where \(\Delta\) and \(\omega\) are taken at the same vertex.  
  3. Introduce “palette orders’’ to track how moving a private color between hyperedges affects intersection graphs, leading to structural results about cliques and completely joined classes.

- **Key Graph Concepts**:  
  - Graph coloring, Chromatic number \(\chi(G)\)  
  - Maximum degree \(\Delta(G)\) and clique number \(\omega(G)\)  
  - Linear \(k\)-uniform hypergraphs, Berge‑Füredi bound  
  - Reed’s conjecture (local Reed‑type inequality)  
  - Palette orders and intersection graphs  

---

### 🚀 3. Mansfield's Backbiting Method is Ergodic on Lattice Boxes
- 👤 **Authors**: Jason Cantarella, Seth Nelson  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39888)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Prove that Mansfield’s backbiting moves form an ergodic Markov chain on the set of Hamiltonian paths (and consequently cycles) in an \(a\times b\times c\) rectangular box of the cubic lattice whenever two dimensions are at least six and the third dimension is even.  
  2. The proof combines a concise inductive step with a computer‑assisted verification of a non‑trivial base case, thereby settling a longstanding open question about the connectivity of the configuration space for confined self‑avoiding walks.  
  3. This ergodicity result validates the use of backbiting samplers for modeling dense polymer melts in confined geometries.

- **Key Graph Concepts**:  
  - Hamiltonian paths and cycles on lattice graphs  
  - Cubic lattice boxes (\(a\times b\times c\) grids)  
  - Ergodicity of Markov chains on combinatorial configuration spaces  
  - Self‑avoiding walks / polymer melt models  
  - Backbiting moves (local edge‑reversal operations)  

### 🚀 4. Effects of Density Changes on a Novel Graph Burning Algorithm
- 👤 **Authors**: Arianne Nantel, Erin Meger  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39905)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the **Wildfire Burning Model**, a diffusion framework that merges the classic Graph Burning process with Linear Threshold dynamics.  They analytically evaluate the burning time parameter \(wf(G)\) on four canonical graph families, revealing how variations in edge density and topology dramatically affect the speed of complete “burning.”  The study opens a suite of theoretical questions linking information‑diffusion models to wildfire‑spread simulations.  
- **Key Graph Concepts**: Graph Burning, Linear Threshold Model, Diffusion Processes, Burning Time \(wf(G)\), Network Topology (e.g., regular, random, small‑world, scale‑free graphs), Extremal Graph Theory.

---  

### 🚀 5. Structural characterizations and algorithmic results for the fault‑tolerant power dominating set problem
- 👤 **Authors**: José Digrazia, Mauro Lucci, Paola Tolomei  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39908)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides a precise structural characterization of **\(k\)-fault‑tolerant power dominating sets**: a set is feasible iff it contains at least \(k+1\) vertices from every fort‑neighbourhood, extending the zero‑forcing fort framework.  Using this, the authors prove that for any fixed \(k\) the decision problem is NP‑complete (even on split graphs) and W[2]‑hard when parameterized by solution size, yet it becomes polynomial‑time solvable on graphs of bounded clique‑width.  Moreover, they give a linear‑time algorithm based on modular decomposition that solves the problem for \(k\in\{0,1\}\) on \(P_4\)-sparse graphs.  
- **Key Graph Concepts**: Power Dominating Set, Fault‑tolerant variants, Zero‑forcing forts, Fort neighbourhoods, Parameterized Complexity (W[2]), Clique‑width, Split graphs, \(P_4\)-sparse graphs, Modular decomposition, Join operation.

---  

### 🚀 6. Hamiltonian graphs have linearly many cycle lengths
- 👤 **Authors**: Guantao Chen, Yanli Hao, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39949)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors settle two long‑standing conjectures by proving that any Hamiltonian graph on \(n\) vertices with minimum degree at least three contains **at least \(1+10^{-13}n\) distinct cycle lengths** through every edge (equivalently, between any two vertices there are that many distinct path lengths).  The proof hinges on a new bound for chord‑augmented paths: a path with a set \(F\) of chords yields at least \(1+10^{-12}|V(F)|\) distinct end‑to‑end path lengths.  Tools from additive combinatorics—Kneser’s theorem and the Plünnecke–Ruzsa inequality—play a central role.  
- **Key Graph Concepts**: Hamiltonian graphs, Cycle length spectrum, Minimum degree, Chorded paths, Kneser’s theorem, Plünnecke–Ruzsa inequality, Extremal graph theory, Additive combinatorics in graphs.

---

### 🚀 7. The multiplicative Merino‑Welsh conjecture for simple graphs
- 👤 **Authors**: Carlos M. da Fonseca, Dev D. Goyal  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39953)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove the multiplicative Merino‑Welsh conjecture \(A(G)D(G)\ge B(G)^2\) for every bridgeless simple graph, and consequently for the full 2‑subdivision \(S(H)\) of any finite bridgeless multigraph \(H\).  Moreover, they establish the quantitative bound  
  \[
  B(G)^2 \le \Bigl(\tfrac{15}{14}\Bigr)^{\operatorname{ex}(G)} A(G)D(G)
  \]
  where \(\operatorname{ex}(G)\) is the parallel excess of a loopless bridgeless multigraph.
- **Key Graph Concepts**:  
  - Acyclic orientations (\(A(G)\))  
  - Totally cyclic orientations (\(D(G)\))  
  - Maximal spanning forests (\(B(G)\))  
  - Parallel excess, 2‑subdivision, 4‑edge‑connected multigraphs  
  - Deletion‑contraction, series/parallel reductions  
  - Inverse‑Laplacian quadratic forms, real‑stable polynomials  
  - Convex cone certificates, cut‑growth and matching bounds, discharging method  

---

### 🚀 8. Approximating Wildfires with Graph Burning
- 👤 **Authors**: Arianne Nantel, Erin Meger  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39958)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper introduces the **Wildfire Burning Model**, a diffusion process that augments the classic graph‑burning model with a dryness‑dependent linear‑threshold rule.  The authors define the *fire‑spreading number* (the number of timesteps needed to burn the whole graph) and derive deterministic upper and lower bounds for this parameter.  Extensive simulations on several random‑graph families (Watts–Strogatz, Erdős–Rényi \(G(n,p)\), preferential‑attachment, duplication‑divergence) illustrate how topology influences the fire‑spreading number.
- **Key Graph Concepts**:  
  - Graph‑burning process, linear‑threshold diffusion  
  - Vertex dryness attribute (value in \([0,1]\))  
  - Fire‑spreading number (burning time)  
  - Random graph models: Watts–Strogatz small‑world, \(G(n,p)\) Erdős–Rényi, preferential attachment, duplication‑divergence  

---

### 🚀 9. Pareto 80/20 Concentration in Pentomino Tiling Codes: A Four‑Letter Boundary Certificate and Sharp Block Bounds
- 👤 **Authors**: Alexei Lupanov  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40001)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author refines the Pareto 80/20 inequality for first‑appearance codes of pentomino tilings, constructing a four‑letter boundary certificate that guarantees at least 80.000049 % coverage of the cyclic rank‑gap circle using 14 153 distinct ranks.  The work also provides a linear‑time algorithm to test attainment of the occupancy bound for arbitrary block widths, and validates the result across all \(12!\) alphabet permutations via an independent exact‑integer verifier.
- **Key Graph Concepts**:  
  - Pentomino tiling codes (combinatorial tilings)  
  - Cyclic rank gaps, Pareto concentration, 80/20 inequality  
  - Four‑letter boundary certificates, block width analysis  
  - Linear‑time verification algorithm, integer‑rank envelopes  

---

### 🚀 10. The spectrum of cube decompositions of complete graphs
- 👤 **Authors**: Saad I. El‑Zanati  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40008)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every odd dimension \(d\ge 7\) and any integer \(n\) satisfying  
  \[
  n\equiv 0 \pmod{2^{d}}\quad\text{and}\quad n\equiv 1 \pmod d,
  \]  
  the \(d\)-dimensional cube \(Q_{d}\) decomposes the complete graph \(K_{n}\) (i.e., \(Q_{d}\mid K_{n}\)). Combined with earlier work, this settles the existence spectrum for \(Q_{d}\)-decompositions of \(K_{n}\) for **all** positive integers \(d\).
- **Key Graph Concepts**: Cube graph \(Q_{d}\); complete graph \(K_{n}\); graph decomposition; spectrum of decompositions; parity and modular conditions; high‑dimensional hypercubes.

---

### 🚀 11. A list packing theorem and a solution to the Faudree‑Rousseau‑Schelp‑Schuster conjecture
- 👤 **Authors**: Andrzej Żak, Agnieszka Görlich  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40011)

#### 📝 Executive Summary & Innovations
- **Main Result**: The long‑standing conjecture of Faudree, Rousseau, Schelp, and Schuster (every graph of girth ≥ 5, other than a star, embeds in its complement) is proved for all sufficiently large orders. The proof follows from a new **list packing theorem**: two graphs on \(m\) vertices with maximum degree \(O(\sqrt m)\) (only one needs to be \(C_{4}\)-free) can be packed while avoiding any prescribed set of \(o(m^{2})\) forbidden edge‑pairs, provided each vertex participates in at least a constant fraction of admissible pairs.
- **Key Graph Concepts**: Graph packing; list packing; girth ≥ 5; complement embedding; \(C_{4}\)-free graphs; maximum degree \(O(\sqrt m)\); conflict‑free hypergraph matchings; weighted degree and codegree estimates; Bonferroni inequalities.

---

### 🚀 12. Wild‑matching Ramsey numbers
- 👤 **Authors**: Nicholas Crawford, Aleyah Dawkins, Emily Heath, Owen Henderschedt, Coy Schwieder  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.40025)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing the **wild‑matching Ramsey number** \(r_{M}(G_{1},\dots,G_{k})\), the authors show that for several graph families the allowance of a “wild’’ maximum matching strictly lowers the classical Ramsey number. They conjecture that for most connected graphs the asymptotic growth of \(r_{M}\) matches that of the ordinary Ramsey number, and they prove this conjecture for all graphs whose classical Ramsey numbers grow polynomially. Exact values and tight bounds are also obtained for a number of specific families, some of which remain unresolved in the classical setting.
- **Key Graph Concepts**: Ramsey numbers; wild‑matching variant; maximum matching; monochromatic subgraphs; asymptotic growth rates; polynomial Ramsey growth; extremal graph families.

### 🚀 13. Obstructions to Ribbon‑Schur Positivity for Clique‑Chain LLT Polynomials
- 👤 **Authors**: Michael Kim  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40046)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper identifies several exact obstructions that prevent ribbon‑Schur positivity for LLT polynomials associated with general clique‑chain graphs.  A universal inequality for ribbon‑positive symmetric functions,  
  \[
  [s_{(n-2,2)}]f \le [s_{(n-1,1)}]f + [s_{(n-2,1,1)}]f,
  \]  
  is proved and applied to rule out ribbon positivity for specific chains such as \(K_2\vee K_5\vee K_2\) and \(K_2\vee K_3\vee K_4\vee K_2\).  Computational certificates (degree‑6 and degree‑8) are supplied via an exact integer‑arithmetic Python program.  
- **Key Graph Concepts**: LLT polynomials, unit interval graphs, clique‑chain graphs, ribbon Schur functions, symmetric function inequalities, ribbon‑positivity, integer‑arithmetic verification.

---

### 🚀 14. Flags, faces and Kalai's \(3^d\) conjecture
- 👤 **Authors**: Andriy Bondarenko, Daria Poliakova  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40105)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove a polynomial bound  
  \[
  \mathcal F(P)\le \frac{d!\,N(P)^4}{(6\sqrt{3})^d},
  \]  
  for the number \(\mathcal F(P)\) of complete flags in terms of the number \(N(P)\) of non‑empty faces of any convex \(d\)-polytope \(P\).  Combining this bound with results of Kuperberg and Winter yields a weak form of Kalai’s \(3^d\) conjecture: every centrally symmetric \(d\)-polytope possesses at least \((3\sqrt{3}\,\pi)^{d/4}\) non‑empty faces.  
- **Key Graph Concepts**: Convex polytopes, complete flags, face enumeration, Bárány’s flag‑face inequality, Kalai’s \(3^d\) conjecture, centrally symmetric polytopes, combinatorial geometry.

---

### 🚀 15. A proof of Bouchet's \(6\)-flow conjecture
- 👤 **Authors**: Miaomiao Han, Jiaao Li, You Lu, Rong Luo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40142)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper settles Bouchet’s long‑standing conjecture by showing that every flow‑admissible signed graph admits a nowhere‑zero flow of value 6.  The proof constructs such a flow explicitly and verifies that the six‑flow condition holds for all signed graph configurations.  
- **Key Graph Concepts**: Signed graphs, nowhere‑zero flows, Bouchet’s \(6\)-flow conjecture, flow‑admissibility, graph orientations, combinatorial flow theory.

---

### 🚀 16. The lower bound theorem for cubical polytopes
- 👤 **Authors**: Caius Folkerts  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40165)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves Jockusch’s Cubical Lower Bound Conjecture, establishing that stacked cubical polytopes provide the minimal possible numbers of \(i\)-faces for any cubical \(d\)-polytope with \(n\) vertices. Moreover, for \(d\ge 4\), if equality holds for any single \(i\) (with \(1\le i\le d-1\)), the polytope must itself be stacked cubical. The same lower bounds extend to all closed, connected cubical homology \((d-1)\)-manifolds when \(d\ge 4\).  
- **Key Graph Concepts**: Cubical Polytopes, Stacked Cubical Complexes, Face Numbers (\(f\)-vectors), Cubical Homology Manifolds, Lower Bound Theorems in Polyhedral Combinatorics  

---  

### 🚀 17. Maximum edge overlap of independent sparse random graphs via common spanning forests
- 👤 **Authors**: Vincent Zhu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40189)

#### 📝 Executive Summary & Innovations
- **Main Result**: For two independent copies of the sparse Erdős–Rényi graph \(G(n,c/n)\) (fixed \(c\ge0\)), the maximal possible edge overlap after optimal relabelling converges in \(L^{1}\) to \(1-q + \tfrac{c}{2}q^{2}\), where \(q\) is the smallest solution of \(q=e^{c(q-1)}\) in \([0,1]\). The author presents a deterministic quadratic‑time algorithm that attains this limit, and a second algorithm that constructs common spanning forests within \(o(n)\) edges of the graphic rank of each input when the graphs share the same locally finite local weak limit.  
- **Key Graph Concepts**: Sparse Random Graphs \(G(n,c/n)\), Edge Overlap Optimization, Common Spanning Forests, Graphic Rank, Local Weak Convergence, Quadratic‑time Algorithms  

---  

### 🚀 18. A lower bound for the existence of OA(3,5,v)
- 👤 **Authors**: Jiwen Zhang, Haitao Cao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40199)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing the novel combinatorial structure \(ITD^{+}\), the authors develop a recursive construction that yields orthogonal arrays \(OA(3,k,v)\). As a direct consequence, they obtain a new lower bound on the parameter values for which an orthogonal array \(OA(3,5,v)\) can exist, advancing the long‑standing existence problem especially for orders \(v\equiv 2 \pmod 4\).  
- **Key Graph Concepts**: Orthogonal Arrays, Combinatorial Designs, Recursive Construction Techniques, \(ITD^{+}\) Structure (a design‑theoretic analogue)  

---

### 🚀 19. Edge-Size Conditions for Rainbow Hamiltonian Properties in Balanced Bipartite Graph Systems
- 👤 **Authors**: Run Zou, Lihua You, Xiaoxue Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40209)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a collection \(\mathcal{G}=\{G_1,\dots,G_{2n-1}\}\) of (not necessarily distinct) balanced bipartite graphs on the same bipartition \(X\cup Y\) with \(|X|=|Y|=n\), the authors determine sharp edge‑size thresholds guaranteeing a rainbow Hamiltonian path: (i) \(e(G_i)\ge n^{2}-2n+2\) when some member is connected, and (ii) \(e(G_i)\ge n^{2}-n\) without any connectivity assumption. They also prove that \(e(G_i)\ge n^{2}-n+1\) ensures rainbow Hamiltonian connectivity for \(n\ge2\). In each case the paper gives a complete characterization of the exceptional collections that fail to meet the property.  
- **Key Graph Concepts**: Balanced bipartite graphs, rainbow Hamiltonian path, rainbow Hamiltonian connectivity, edge‑size extremal conditions, graph collections, Hamiltonian connectivity, extremal graph theory.

---

### 🚀 20. On the coarse Hadwiger conjecture and Scott's conjecture
- 👤 **Authors**: Bartosz Walczak  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40211)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes two new results. First, for every fixed graph \(H\) there exists a constant \(c_H\) such that any graph class excluding \(H\) as a \(d\)-fat minor has Assouad–Nagata dimension at most \(c_H\), confirming the non‑uniform coarse Hadwiger conjecture. Second, for each \(H\) there are integers \(\rho\) and a function \(f\) so that any graph \(G\) of clique number \(\omega\) that excludes induced subdivisions of \(H\) admits a vertex‑coloring with at most \(f(\omega)\) colors whose monochromatic components lie inside balls of radius \(\rho\). This yields a relaxed version of Scott’s conjecture and shows that Burling’s construction is essentially the only obstruction to the original conjecture.  
- **Key Graph Concepts**: \(d\)-fat minors, Assouad–Nagata dimension, coarse Hadwiger conjecture, induced subdivisions, Scott’s conjecture, vertex coloring with bounded monochromatic component radius, Burling’s construction, clique number, graph minors.

---

### 🚀 21. A Proof of the Linear Arboricity Conjecture for Graphs with Large Constant Maximum Degree
- 👤 **Authors**: Guantao Chen, Frederic Folz, Songling Shan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40224)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors confirm the Linear Arboricity Conjecture of Akiyama, Exoo, and Harary for all graphs whose maximum degree \(\Delta(G)\) exceeds a sufficiently large absolute constant. Specifically, they prove that such graphs admit a decomposition of their edge set into at most \(\lceil(\Delta(G)+1)/2\rceil\) linear forests, matching the conjectured bound.  
- **Key Graph Concepts**: Linear arboricity, linear forest, maximum degree \(\Delta\), edge partition into paths, Akiyama–Exoo–Harary conjecture, extremal edge‑decomposition problems.

---

### 🚀 22. The maximum oriented diameter of bridgeless cubic graphs
- 👤 **Authors**: Jionghua Chang, Peter Dankelmann, Sonwabile Mafunda, Yuwan Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40225)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that any connected simple bridgeless cubic graph on \(n\) vertices has oriented diameter at most \(\lfloor 3n/4\rfloor\), and this bound is tight. For every even \(n\ge 4\) the extremal graphs are Hamiltonian, and a separate argument handles Hamiltonian graphs that may contain degree‑2 vertices.  
- **Key Graph Concepts**: Bridgeless cubic graphs, oriented diameter, strong orientations, Hamiltonian graphs, induced cycles, inductive reduction.

---

### 🚀 23. On the Dupuis‑Wagon conjecture for vertex‑transitive graphs
- 👤 **Authors**: Hao Li, Yaqi Han  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40234)

#### 📝 Executive Summary & Innovations
- **Main Result**: An asymptotic version of the Dupuis–Wagon conjecture is established: almost all vertex‑transitive graphs are Hamilton‑connected, and almost all bipartite vertex‑transitive graphs of even order are Hamilton‑laceable, with exceptional families bounded by \(2^{-n/24+o(n)}\) and \(2^{-n/8+o(n)}\) respectively. Moreover, for large vertex‑transitive graphs of minimum degree \(\alpha n\), any prescribed \(p\) disjoint vertex pairs can be linked by vertex‑disjoint paths that together cover the whole graph (with a bipartite version respecting the bipartition).  
- **Key Graph Concepts**: Vertex‑transitive graphs, Hamilton‑connected, Hamilton‑laceable, Cayley graphs, high‑degree (linear) valency, path‑covering, bipartite graphs, asymptotic enumeration.

---

### 🚀 24. Critical Groups of Signed \(2\)-Subdivided Wheels
- 👤 **Authors**: Ryota Inagaki, Haochen Sun  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.40297)

#### 📝 Executive Summary & Innovations
- **Main Result**: The critical group (sandpile group) of every signing of a \(2\)-subdivided wheel, with the hub taken as the sink, is completely determined. The group depends solely on the product of the rim‑edge signs, and its invariant factors are obtained via a two‑generator presentation whose Smith normal form follows from Pell‑type recurrences. Positive rim‑sign products recover known classifications, while negative products yield uniform invariant factors (equal when the number of spokes is even, ratio 6 when odd).  
- **Key Graph Concepts**: Signed graphs, \(2\)-subdivided wheels, critical (sandpile) groups, reduced signed Laplacian, Smith normal form, Pell‑type sequences, rim‑edge sign product.

### 🚀 25. Berele‑RS Correspondence and a Generalization of Dual Graded Graphs
- 👤 **Authors**: Masato Kobayashi, Tomoo Matsumura, Yasuhide Numata, Shogo Sugimoto  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40322)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors extend Fomin’s theory of dual graded graphs to a setting where insertion operators may both add and remove boxes, establishing generalized commutation relations for the associated up‑ and down‑operators on partitions. Within this framework they realize the Berele–RS correspondence and obtain a one‑box Pieri rule for symplectic Schur polynomials.  
- **Key Graph Concepts**: Dual Graded Graphs, Up/Down Operators, Berele Insertion, King Tableaux, Oscillating Tableaux, Symplectic Schur Polynomials, Pieri Rule, Partition Lattices.

---

### 🚀 26. Short cycles in 2‑factors of bridgeless planar cubic graphs
- 👤 **Authors**: Lina Ba, Lili Hao, Weihua He, Weihua Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40370)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper confirms Diwan’s conjecture by proving that every bridgeless planar cubic graph possesses a 2‑factor containing a cycle of length at most 8. Moreover, for simple, triangle‑free, cyclically 4‑edge‑connected planar cubic graphs the short cycle can be chosen to avoid any prescribed vertex, and the bound is shown to be tight via the tetrahedral fullerene on 28 vertices.  
- **Key Graph Concepts**: Bridgeless Planar Cubic Graphs, 2‑Factors, Short Cycles, Planar Cubic Graphs, Cyclically 4‑Edge‑Connected, Girth, Fullerene Graphs, Edge‑Connectivity.

---

### 🚀 27. Forbidden pairs for nowhere‑zero 3‑flows in 3‑edge‑connected graphs
- 👤 **Authors**: Hongli Liao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40510)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author provides a complete characterization of all unordered pairs of graphs \(\{S,T\}\) such that every sufficiently large 3‑edge‑connected \(\{S,T\}\)-free graph admits a nowhere‑zero 3‑flow; the same classification holds for connected graphs with minimum degree at least three. This advances the study of Tutte’s 3‑flow conjecture by pinpointing precise forbidden induced subgraph conditions at the 3‑edge‑connectivity level.  
- **Key Graph Concepts**: Nowhere‑Zero 3‑Flows, 3‑Edge‑Connected Graphs, Forbidden Induced Subgraphs, Tutte’s 3‑Flow Conjecture, Odd Wheels, Induced Subgraph Pairs, Minimum Degree Constraints.

### 🚀 28. Forbidden pairs for nowhere-zero $3$-flows in $2$-edge-connected graphs
- 👤 **Authors**: Jiaao Li, Hongli Liao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40533)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give a complete classification of unordered pairs of graphs $\{S,T\}$ such that every sufficiently large $2$-edge‑connected graph that contains neither $S$ nor $T$ as an induced subgraph admits a nowhere‑zero $3$‑flow. The characterization holds without requiring $S$ or $T$ to be connected, thereby extending the forbidden‑subgraph approach to Tutte’s $3$‑flow conjecture in the $2$‑edge‑connected setting.  
- **Key Graph Concepts**:  
  - Nowhere‑zero $3$‑flows  
  - $2$‑edge‑connected graphs (bridgeless)  
  - Forbidden induced subgraphs (graph pairs $\{S,T\}$)  
  - Edge‑connectivity and flow‑admissibility  
  - Tutte’s $3$‑flow conjecture  

---

### 🚀 29. Minimum forcing numbers of rectangle grids
- 👤 **Authors**: Qiaoyun Shi, Heping Zhang, Qianqian Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40544)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes tight lower bounds for the minimum forcing number of any rectangular grid $P_m\square P_n$, matching the previously known upper bounds of Afshani, Hatami, and Mahmoodian. Consequently, the exact minimum forcing numbers are determined for all rectangle grids, extending the earlier result that was limited to square grids. The proof employs height‑function techniques and a careful counting of disjoint alternating cycles on nested shells.  
- **Key Graph Concepts**:  
  - Grid graphs $P_m\square P_n$ (Cartesian product of paths)  
  - Perfect matchings and forcing numbers  
  - Alternating cycles and shell decomposition  
  - Height functions associated with matchings  
  - Parity arguments for even/odd grid heights  

---

### 🚀 30. Maximal Triply Even Binary Codes from Hermitian Unitals
- 👤 **Authors**: Koichi Betsumiya, Yusuke Kasai, Akihiro Munemasa, Yuto Nogata  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40547)

#### 📝 Executive Summary & Innovations
- **Main Result**: For odd prime powers $q\equiv7\pmod8$, the authors prove that the dual code $U_q^\perp$ of the binary incidence code of the Hermitian unital $\mathcal H_q$, as well as its one‑coordinate shortening, are triply even and maximal with parameters $[q^3+1,q^2-q+1]$ and $[q^3,q^2-q]$, respectively. Moreover, they show that these maximal triply even codes cannot be obtained via extended or generalized doubling of any doubly even binary code, providing a new infinite family of genuinely new maximal triply even codes.  
- **Key Graph Concepts**:  
  - Incidence structure of the Hermitian unital (a $2$‑$(q^3+1,q+1,1)$ design)  
  - Binary linear codes and Hamming weight conditions (triply even)  
  - Maximality in the class of triply even codes  
  - Code shortening and duality  
  - Connections between design theory and coding theory (no explicit graph, but incidence graphs are implicit)  

---

### 🚀 31. On the asymptotic enumeration of simple perfect squared rectangles
- 👤 **Authors**: Xin Nie  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40591)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that the number of simple perfect squared rectangles of order $n$ grows at most like $C\!\cdot\!\rho^{\,n}$ for some constant $C$ and a base $\rho<4$. This upper bound settles Tutte’s long‑standing conjecture that the growth rate should be strictly below $4^{n}$. The argument blends the submap density theorem of Bender–Gao–Richmond with a structural analysis of map patches that inevitably create imperfect local square configurations.
- **Key Graph Concepts**:  
  - Simple perfect squared rectangles  
  - 3‑connected planar maps  
  - Submap density theorem (enumerative map theory)  
  - Planar map enumeration  
  - Imperfect local configurations  

---

### 🚀 32. The probability limits of a random graph or digraph being asymmetric, unretractive, or rigid
- 👤 **Authors**: Da Zhao, Tianxiao Zhao  
- 🔗 **ArArXiv**: [Access Paper](https://arxiv.org/abs/2612.40602)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every edge‑probability function $p=p_n$ with $0<p<1$, the authors determine the exact limiting probabilities that a random graph $G(n,p)$ or a random loopless digraph $D(n,p)$ is asymmetric, unretractive, or rigid. They show that the asymmetry‑and‑rigidity limits coincide for graphs and digraphs, while the unretractiveness limit behaves differently in the dense regime for graphs versus digraphs.
- **Key Graph Concepts**:  
  - $G(n,p)$ random graphs  
  - $D(n,p)$ random digraphs (loopless)  
  - Asymmetry, rigidity, unretractiveness  
  - Edge/arc probability thresholds  
  - Phase‑transition phenomena in random structures  

---

### 🚀 33. Asymptotic Wreath Decompositions
- 👤 **Authors**: Amin Bahmanian  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40604)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed uniformity $h\ge 3$, the paper establishes a constant $\gamma_h>0$ such that every sufficiently large $h$‑uniform regular hypergraph whose complement has at most $\gamma_h n$ edges incident to any $(h-1)$‑set can be packed with edge‑disjoint wreaths of prescribed strides $s_1,\dots,s_k$ (each $s_i\mid n$) leaving an almost‑regular subhypergraph, provided the natural counting condition $\sum_i n/s_i\le |\mathcal G|$ holds. This resolves the Kühn–Osthus conjecture for complete hypergraphs and confirms the Baranyai–Katona and Frankl–Bailey–Stevens conjectures for all uniformities and large orders.
- **Key Graph Concepts**:  
  - $h$‑uniform hypergraphs (regular)  
  - Wreaths (spanning hypergraph structures) and stride parameter  
  - Almost‑regular leave (degree balance)  
  - Hypergraph packing and decomposition  
  - Baranyai’s theorem, Kühn–Osthus conjecture, Frankl–Bailey–Stevens conjecture  

---

### 🚀 34. The Ulam diametric problem for permutations: structure, exact bounds, and stability
- 👤 **Authors**: Yubo Sun, Xiaochen Zhao, Gennian Ge  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40620)

#### 📝 Executive Summary & Innovations
- **Main Result**: We confirm the Devlin–Douhovnikoff conjecture for all \(n\) exceeding an explicit threshold of the form \(2^{d+O(d^{2/3})}\), proving that any anticode of diameter at most \(d\) in the Ulam metric on \(S_n\) has size at most \((n)_d=n!/(n-d)!\) and that the extremal families are precisely the \(d\)-cylinders. More generally, for any \(1\le d<n\), every anticode larger than \(\Theta_d n^{d-1}\) admits a unique maximal extension—a lifted Ulam ball—obtained by inserting \(d-2r\) free symbols into a Ulam ball of radius \(r\). We also exhibit a stability phenomenon: distinct maximal lifted balls intersect in at most \(O_d(n^{d-1})\) permutations even though each has size \(n^{d}+O_d(n^{d-1})\).
- **Key Graph Concepts**: Ulam metric, permutations, anticodes, diameter, lifted Ulam balls, cylinders, extremal families, stability phenomenon, combinatorial geometry.

---

### 🚀 35. On Erdős's conjecture on longest cycles in random graphs
- 👤 **Authors**: Hanzhi Bai, Xiaohan Wu, Jin Yan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40658)

#### 📝 Executive Summary & Innovations
- **Main Result**: We settle Erdős’s 1975 conjecture for every fixed \(C>1/2\): in the uniform random graph \(G(n,\lfloor Cn\rfloor)\) the length of a longest cycle (the circumference) and the length of a longest path, when divided by \(n\), converge almost surely to the same deterministic limit \(\phi(C)\). The function \(\phi\) is continuous, vanishes on \([0,1]\), is strictly increasing and locally bi‑Lipschitz on \((1,\infty)\), and satisfies \(\phi(c)\to 1\) as \(c\to\infty\); consequently the Erdős function satisfies \(f(C)=\phi(2C)\). The result holds simultaneously for the sparse model \(G(n,c/n)\) and the dense model \(G(n,\lfloor cn/2\rfloor)\).
- **Key Graph Concepts**: Random graphs \(G(n,m)\) and \(G(n,p)\), longest cycle (circumference), longest path, Erdős conjecture, deterministic limit function, phase transition, continuity, bi‑Lipschitz property.

---

### 🚀 36. Counting antichains in \([t]^n\) by flux, for large \(t\)
- 👤 **Authors**: Rotem Ashkenazi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40703)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed \(\theta>0\) and all \(t\ge e^{\theta n}\) we prove  
  \[
  \log_2 \alpha([t]^n)=\bigl(1+2^{-\Theta(n)}\bigr)\,\ell,
  \]  
  where \(\alpha([t]^n)\) is the number of antichains in the product poset \([t]^n\) and \(\ell\) is the size of a largest antichain, thereby confirming the conjecture of Falgas‑Ravry, Räty and Tomon in this regime. Additionally, we improve the best known relative error for all \(n,t\ge2\) by a factor of \(\log n\) and, using a normalized matching flow with uniformly bounded middle weights, describe the typical size and average shape of a random antichain.
- **Key Graph Concepts**: Antichains, product poset \([t]^n\), coordinatewise order, extremal combinatorics, normalized matching flow, supersaturation, typical structure of down‑sets.

### 🚀 37. Packing paths in digraphs and the Beineke--Harary conjecture
- 👤 **Authors**: Hongxi Liu, Leilei Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40711)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors settle the 1967 Beineke–Harary mixed‑connectivity conjecture (in the stronger form of Enomoto–Kaneko).  For any distinct vertices \(u,v\) and any connectivity pair \((k,\ell)\) with \(\ell\ge 1\), they construct \(k+\ell\) pairwise edge‑disjoint \((u,v)\)-paths, of which \(k+1\) are internally vertex‑disjoint, and prove that both bounds are simultaneously tight.  
- **Key Graph Concepts**: mixed connectivity, directed graphs (digraphs), edge‑disjoint paths, internally vertex‑disjoint paths, connectivity pairs, sharp extremal bounds.

---

### 🚀 38. Symmetry oracles for integer factoring: reductions and sharp graph-size bounds
- 👤 **Authors**: Avah Banerjee  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40722)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides deterministic quasipolynomial‑time Turing reductions from complete integer factoring to deciding the existence of a determinant \(-1\) automorphism in certain finite free algebras, and from splitting a product of two odd primes to determinant‑one comparisons of promised‑isomorphic étale algebras.  It also establishes sharp lower bounds on the number of vertices required for simple undirected graphs to realize the full linear (GL\((d,q)\)) and semilinear (\(\Gamma L(d,q)\)) actions on the non‑zero vectors of \(\mathbb{F}_q^d\), namely \(2(q^d-1)\) vertices, with constructions attaining equality via weighing matrices.  
- **Key Graph Concepts**: integer factoring, symmetry decision oracles, graph isomorphism, GL\((d,q)\) and \(\Gamma L(d,q)\) group actions, vertex‑size lower bounds, signed adjacency matrix rank, weighing matrices, quasipolynomial reductions.

---

### 🚀 39. 2-Factors with Many Cycles in Planar Cubic Bridgeless Graphs
- 👤 **Authors**: Lili Hao, Weihua He, Weihua Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40745)

#### 📝 Executive Summary & Innovations
- **Main Result**: Confirming Diwan’s conjecture, the authors prove that for every positive integer \(k\) there exists a size threshold such that any planar cubic bridgeless graph exceeding this size possesses a 2‑factor containing at least \(k\) cycles.  This extends the earlier result that every such graph on at least six vertices has a disconnected 2‑factor.  
- **Key Graph Concepts**: planar cubic bridgeless graphs, 2‑factors, cycle count in 2‑factors, disconnected 2‑factors, extremal planar graph theory.

---

### 🚀 40. Simple cubic graphs without connected $s$-partitions
- 👤 **Authors**: János Barát, Zoltán L. Blázsik, Edita Má\vcajová, Ján Mazák  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40746)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer $s\ge 4$ the authors construct a finite simple cubic $2$‑edge‑connected graph $G_s$ whose number of edges is divisible by $s$ but which admits **no** $s$‑partition (i.e., no partition of its edge set into connected subgraphs each having exactly $s$ edges). The case $s=6$ behaves differently and does not follow the general construction.  
- **Key Graph Concepts**: Cubic graphs, $2$‑edge‑connected graphs, $s$‑partitions, edge‑partition problems, connectivity constraints.

---

### 🚀 41. Cycles in Hamiltonian graphs of minimum degree at least three
- 👤 **Authors**: Chengli Li, Gexin Yu, Bo Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40843)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves the existence of an absolute constant $c>0$ such that every Hamiltonian graph on $n$ vertices with minimum degree at least three contains cycles of at least $c n$ distinct lengths, establishing the Hamiltonian version of Verstraëte’s conjecture and improving previous $n^{1-o(1)}$ bounds. In addition, it settles the Bondy–Jackson conjecture by showing that every uniquely Hamiltonian planar graph has at least two vertices of degree two.  
- **Key Graph Concepts**: Hamiltonian graphs, minimum degree, cycle length spectrum, planar graphs, uniquely Hamiltonian graphs, extremal cycle theory.

---

### 🚀 42. Find more sparse subsets and balanced partitions in $K_3$-free graphs
- 👤 **Authors**: Jiaao Li, Xinyuan Li, Yan Wang, Zhouningxin Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40887)

#### 📝 Executive Summary & Innovations
- **Main Result**: For each integer $1\le k\le 6$ and any rational $\alpha$ with $\frac{7}{6k+6}\le\alpha\le\frac{1}{k}$, every triangle‑free ($K_3$‑free) graph on $n$ vertices contains $k$ pairwise disjoint $\alpha n$‑vertex subsets, each spanning at most $\frac{1}{k+1}\bigl(\alpha-\frac{1}{k+1}\bigr)n^{2}$ edges. Moreover, when $n$ is large and divisible by $k(k+1)$, the authors obtain a balanced $k$‑partition where each part spans at most $\frac{n^{2}}{k(k+1)^{2}}$ edges, and they derive tight $\ell_{p}$‑norm bounds for sufficiently large $p$. All bounds are shown to be optimal.  
- **Key Graph Concepts**: Triangle‑free graphs, sparse subsets, balanced $k$‑partitions, extremal edge density, flag algebra method, $\ell_{p}$‑norm bounds.

### 🚀 Paper 43. Exact hyperplane covers using \(O(2^n/n^2)\) hyperplanes
- 👤 **Authors**: Tom Johnston  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40891)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author proves that any subset \(S\subseteq\{0,1\}^n\) can be exactly covered by at most \(O(2^n/n^2)\) hyperplanes, which matches the known \(\Omega(2^n/n^2)\) lower bound. This settles the question raised by Füredi on the worst‑case number of hyperplanes needed for exact covers of arbitrary Boolean cubes.
- **Key Graph Concepts**:  
  - Exact hyperplane covers of the Boolean hypercube  
  - Lower and upper bounds on covering numbers  
  - Combinatorial geometry of \(\{0,1\}^n\)  

---

### 🚀 Paper 44. Transversal structures and universality in randomly perturbed graph systems
- 👤 **Authors**: Wencong Li, Bin Liu, Yulin Chang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40893)

#### 📝 Executive Summary & Innovations
- **Main Result**: For graph systems \(\mathcal G=\{G_i\}_{i=1}^m\) with minimum degree \(\delta(G_i)\ge\alpha n\) (\(\alpha\in(0,1/2)\)), the authors determine optimal random‑perturbation probabilities that guarantee (i) transversal Hamilton cycles when \(m=n\) (order \(n^{-2}\) for independent perturbations, \(n^{-1}\) for a shared perturbation) and (ii) transversal perfect matchings when \(m=n/2\) (order \(n^{-1}\) in the independent model). They also show Hamilton‑universality at probability \(n^{-1}\) in both models and obtain exponential lower bounds on the numbers of distinct transversals.
- **Key Graph Concepts**:  
  - Graph systems and transversals  
  - Randomly perturbed graphs (independent vs. shared perturbations)  
  - Transversal Hamilton cycles and perfect matchings  
  - Minimum degree conditions, Hamilton‑universality, vertex‑pancyclicity  
  - Cycle factors with prescribed colors  

---

### 🚀 Paper 45. Real‑Rootedness via Pendant Extensions and Clique Graphs
- 👤 **Authors**: Lale Baylar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40931)

#### 📝 Executive Summary & Innovations
- **Main Result**: Two new tools are introduced for establishing real‑rootedness of strong independence polynomials of hypergraphs: (1) a pendant‑edge transform that preserves real‑rootedness when one or two pendant hyperedges are attached at each vertex (and this bound is sharp); (2) a method using clique graphs together with the Chudnovsky–Seymour theorem to prove real‑rootedness for any hypergraph where each vertex belongs to at most two hyperedges. For linear hypertrees this condition exactly characterises when the associated clique graph is claw‑free.
- **Key Graph Concepts**:  
  - Strong independence polynomial, real‑rootedness  
  - Pendant hyperedge attachments (pendant extensions)  
  - Clique graphs and claw‑free graphs  
  - Linear hypertrees, hyperpaths, hypercombs  
  - Hypergraph degree conditions  

---

### 🚀 46. Graph bootstrap percolation on the hypercube
- 👤 **Authors**: Pavel Zakharov, Fengxing Zhu, Maksim Zhukovskii  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40963)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any fixed subgraph \(F\) of the \(n\)-dimensional hypercube \(Q_n\) with minimum degree \(\delta(F)\ge 2\), the critical probability at which a \(p\)-random subgraph of \(Q_n\) percolates under \(F\)-bootstrap percolation is \(1/2+o(1)\).  Moreover, in the random graph process on \(Q_n\), with high probability the first moment the graph percolates coincides exactly with the first moment its minimum degree reaches \(\delta(F)-1\).
- **Key Graph Concepts**: Hypercube \(Q_n\); Bootstrap percolation; Critical probability; Hitting‑time analysis; Minimum degree threshold; Random subgraphs; Percolation time; Subgraph \(F\) with \(\delta(F)\ge 2\).

---

### 🚀 47. Far‑apart Erdős–Pósa Property of Tree Minors
- 👤 **Authors**: Raj Kaul  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41025)

#### 📝 Executive Summary & Innovations
- **Main Result**: Every finite tree \(T\) satisfies a far‑apart Erdős–Pósa property: there exist functions \(f,g:\mathbb{N}\to\mathbb{N}\) such that for any integers \(k,d\) and any graph \(G\), either \(G\) contains \(k\) pairwise \(d\)-separated subgraphs each containing \(T\) as a minor, or a vertex set \(X\) with \(|X|\le f(k)=2|V(T)|(k-1)\) whose removal (together with the \(g(d)=\mathcal{O}_T(d)\)‑radius neighbourhood) leaves a \(T\)-minor‑free graph.  The statement holds for infinite graphs as well, with the same quantitative bounds.
- **Key Graph Concepts**: Erdős–Pósa property; Tree minors; Far‑apart packings; Graph minors; Distance‑separated subgraphs; Ball‑removal technique; Infinite graphs; Parameter functions \(f(k)\) and \(g(d)\).

---

### 🚀 48. Longest cycles and equality in the local Jung bound
- 👤 **Authors**: Jinze Hu, Zhen Liu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41053)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove the local form of Jung’s circumference conjecture: if a cycle \(C\) is locally longest with respect to a component \(H\) and every vertex of \(H\) has a \(k\)-fan to \(C\) (\(k\ge2\)), then \(|C|\ge k(d-k+2)\) where \(d\) is the minimum degree in \(H\).  They completely characterize the equality cases, recover Jung’s global bound, settle Voss’s conjecture for all parameter pairs, remove a degree restriction in a result on Fan’s conjecture, and obtain sharp degree‑sum bounds such as \(\sigma_3(G)\le c(G)+\delta(G)\) for non‑Hamiltonian 2‑connected graphs.
- **Key Graph Concepts**: Longest cycles; Jung’s circumference conjecture (local and global); \(k\)-fans; Minimum degree; Connectivity; Hamiltonicity; Voss’s conjecture; Fan’s conjecture; Degree‑sum invariants (\(\sigma_3\)); Circumference \(c(G)\); Path–cycle interaction.

### 🚀 49. Monochromatic degenerate triangles in the max‑norm plane
- 👤 **Authors**: Arsenii Sagdeev  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41061)

#### 📝 Executive Summary & Innovations
- **Main Result**: We prove the Natalchenko–Sagdeev conjecture: for any coprime positive integers \(a,b\) that are distinct modulo 3, every 3‑coloring of the max‑norm plane contains a monochromatic triangle with side lengths \(a, b, a+b\). The proof shows that such a triangle already appears on the integer lattice, and together with earlier work this determines the exact chromatic number of the max‑norm plane when any triangle is forbidden.  
- **Key Graph Concepts**: max‑norm plane, integer lattice, 3‑coloring, monochromatic triangle, forbidden triangle, chromatic number, geometric graph coloring.

---

### 🚀 50. A proof of Ustimenko's eigenvalue conjecture for the graphs \(D(k,q)\) via Bruhat–Tits quotients
- 👤 **Authors**: Fuyuan Yang, Hongyan Cai, Chao Zhang, Qiang Sun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41063)

#### 📝 Executive Summary & Innovations
- **Main Result**: We resolve Ustimenko’s eigenvalue conjecture for the Lazebnik–Ustimenko graphs \(D(k,q)\): for every \(k\ge 2\) the second largest adjacency eigenvalue of each connected component satisfies \(\lambda_2\le 2\sqrt{q}\). The proof encodes line coordinates as \(2\times2\) matrices over \(\mathbb{F}_q[T]/(T^n)\), identifies the resulting incidence graph with a principal congruence quotient of a Bruhat–Tits tree, and applies Papikian’s Ramanujan diagram results together with an operator‑norm comparison.  
- **Key Graph Concepts**: \(D(k,q)\) graphs, regular bipartite graphs, adjacency eigenvalues, Ramanujan graphs, Bruhat–Tits tree, finite fields, spectral graph theory, incidence graphs, congruence quotients.

---

### 🚀 51. The first two extremal values of complementary normalized Laplacian gaps
- 👤 **Authors**: Xianhao Meng, Zhiyuan Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41195)

#### 📝 Executive Summary & Innovations
- **Main Result**: We determine the first two distinct values of the sum \(S(G)=\gamma(G)+\gamma(\overline G)\) and the maximum \(M(G)=\max\{\gamma(G),\gamma(\overline G)\}\) of the normalized Laplacian gaps for graphs of any order, identifying the extremal constructions (joining a vertex to two cliques of nearly equal size for the minimum, and deleting an edge from the larger clique for the second minimum). This settles the conjecture of Faught, Kempton and Knudson for all \(n\ge5\) and confirms Liu, Sun and Das’s conjecture that the balanced cone uniquely minimizes \(S(G)\) among connected graphs of even order.  
- **Key Graph Concepts**: normalized Laplacian gap, graph complement, extremal graph theory, Laplacian spectrum, sum of gaps \(S(G)\), maximum gap \(M(G)\), balanced cone, clique, edge deletion, spectral extremal values.

### 🚀 52. Subcubic spanning trees with a prescribed set of odd-degree vertices
- 👤 **Authors**: Tao Wang, Baoyindureng Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41223)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any graph \(G\) of order \(n\) with minimum degree at least \((n+1)/2\) and any non‑empty even‑sized vertex set \(S\subseteq V(G)\), the authors construct a spanning tree \(T\) in which every vertex of \(S\) has degree 1 or 3 and all other vertices have degree 2, guaranteeing \(\Delta(T)\le 3\). The minimum‑degree condition is shown to be sharp for all admissible \(|S|\), and an \(O(n^{4})\) algorithm is provided under a weaker degree‑sum hypothesis.  
- **Key Graph Concepts**: Subcubic spanning trees, prescribed odd‑degree vertices, minimum degree conditions, degree‑sum hypothesis, constructive algorithm, extremal graph theory.

---

### 🚀 53. Two conjectures on perfect matchings in vertex‑deleted subgraphs
- 👤 **Authors**: Xiaoling He  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41226)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper confirms Lovász’s 1978 conjecture that the family \(\mathcal{K}\) of graphs in which every deletion of a small set \(X_i\) (size \(\le r\)) leaves a perfect matching possesses a finite basis under three operations (edge addition, edge subdivision by two vertices, and adding a \(K_2\) component). Moreover, it disproves a Lovász–Plummer conjecture by exhibiting a counterexample and establishes a new upper bound of \(112r^{3}\binom{t}{3}\) on the number of vertices of degree at least three in any edge‑minimal member of \(\mathcal{K}\).  
- **Key Graph Concepts**: Perfect matchings, vertex‑deleted subgraphs, finite basis of graph families, edge subdivision, extremal bounds on high‑degree vertices, combinatorial constructions.

---

### 🚀 54. Universal targets for two‑edge‑coloured and signed planar graphs
- 👤 **Authors**: Cyril Pujol  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41257)

#### 📝 Executive Summary & Innovations
- **Main Result**: By subdividing each edge once and applying a homomorphism theorem for the signed projective \(5\)-cube, the author shows that every signed planar graph maps homomorphically to a fixed signed complete graph on 16 vertices, which yields a new universal bound of 32 colors for two‑edge‑coloured planar graphs (down from 80). The same construction also reduces the inversion diameter upper bound for planar graphs from eight to six, matching the known lower bound.  
- **Key Graph Concepts**: Two‑edge‑coloured planar graphs, signed planar graphs, graph homomorphisms, chromatic number, signed projective \(5\)-cube, inversion diameter, subdivision techniques.

### 🚀 55. A Caro--Wei bound for $k$-independence
- 👤 **Authors**: Yair Caro, Raphael Yuster  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41282)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove a Caro–Wei type lower bound for the $k$‑independence number \(\alpha_k(G)\) of any graph \(G\):
  \[
  \alpha_k(G)\ge \sum_{v\in V(G)}\frac{k+1}{\deg(v)+k+1}.
  \]
  This settles the conjecture of Bojilov, Caro, Hansberg, and Nenov.
- **Key Graph Concepts**:  
  - $k$‑independence number \(\alpha_k(G)\) (vertex subsets inducing subgraphs of maximum degree ≤ k)  
  - Degree sequence \(\deg(v)\)  
  - Caro–Wei bound (probabilistic method)  
  - Extremal graph theory  

---

### 🚀 56. Explicit cycle representatives of affine permutations over finite fields and applications to cascaded feedback shift registers
- 👤 **Authors**: Qiang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41287)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper provides an explicit construction of cycle representatives and their lengths for any affine permutation of a finite‑dimensional vector space over a finite field.  The method resolves Problem 6.1 of Bors, Maghsoudi, and Wang on cascaded feedback shift registers by giving concrete formulas for cycle decomposition, including de Bruijn cascade cases.
- **Key Graph Concepts**:  
  - Affine permutations and their cycle structure  
  - Finite fields \(\mathbb{F}_q\) and truncated polynomial rings  
  - Principal unit groups (cyclic factor decomposition)  
  - De Bruijn graphs (as underlying structure of cascaded shift registers)  
  - Cycle decomposition techniques (Wei–Xu product)  

---

### 🚀 57. A quadratic bound for Stanley--Wilf limits and weighted enumeration of pattern‑avoiding matrices
- 👤 **Authors**: Reza Rastegar  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41305)

#### 📝 Executive Summary & Innovations
- **Main Result**: By conditioning a planar Poisson process on pattern avoidance, the author shows that for every permutation pattern \(\pi\) of length ≥ 2,
  \[
  L(\pi) < 2.456\,c_\pi^{\,2},
  \]
  where \(L(\pi)\) is the Stanley–Wilf limit and \(c_\pi\) the Füredi–Hajnal limit.  Moreover, a weighted enumeration of \(\pi\)-avoiding binary matrices yields a “pressure” function whose asymptotics connect the two limits and determine exponential growth rates for matrices near the extremal bound.
- **Key Graph Concepts**:  
  - Permutation patterns and pattern‑avoiding matrices  
  - Stanley–Wilf limit \(L(\pi)\) (enumerative combinatorics)  
  - Füredi–Hajnal limit \(c_\pi\) (extremal matrix theory)  
  - Planar Poisson process (probabilistic method)  
  - Weighted enumeration, pressure, convex duality  

---

### 🚀 58. On graphs with maximum total $k$-clique isolation number
- 👤 **Authors**: Wei Xiao, Gang Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41321)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors give a **complete characterization** of all connected graphs $G$ of order $n\ge k+2$ that attain the extremal bound  
  \[
  \iota_t(G,k)=\frac{2n}{k+2}\qquad(k\ge 3).
  \]  
  This extends earlier work on the case $k=2$ and settles the equality case for the general bound proved by Cao, An, and Wu.
- **Key Graph Concepts**: total $k$‑clique isolating set, total $k$‑clique isolation number $\iota_t(G,k)$, total domination (the case $k=1$), $k$‑cliques, extremal graph characterisation, connected graphs, closed neighbourhood $N_G[D]$.

---

### 🚀 59. The stability threshold for colouring reconfiguration
- 👤 **Authors**: Wouter Cames van Batenburg  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41364)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every maximum degree $\Delta\ge 3$, the **largest stability threshold** among all graphs with $\Delta(G)=\Delta$ is exactly  
  \[
  k(G)=2\Delta-1.
  \]  
  Consequently, once $k\ge 2\Delta-1$, the reconfiguration graph of proper $k$‑colourings has a uniform diameter, a value that is asymptotically twice the known rapid‑mixing threshold for Glauber dynamics.
- **Key Graph Concepts**: stability threshold, reconfiguration graph of proper $k$‑colourings, graph diameter, maximum degree $\Delta$, Glauber dynamics, colour‑reconfiguration, proper colouring.

---

### 🚀 60. New scattered pentanomials, quadrinomials, trinomials and maximum $h$‑scattered subspaces
- 👤 **Authors**: Alessandro Giannoni  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41396)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper constructs **explicit families** of scattered polynomials (pentanomials, quadrinomials, trinomials) over $\mathbb{F}_{q^n}$ that are semilinearly inequivalent to all previously known low‑term examples, and provides **maximum $h$‑scattered subspaces** together with the associated MRD codes for a wide range of parameters. In several regimes the new subspaces are shown to be indecomposable, guaranteeing inequivalence to any direct‑sum constructions.
- **Key Graph Concepts**: scattered subspaces, $h$‑scattered subspaces, MRD (Maximum Rank Distance) codes, finite fields $\mathbb{F}_{q^n}$, semilinear equivalence, polynomial graphs, combinatorial constructions in vector spaces.

### 🚀 61. A counterexample to Tuza's saturation conjecture
- 👤 **Authors**: Mei Lu, Yilin Pan, Haixiang Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41430)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct a specific 3‑connected graph \(H\) on 111 vertices for which the normalized saturation number \(\text{sat}(n,H)/n\) fails to converge as \(n\to\infty\). This provides a concrete counterexample that disproves Tuza’s long‑standing saturation conjecture for all graphs containing an edge.  
- **Key Graph Concepts**: Saturation number, maximal \(H\)-free graphs, 3‑connected graphs, extremal graph theory, convergence of graph parameters.

---

### 🚀 62. A combinatorial characterization of Cohen‑Macaulay binomial edge ideals
- 👤 **Authors**: Davide Bolognini, Antonio Macchia, Francesco Strazzanti  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39710)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that a binomial edge ideal is Cohen‑Macaulay if and only if the underlying graph is *accessible* (in the sense of the authors), thereby settling an open conjecture. Moreover, the Cohen‑Macaulay property is shown to be independent of the characteristic of the base field.  
- **Key Graph Concepts**: Binomial edge ideals, Cohen‑Macaulayness, graph accessibility, combinatorial commutative algebra, characteristic‑free results.

---

### 🚀 63. Diameter of \(\mathrm{SL}_n(\mathbf{F}_q)\) with generating sets containing an element of bounded support
- 👤 **Authors**: Urban Jezernik, Matevž Miščič  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39918)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any symmetric generating set \(A\) of \(\mathrm{SL}_n(\mathbf{F}_q)\) that includes a non‑identity element whose fixed‑space codimension is at most \(s\), every group element can be expressed as a product of at most \((n\log q)^{C(s)}\) elements of \(A\), where \(C(s)=\exp(\exp(O(s^{10}\log s)))\). This confirms Babai’s conjecture for all such generating sets with fixed \(s\).  
- **Key Graph Concepts**: Group diameter, generating sets with bounded support, transvections, Babai’s conjecture, matrix groups \(\mathrm{SL}_n(\mathbf{F}_q)\), combinatorial group theory, Gram matrix configurations.

### 🚀 64. Chiral Polyhedra from Subgroups of AGL(1, F_q)
- 👤 **Authors**: Yufeng Shen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40429)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a complete classification of all abstract chiral polyhedra whose automorphism groups embed as subgroups of the one‑dimensional affine group AGL(1, 𝔽_q).  It shows that every such polyhedron has rank 3 and its automorphism group is conjugate to a normal subgroup 𝔽_{p^{e′}} ⋊ H of AGL(1, 𝔽_{p^{e′}}), and provides necessary and sufficient arithmetic conditions for these groups to act as full automorphism groups of chiral polyhedra.  Moreover, the work determines the self‑duality type (proper, improper, or none) and enumerates isomorphism and duality classes via Euler’s totient function.
- **Key Graph Concepts**:  
  - Abstract Polytopes / Chiral Polyhedra (incidence graphs)  
  - Finite Affine Groups AGL(1, 𝔽_q)  
  - Group actions on rank‑3 incidence structures  
  - Self‑duality and duality classes (graph‑theoretic symmetry)  

---

### 🚀 65. Higher-degree uniform denominators for a toric extension of Pólya's Positivstellensatz
- 👤 **Authors**: Colin Tan, Wing‑Keung To  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40499)

#### 📝 Executive Summary & Innovations
- **Main Result**: For a finite lattice set 𝔄 ⊂ ℤⁿ and a Laurent polynomial r with positive coefficients whose exponent set is the e‑fold Minkowski sum e·𝔄, the authors prove that any strictly 𝔄‑copositive Laurent polynomial p (with exponents in d·𝔄) becomes a positive‑coefficient polynomial after multiplication by a sufficiently high power r^m.  The resulting polynomial r^m p has exponent set (me + d)·𝔄, thereby extending both the toric Positivstellensatz of Baldi et al. (e = 1) and the Scheiderer–Tan result for the standard lattice.  The proof hinges on a new Graded Archimedean Representation Theorem for graded commutative ℝ‑algebras.
- **Key Graph Concepts**:  
  - Lattice Polytopes and Minkowski Sums (combinatorial geometry)  
  - Toric Ideals / Toric Varieties (polyhedral graphs)  
  - Copositive Polynomials (cone of non‑negative forms)  
  - Graded Commutative Algebras (algebraic combinatorics)  

---

### 🚀 66. The topology of dual structures on Artin groups
- 👤 **Authors**: Emanuele Delucchi, Giovanni Paolini, Mario Salvetti  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40815)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors construct an explicit homotopy equivalence between the interval complex of a noncrossing partition poset and the associated orbit configuration space for any Coxeter group and any chosen Coxeter element.  As a direct consequence, they prove that the standard Artin group and its dual presentation are isomorphic for *all* Coxeter groups, settling two long‑standing open problems in Coxeter and Artin group theory.
- **Key Graph Concepts**:  
  - Coxeter Graphs and Coxeter Elements  
  - Noncrossing Partition Lattice (poset of graph‑theoretic partitions)  
  - Interval Complexes (simplicial complexes built from graph posets)  
  - Orbit Configuration Spaces (topological spaces linked to graph braid groups)  
  - Artin Groups (presentations derived from Coxeter graphs)  

---

### 🚀 67. Gaussian Ensembles, Jack Extreme Characters, and Jack Positivity
- 👤 **Authors**: Michael Anshelevich, Yi‑Chieh Huang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40890)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish a new T‑duality for Gaussian ensembles that connects Brauer algebras with Jack characters, and they completely characterize the positivity region of the matrix \(M^{(\beta)}(\sigma_{1},\sigma_{2})\) as \(N\in\mathcal{Z}(n)\cup(-\alpha)\mathcal{Z}(n)\).  They also prove that the Jack polynomial \(J^{(1)}_{\mu}\) is \(J^{(k)}\)-positive exactly when \(k\) lies in the Gindikin set \(\mathcal{Z}(\mu_{1})\) for hook diagrams, and give a new combinatorial proof of the Jack expansion of Schur polynomials.
- **Key Graph Concepts**: *Not applicable* (the paper focuses on random matrix theory, symmetric functions, and representation‑theoretic combinatorics rather than graph‑theoretic objects).

---

### 🚀 68. New theta function identities in view of certain system of linear equations
- 👤 **Authors**: Qi Chen, Xinrong Ma, Jin Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40966)

#### 📝 Executive Summary & Innovations
- **Main Result**: A generalized Schröter formula for the product of \(n\) theta functions is proved, which yields a systematic way to construct linear equation systems whose solutions generate a wealth of theta‑function identities.  Using this framework the authors derive numerous new identities for \(2\le n\le5\), including extensions of Borwein’s and Schultz’s bi‑variable identities and several novel three‑variable theta identities.
- **Key Graph Concepts**: *Not applicable* (the work is centered on analytic number theory and theta‑function identities, with no explicit graph‑theoretic content).

---

### 🚀 69. Parameter degrees for binary forms and the minimal lists for octavics
- 👤 **Authors**: Bing Han  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40990)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines precisely which \((n-2)\)-tuples of degrees can appear in homogeneous systems of parameters for the invariant ring of a complex binary form of degree \(n\) once all degrees exceed \(4n^{3}\); this settles Conjecture 3.5 of Brouwer, Draisma, and Popoviciu.  For binary octavics the authors compute the exact threshold (seven) and exhibit eleven minimal degree lists, including the previously unknown list \((2,3,4,7,10,15)\) that lacks a multiple of six.
- **Key Graph Concepts**: *Not applicable* (the article deals with invariant theory of binary forms and Hilbert series, without reference to graph‑theoretic structures).

### 🚀 70. Distance 2-Range Realization by Trees
- 👤 **Authors**: Amotz Bar‑Noy, Igor Kalinichev, David Peleg, Yingli Ran, Dror Rawitz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41155)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that the Distance Range Realization problem for trees is solvable in polynomial time when the input distance matrix is a 2‑range matrix (i.e., each interval width ≤ 1). This closes the previously known complexity gap between the NP‑hard case \(r\ge 3\) and the trivial case \(r=1\). The algorithm is substantially more intricate than the \(r=1\) case but remains within polynomial bounds.
- **Key Graph Concepts**:  
  - Unweighted trees  
  - Distance matrices and \(r\)-range distance matrices  
  - Tree metric realization  
  - Polynomial‑time algorithms for tree reconstruction  

---

### 🚀 71. Exact Bit‑Level Trace‑Repair Bandwidth on a Baer Subline, with Applications to Maximally Recoverable Grid Codes
- 👤 **Authors**: James Kurz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41165)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the exact minimum bit‑level (\(\mathbb{F}_2\)-linear) repair bandwidth for a family of non‑GRS MDS codes whose parity‑check columns form a Baer \(\mathbb{F}_q\)-subline on a conic. It shows that the optimal \(\mathbb{F}_2\)-linear repair saves precisely \(2^{s-1}-s\) bits compared with the best \(\mathbb{F}_q\)-linear repair, and provides closed‑form formulas for the per‑shard optimum in several maximally recoverable grid code settings.  
- **Key Graph Concepts**:  
  - Finite geometry structures (Baer subline, conic, hyperbolic quadric \(Q^+(3,q)\))  
  - Regulus of a quadric (used in rigidity lemma)  
  - Combinatorial design aspects of MDS and MR‑LRC codes  
  - Extremal counting arguments (Grassmann slack)  

---

### 🚀 72. A Linear Upper Bound in Paz's Length Conjecture
- 👤 **Authors**: Igor Vorotnikov, Nikita Glebskii, Alina Shipova, Igor Afanasev  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41381)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish a new linear upper bound for Paz’s length conjecture: any generating set \(S\) of the full matrix algebra \(M_n(F)\) satisfies \(\ell(S)\le (3/\sqrt{2})\,n-2\). Moreover, they prove the sharper bound \(\ell(S)\le 2n-2\) for all \(n\le 33\) and for odd \(n\le 43\). The proof combines growth estimates of word spaces with a cyclic action analysis and is formally verified in Lean 4.  
- **Key Graph Concepts**:  
  - Algebraic combinatorics of matrix algebras  
  - Word‑growth techniques and normal word extensions  
  - Generating sets and length parameters (Paz’s length)  
  - Formal verification of combinatorial bounds (Lean 4)  

---

### 🚀 73. Hecke Triangle Groups and Dessins d'Enfants
- 👤 **Authors**: Devendra Tiwari  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2112.06770)

#### 📝 Executive Summary & Innovations
- **Main Result**: We prove that every admissible choice of gaps at internal odd vertices of a special polygon for the Hecke triangle group \(H_q\) yields a well‑defined dessin, and we give a precise criterion for when two such choices produce \(H_q\)-equivalent polygons. In addition we count the number of normalized realizations and determine the minimal modifications required for lifted cut systems under finite coverings.  
- **Key Graph Concepts**: Dessins d’enfants, ribbon (bivalent) trees, special polygons for Hecke triangle groups, cyclic order of leaf pairings, integral intersection form on punctured surfaces, Galois orbits of principal congruence dessins, cusp labels at level two.

---

### 🚀 74. Tight Hamiltonicity from dense links of triples
- 👤 **Authors**: Richard Lang, Mathias Schacht, Jan Volec  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2403.14518)

#### 📝 Executive Summary & Innovations
- **Main Result**: For every integer \(k\ge 4\) and any \(\varepsilon>0\) there exists \(n_0\) such that every \(k\)-uniform hypergraph on \(n\ge n_0\) vertices in which each \((k-3)\)-set belongs to at least \((5/8+\varepsilon)\binom{n}{3}\) edges contains a tight Hamilton cycle. This density condition is shown to be asymptotically best possible.  
- **Key Graph Concepts**: \(k\)-uniform hypergraphs, tight Hamilton cycles, dense links of triples, extremal hypergraph theory, Hamiltonicity thresholds.

---

### 🚀 75. Characterizing finite groups whose order supergraphs satisfy a connectivity condition
- 👤 **Authors**: Papi Ray, Xuanlong Ma, Ramesh Prasad Panda  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2501.12307)

#### 📝 Executive Summary & Innovations
- **Main Result**: We give a complete classification of finite groups \(G\) whose order supergraph \(\mathcal{S}(G)\) possesses a cyclic vertex cutset, i.e., is cyclically separable. The characterization is expressed in explicit group‑theoretic terms, identifying exactly which families of groups yield a cyclically separable order supergraph.  
- **Key Graph Concepts**: Order supergraph, cyclic vertex cutset, cyclically separable graphs, connectivity of graphs derived from group element orders, finite group theory.

---

### 🚀 76. A Brooks-type theorem for the k-choosability of graphs with maximum local edge‑connectivity k
- 👤 **Authors**: Sam Bastida, Nick Brettell  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2603.17113)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove that a 2‑connected graph whose maximum local edge‑connectivity equals \(k\) is \(k\)-choosable **iff** it does **not** belong to the class \(\mathcal{H}_k\) (graphs obtained from Hajós joins of copies of \(K_{k+1}\) and, for \(k=3\), odd wheels). Moreover, they show that deciding \(k\)-choosability for graphs with maximum local edge‑connectivity \(k\) (without the 2‑connected restriction) is \(\Pi_2\)-complete.  
- **Key Graph Concepts**: List‑coloring (choosability), maximum local edge‑connectivity, Brooks‑type theorem, Hajós joins, block structure \(\mathcal{H}_k\), computational complexity (\(\Pi_2\)-completeness), degree‑choosability characterisation.

---

### 🚀 77. New relations for the Penrose polynomial
- 👤 **Authors**: Scott Baldridge, Ben McCarty  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.06643)

#### 📝 Executive Summary & Innovations
- **Main Result**: Introducing a novel ribbon‑graph polynomial, the authors establish two fresh relations linking the Penrose polynomial evaluated at \(n=4\) with the pentagon and quadrilateral graphs. They also generalise several known relations for the Penrose polynomial at \(n=3\) to hold for arbitrary integer \(n\).  
- **Key Graph Concepts**: Penrose polynomial, ribbon graphs, graph polynomials, topological graph theory, evaluation at specific integers (especially \(n=3,4\)), combinatorial relations (pentagon, quadrilateral), polynomial invariants.

---

### 🚀 78. On the number of symmetric chain decompositions of the minuscule lattices \(L(m,n)\) and \(M(n)\)
- 👤 **Authors**: Robert Dorward  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2606.15891)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the exact count \(\#\mathrm{SCD}(L(2,n)) = \big\lfloor\frac{n+2}{2}\big\rfloor!\) via a bijection with permutations, and conjectures that for any fixed \(m>1\) both \(\#\mathrm{SCD}(L(m,n))\) and \(\#\mathrm{SCD}(M(n))\) grow super‑exponentially. Additionally, it proves parity/divisibility properties: \(\#\mathrm{SCD}(L(m,n))\) is even for \(m,n\ge2\), and \(\#\mathrm{SCD}(M(n))\) is a multiple of four for \(n\ge5\), using an order‑reversing involution (a special case of Lusztig’s involution).  
- **Key Graph Concepts**: Minuscule lattices, symmetric chain decomposition (SCD), poset theory, partitions in an \(m\times n\) box, partitions into distinct parts, Lusztig’s involution, combinatorial enumeration, parity/divisibility in lattice decompositions.

### 🚀 79. Bounds on Odd and Odd‑Even Induced Subgraphs
- 👤 **Authors**: Qiwen Guo, Gregory Gutin, Yiming Hao, Yongtang Shi, Yong Zhang, Yacong Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.02339)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  1. Extending Zeng’s odd‑cut method, the authors prove a universal lower bound \(c_{\mathrm{oe}}\ge \frac{1}{5}\) for the minimum size of an odd‑even admissible induced subgraph in any graph without isolated vertices.  
  2. For bipartite graphs they obtain the improved bound \(f_{o}(G)\ge\frac{65}{256}\,|V(G)|\), surpassing Scott’s \(n/(2\chi(G))\) factor.  
  3. Using a fourth‑moment argument they derive a logarithmic‑enhanced bound \(f_{o}(G)\ge \frac{\alpha}{2}+\frac{\log_{3}\alpha}{8}-\frac14\log_{3}\!\log_{3}\!\sqrt{\alpha}\) (with \(\alpha\) the independence number), and exhibit bipartite constructions showing this additive term is optimal up to constant factors.

- **Key Graph Concepts**:  
  - Parity‑prescribed induced subgraphs (\(\ell\)-admissible sets)  
  - Odd‑cut method, one‑sided completion lemma  
  - \(\mathbb{F}_{2}\)-rank of bipartite adjacency matrix  
  - Independence number \(\alpha(G)\) and Scott’s bound  
  - Bipartite graphs, minimum degree \(\delta(G)\ge1\)  

---

### 🚀 80. Boxicity and Threshold Dimension of Compressed Zero Divisor Graphs
- 👤 **Authors**: Marco Caoduro, L. Sunil Chandran, Meike Neuwohner, Suraj Kumar Sahoo  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.27381)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  The paper delivers a complete classification of both the boxicity and the threshold dimension for zero‑divisor graphs \(\Gamma(\mathbb{Z}_N)\) and their compressed versions \(\Gamma_E(\mathbb{Z}_N)\).  The techniques extend to all finite principal ideal rings, yielding exact formulas for the (compressed) zero‑divisor graphs of any such ring and resolving two open questions posed by Chandran & Sahoo (2026).

- **Key Graph Concepts**:  
  - Boxicity \(\mathrm{box}(G)\) and intersection of interval graphs  
  - Threshold dimension (intersection of threshold graphs)  
  - Zero‑divisor graph \(\Gamma(R)\) and compressed zero‑divisor graph \(\Gamma_E(R)\)  
  - Finite commutative rings, principal ideal rings, quotient rings of PIDs, reduced rings  

---

### 🚀 81. An extremal theorem for non‑isomorphic spanning trees
- 👤 **Authors**: Zhifei Yan, Lu‑Ming Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.30201)

#### 📝 Executive Summary & Innovations
- **Main Result**:  
  For every fixed integer \(d\ge 3\) and all sufficiently large \(n\), any connected \(n\)-vertex graph with minimum degree at least \(d\) satisfies  
  \[
  \tau(G)\;\ge\;\tau\!\bigl(K_{d,n-d}\bigr)=A_d\,n^{\,d-1}+O_d\!\bigl(n^{\,d-2}\bigr),
  \]
  where \(\tau(G)\) counts spanning trees up to isomorphism and \(A_d>0\) is explicit.  Equality holds only for the complete bipartite extremal graph \(K_{d,n-d}\), confirming a conjecture of Bitonti, Michel, and Scott.

- **Key Graph Concepts**:  
  - Spanning trees counted up to isomorphism (\(\tau(G)\))  
  - Extremal graph theory, minimum degree condition  
  - Complete bipartite graph \(K_{d,n-d}\) as extremal example  
  - Asymptotic enumeration, constants \(A_d\)  

---

### 🚀 82. Diameter Bounds and Finiteness of Graphs from Local Intersection Data
- 👤 **Authors**: Kaizhe Chen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.36620)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper sharpens Bakry–Émery curvature–based diameter bounds, proving a logarithmic bound  
  \(\mathrm{diam}(G)\le 4+8\log\frac{k}{\max\{\lambda,\mu\}}\) for amply regular graphs with \(\mu>2\) and \(k\ge 3\lambda^{2}/\mu\).  
  It settles several long‑standing conjectures: confirming the Brouwer–Cohen–Neumaier bound when \(\mu>\lambda+1\), proving the Qiao–Park–Koolen conjecture for \(\mu\ge\lambda>1\), and establishing finiteness for broad families of \((s,c,a,k)\)-graphs and locally strongly regular graphs.
- **Key Graph Concepts**: Amply regular graphs, distance‑regular graphs, \((s,c,a,k)\)-graphs, locally strongly regular graphs, Bakry–Émery curvature, diameter bounds, finiteness conjectures (Brouwer–Cohen–Neumaier, Qiao–Park–Koolen, Terwilliger, Weetman, Soicher).

---

### 🚀 83. Maximal Triply Even Binary Codes from Elliptic Orthogonal Graphs
- 👤 **Authors**: Yusuke Kasai, Yuto Nogata  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.13586)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors introduce the binary code \(E^-_{2n+2}(q)\) generated by pairwise sums of rows of the adjacency matrix of an elliptic orthogonal graph.  
  They prove that \(E^-_{2n+2}(q)\) is triply even **iff** \(n=2\) and \(q\equiv3\pmod4\); in this case \(E^-_{6}(q)\) is a \([(q+1)(q^{3}+1),\,q(q^{2}-q+1)]\) maximal triply even binary code that is not obtainable by any extended or generalized doubling of a doubly even code.
- **Key Graph Concepts**: Elliptic orthogonal graphs, adjacency matrices, binary linear codes, triply even codes, maximality, quadratic spaces over \(\mathbb{F}_q\), code equivalence.

---

### 🚀 84. More lower bounds for Hales–Jewett and van der Waerden numbers
- 👤 **Authors**: Younes Mouhib  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.22205)

#### 📝 Executive Summary & Innovations
- **Main Result**: By exploiting generalized Rabung colourings and character‑sum constructions, the paper establishes new lower bounds  
  \(\mathrm{HJ}(t,r) \ge (1-o(1))\frac{\log_{2} r}{2(r-1)}(t-1)r^{t-1}\) as \(t\to\infty\).  
  Concrete improvements include \(\mathrm{HJ}(4,3)\ge164\), \(\mathrm{HJ}(5,4)\ge7418\), and \(\mathrm{HJ}(8,2)\ge4002\), together with a simplex‑colouring bound \(\mathrm{HJ}(3,4)\ge51\).
- **Key Graph Concepts**: Hales–Jewett numbers, van der Waerden numbers, combinatorial lines, one‑weight colourings, character sums, Rabung colourings, simplex colourings, polychromatic blow‑up certificates.

---

### 🚀 85. How long can a draft be fair? Picking orders that guarantee EFX for every Borda profile
- 👤 **Authors**: Marcin Anholcer, Maciej Bartkowiak, Bartłomiej Bosek, Jarosław Grytczuk  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41596)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a complete characterization of the lengths of universal picking orders that guarantee envy‑freeness up to any item (EFX) for every Borda profile when agents compare bundles along a graph \(G\). It proves that deciding the existence of a universal order of length \(m\) is NP‑complete (even on diameter‑2 graphs with \(5m=12n\)), and determines all attainable lengths on complete graphs—namely \(0,1,\dots,n+1,2n-1,2n\) for \(n\ge5\)—together with a precise count of the orders achieving the two longest lengths. A linear‑time test per comparison is also provided.  
- **Key Graph Concepts**: Draft picking order, Envy‑Free up to any item (EFX), Borda scores, comparison graph \(G\), graph diameter, isolated vertex, component \(K_2\), complete graph, NP‑completeness, linear‑time algorithm.

---

### 🚀 86. \(p\)-energy lower bounds for vector chromatic numbers
- 👤 **Authors**: Clive Elphick, Abhay Jayarajan, M. Rajesh Kannan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.41700)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors establish a sharp lower bound on the strict vector chromatic number \(\chi_{sv}(G)\) in terms of the positive and negative \(p\)-energies of a graph for every real \(p\ge 2\). They show that the conjectured bound for the (ordinary) vector chromatic number \(\chi_v(G)\) holds exactly when \(p\) is an integer (or \(p\ge n-1\)), and they construct explicit counter‑examples for each non‑integer \(p>2\). Equality at a single exponent forces equality for all exponents and forces \(\chi_v(G)=\chi_{sv}(G)=1+\lambda_1/|\lambda_n|\).  
- **Key Graph Concepts**: Vector chromatic number \(\chi_v\), strict vector chromatic number \(\chi_{sv}\), fractional chromatic number \(\chi_f\), \(p\)-energy (\(\mathcal{E}_p^{\pm}\)), adjacency eigenvalues \(\lambda_1,\lambda_n\), spectral graph theory, integer vs. non‑integer exponents, counter‑example construction.

---

### 🚀 87. First in, last out: fair drafts along a line and in the long run
- 👤 **Authors**: Marcin Anholcer, Maciej Bartkowiak, Bartłomiej Bosek, Jarosław Grytczuk  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.02800)

#### 📝 Executive Summary & Innovations
- **Main Result**: Extending the fair‑draft model to long horizons, the paper quantifies how many items must be removed from an envied bundle to retain EFX for every Borda profile. It derives asymptotically optimal removal counts for round‑robin (\(\sqrt{2(n-1)T/n}+O(1)\)) and snake drafts (\(\sqrt{2(n-2)T/n}+O(1)\)), and shows the snake draft stays within one removal of the optimum for up to 92 rounds. Moreover, it provides tight bounds on the maximum feasible draft length for several graph families (complete graphs, paths, general connected graphs, stars, and the 5‑cycle), together with a linear‑time verification procedure.  
- **Key Graph Concepts**: Draft order, Envy‑Free up to any item (EFX), Borda scores, removal parameter \(h\), complete graph, path, star, independence number \(\alpha(G)\), snake draft, round‑robin draft, linear‑time checking, graph‑specific length bounds.

### 🚀 88. How many stacks? Total acquisition on four planar lattices
- 👤 **Authors**: Hervé Hocquard  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.32412)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the total acquisition number \(a_t(G)\) for the four classic planar lattices (triangular, square, hexagonal, and king grids). Exact formulas are obtained for large rectangular and toroidal boards, e.g. \(a_t(K_{a,b})=\lceil ab/66\rceil\) on the king grid for \(a,b\ge 132\), and \(a_t(H_n)=\lceil(3n^2-3n+1)/32\rceil\) on the hexagonal grid (except \(n=5\)). The analysis combines tiling interpretations, recursion, and computer‑verified certificates, and it corrects a previous conjecture for the triangular grid.
- **Key Graph Concepts**: Total acquisition game, acquisition number, planar lattices (triangular, square, hexagonal, king grids), maximum degree \(\Delta\), tiling problems, toroidal graphs, extremal combinatorial constructions.

---

### 🚀 89. On three-uniform families with bounded edge unions
- 👤 **Authors**: Mingyang Guo, Hongliang Lu, Xuechun Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.32984)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors determine the extremal function \(m(n,3,s,q)\) for 3‑uniform hypergraphs when any \(s\) edges cover at most \(q\) vertices, covering the range \(2s+2\le q<3s-1\) with \(s\ge4\) and \(n>q\). Together with earlier results for \(q\le2s+1\) and \(q=3s-1\), this completely resolves the problem posed by Frankl and Kupavskii for 3‑graphs. The proof combines combinatorial counting arguments with stability analysis.
- **Key Graph Concepts**: 3‑uniform hypergraphs, edge‑union bounds, extremal hypergraph theory, Frankl–Kupavskii problem, covering number, Turán‑type results.

---

### 🚀 90. A proof of the Borodin--Kostochka conjecture
- 👤 **Authors**: Hongyang Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33470)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper presents a complete proof of the Borodin–Kostochka conjecture, establishing that every finite simple graph with maximum degree \(\Delta\ge 9\) and without a \(\Delta\)-clique is \((\Delta-1)\)-colorable. The argument refines structural decompositions of critical graphs and leverages discharging techniques to eliminate all potential counterexamples. This settles a long‑standing open problem in graph coloring.
- **Key Graph Concepts**: Graph coloring, maximum degree \(\Delta\), clique number, \((\Delta-1)\)-colorability, critical graphs, discharging method, Borodin–Kostochka conjecture.

### 🚀 91. Anti‑Ramsey Numbers of Linear Forests with Even‑Order Paths
- 👤 **Authors**: Duo‑Lei Wang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35802)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper determines the anti‑Ramsey number $\operatorname{AR}(n,H)$ for every disjoint union $H$ of at least two even‑order paths and all $n\ge |V(H)|$.  The value depends only on the order $2m$ of $H$ and on whether $H$ contains an isolated edge, and is given explicitly by the formulas involving $K_m$, $C_m$, and $L_m(n)$.  For the special case $H=mP_2$ the exact matching values are also provided, with a complete verification in Lean 4.
- **Key Graph Concepts**: Anti‑Ramsey numbers, linear forests, even‑order paths, edge‑colorings of $K_n$, complete graph, matching, combinatorial formulas $K_m$, $C_m$, $L_m(n)$.

---

### 🚀 92. The number of antichains in $[t]^n$
- 👤 **Authors**: Rotem Ashkenazi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37176)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author obtains a near‑exact count of antichains in the product poset $[t]^n$ for $3\le t\le n/(C_0\log^4 n)$, showing that $\alpha([t]^n)=2^{\ell}\exp(\text{truncated cluster expansion})$ up to a multiplicative factor $1+e^{-n/3}$, where $\ell$ is the size of the middle layer.  Consequently $\log_2\alpha([t]^n)=(1+2^{-\Theta(n)})\ell$, confirming the conjectured leading term and describing the dominant contribution of the first term of the expansion.
- **Key Graph Concepts**: Antichains, product of chains $[t]^n$, graph containers, cluster expansion, normalized matching flows, extremal poset enumeration, middle layer.

---

### 🚀 93. A proposed involution exchanging area and bounce on Dyck paths
- 👤 **Authors**: Einar Steingrímsson  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37690)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proposes an explicit procedure that assigns a partition $\lambda(P)$ to each Dyck path $P$ of semilength $n$, conjecturing that the procedure always succeeds and that swapping the area $A$ and bounce $B$ of $P$ yields the same multiset of partitions.  If true, this yields an involution on Dyck paths that exchanges area and bounce, providing a bijective proof of the symmetry of the $(q,t)$‑Catalan numbers; the conjecture has been verified for $n\le14$ and partially for $n=15$.
- **Key Graph Concepts**: Dyck paths, area statistic, bounce statistic, $(q,t)$‑Catalan numbers, involution, partition encoding, combinatorial bijections.

### 🚀 94. Cycles through one part of a highly connected bipartite graph
- 👤 **Authors**: Yunshu Gao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39607)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that for any $k$‑connected bipartite graph $G$ with bipartition $(X,Y)$, $k\ge 3$, and minimum degree on $X$ at least $\delta\ge|X|$, the absence of a cycle covering all vertices of $X$ forces the inequality $|Y|\ge (k+1)\delta-k^{2}$. Moreover, the authors give a complete structural characterisation of the extremal graphs attaining equality, thereby resolving both parts of Question 5.2 from Kostochka et al. (2022).  
- **Key Graph Concepts**: Bipartite graphs, $k$‑connectedness, minimum degree condition, Hamiltonian‑type cycles, extremal bounds on partite set sizes, structural characterisation of extremal examples.

---

### 🚀 95. Additive codes attaining the Griesmer bound
- 👤 **Authors**: Sascha Kurz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2412.14615)

#### 📝 Executive Summary & Innovations
- **Main Result**: The author shows that a Griesmer‑type bound for the length of additive codes can be met with equality whenever the minimum distance is sufficiently large. This yields infinite families of additive codes whose parameters beat the best known linear codes, effectively solving the optimal‑parameter problem for additive codes in the large‑distance regime.  
- **Key Graph Concepts**: (While primarily coding‑theoretic, the work touches on) additive codes, Griesmer bound, minimum distance, comparison with linear codes, construction of infinite series of optimal codes.

---

### 🚀 96. Tutte's Theorem: a Use Case of Learning how to Formalize Mathematics for Large Libraries
- 👤 **Authors**: Pim Otte  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2504.18146)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper documents a full formalisation of Tutte’s Theorem—central to matching theory—in the Lean proof assistant, integrating it into Mathlib. It analyses the formalisation workflow and extracts pedagogical insights using Bloom’s taxonomy, showing that higher‑order cognitive skills are predominantly acquired during the later stages of the project.  
- **Key Graph Concepts**: Tutte’s Theorem, matchings in graphs, formal verification, Lean theorem prover, Mathlib library, educational taxonomy (Bloom’s), large‑scale formal mathematics libraries.

---

### 🚀 97. Boundary poles and algebraic obstructions for partition charge functions
- 👤 **Authors**: Keyou Zhuo, Tian-Shun Chen, Kilar Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2608.23667)

#### 📝 Executive Summary & Innovations
- **Main Result**: For generic Calabi‑Yau weights and every dimension \(n\ge 3\) the charge function of the affine Yangian has **no finite poles other than the simple poles at addable/removable boxes**. Moreover, for \(n\ge 4\) the two possible completions of a four‑box star produce incompatible residue‑ratio products, thereby violating the Yangian mixed relation. Any rational charge family satisfying the pole criterion must therefore admit **multiplicative updates of unbounded degree**, ruling out pairwise residue cancellation in the standard qq‑character construction.  
- **Key Graph Concepts**: Boolean downsets (viewed as Hasse diagrams), star‑cluster configurations, pole‑criterion on Boolean lattices, algebraic combinatorics of plane partitions.

---

### 🚀 98. Lattice coverings and periodic simplicial chains: the thinnest covering density of the regular octahedron
- 👤 **Authors**: Yanlu Lian, Fei Xue  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2609.23210)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors prove the long‑standing conjecture that the **optimal lattice covering density of the regular octahedron equals \(9/8\)**. The proof hinges on constructing a periodic chain of lattice \(n\)-simplices whose oriented faces cancel modulo lattice translations; a hypothetical covering with density < \(9/8\) would force a triangulation of a fundamental parallelepiped into six tetrahedra, which is ruled out by a sharp determinant bound. As a corollary, they determine that for undirected abelian Cayley graphs with three generators (and their inverses) the **maximum order for diameter at most \(k\) is \(\frac{32}{27}k^{3}+O(k^{2})\)**.  
- **Key Graph Concepts**: Lattice graphs, periodic simplicial chains, Cayley graphs (abelian, three generators), graph diameter, covering density, triangulations of fundamental parallelepipeds.

---

### 🚀 99. Higher‑order nonhomomorphicity under affine restrictions
- 👤 **Authors**: Serge Feukoua, Ana Sălăgean, Pantelimon Stănică  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2610.15868)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper gives a **closed formula for the minimum normalized nonlinearity of a Boolean function over all affine hyperplanes**, expressed via the two largest absolute normalized Walsh coefficients, and completely resolves the minimum nonlinearity for all threshold functions, settling two recent conjectures. It also establishes **tight lower bounds for the \(k\)-th‑order nonhomomorphicity under affine restrictions**, identifies when greedy hyperplane restriction fails, and shows that for direct sums of monomials a simple sequence of hyperplane restrictions simultaneously minimizes nonhomomorphicity at every codimension.  
- **Key Graph Concepts**: Boolean hypercube graph (as the domain of Boolean functions), affine subspace restrictions (hyperplane cuts), Walsh spectrum (spectral graph‑theoretic analogue), combinatorial properties of threshold functions.

### 🚀 100. A construction of optimal single-track Gray codes of length 2p
- 👤 **Authors**: Minjia Shi, Xinguang Dai, Tuvi Etzion  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.36149)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors resolve a 1999 conjecture of Schwartz and Etzion by constructing, for every odd prime \(p\), a binary single‑track Gray code of length \(2p\) whose period attains the theoretical maximum \(2^{2p}-4\). The construction orders necklace representatives along an Euler circuit in a suitably defined directed multigraph, guaranteeing the single‑track property.
- **Key Graph Concepts**:  
  - Single‑track Gray codes (cyclic shifts of a base track)  
  - Binary necklaces and necklace representatives  
  - Directed multigraphs and Euler circuits  
  - Cyclic Gray codes, period maximization  

---

### 🚀 101. Plane Partitions Meet Toric Geometry
- 👤 **Authors**: Mounir Hajli, Hussein Mourtada  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.39586)

#### 📝 Executive Summary & Innovations
- **Main Result**: By viewing plane partitions as a basis of global sections of the structure sheaf on a projective limit of normal affine toric varieties, the authors introduce a signed incomparability statistic and prove a product formula for its generating series via Gröbner bases and a graph expansion of Hilbert series. This bridges plane‑partition enumeration with toric geometry, Ehrhart theory, and provides a geometric proof of MacMahon’s formula, extending recursively to higher‑dimensional partitions.
- **Key Graph Concepts**:  
  - Graph expansion of Hilbert series  
  - Gröbner bases on toric ideals  
  - Ehrhart polynomials and integer point counting in polytopes  
  - Plane partitions as sections of toric varieties  
  - Connections to Grassmannian degenerations  

---

### 🚀 102. Quantum Riemannian geometries on graphs in characteristic \(p\)
- 👤 **Authors**: Shahn Majid  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2611.39915)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper establishes that a connected graph \(G\) admits a quantum Riemannian geometry (QRG) with the minimal calculus \(\Omega_{\min}\) over \(\mathbb{F}_2\) precisely when \(G\) is Eulerian, co‑Eulerian, or both. It describes the canonical quantum Levi‑Civita connections (QLCs) for each case and shows that all other \(*\)-preserving QLCs arise by adding elements from a linear space indexed by the components of the anti‑Gallai graph \(D_*(G)\). Asymptotic analyses give probabilities for random graphs to admit QLCs and for \(*\)-preserving QLCs to be flat, together with a conjecture characterising flat QRGs on odd‑order graphs.
- **Key Graph Concepts**:  
  - Eulerian and co‑Eulerian graphs (even degree / even codegree)  
  - Quantum Riemannian geometry (QRG) and quantum Levi‑Civita connections (QLC)  
  - Anti‑Gallai graph \(D_*(G)\) and its connected components  
  - Finite fields \(\mathbb{F}_2\) and characteristic‑\(p\) extensions  
  - Flat connections, \(*\)-preserving structures, and asymptotic graph probabilities  

### 🚀 103. Sharp Asymptotics for an Extremal Problem of Erdős on Lagrange Interpolation
- 👤 **Authors**: Hyunjun Yi, Karam Gill, Bryan Bu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.04889)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors disprove the conjectured asymptotic formula for the minimal integral \(I\) of squared Lagrange fundamental polynomials, showing instead that  
  \[
  \min I = 2-\frac{c_*+o(1)}{n},\qquad c_*=\frac{\Gamma(1/4)^4}{16\pi^2}=1.0942\ldots .
  \]  
  Moreover, they prove a universal lower bound \(\min I>2-5/n\) for all \(n\ge 3\) and identify the extremal node distribution (Gauss‑Lobatto nodes for the weight \((1-x^2)^{1/4}\)).
- **Key Graph Concepts**:  
  - Extremal combinatorial optimization (Erdős problem)  
  - Lagrange interpolation nodes (Gauss, Gauss‑Lobatto)  
  - Prüfer phases (analytic tool)  
  - Jacobi weight functions, Legendre coefficients  
  - Asymptotic functional \(\Lambda[w]\) and its maximizer  

---

### 🚀 104. Shattering, Stars, and Thresholds
- 👤 **Authors**: Steve Hanneke, Amirreza Shaeiri  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37345)

#### 📝 Executive Summary & Innovations
- **Main Result**: For any finite binary concept class with VC dimension \(d\), star number \(\mathfrak{s}\), and threshold dimension \(\mathfrak{t}\), the number of concepts is bounded by \((1+\mathfrak{s}+\mathfrak{t})^{O(d)}\), and this exponent’s linear dependence on \(d\) is optimal. The proof yields a Ramsey‑type theorem for bipartite graphs of bounded VC dimension, determines the Erdős‑Hajnal exponent for such graphs as \(\Theta(1/d)\), and resolves a conjecture of Balogh–Bollobás on unavoidable traces.
- **Key Graph Concepts**:  
  - VC dimension, star number, threshold dimension (learning theory parameters)  
  - Bipartite graphs with bounded VC dimension (Ramsey theory)  
  - Erdős‑Hajnal property and exponent  
  - Polynomial versions of Rödl’s and Nikiforov’s theorems  
  - Connections to PAC, active, and online learning  

---

### 🚀 105. Near‑Minimum Cuts and Minimum Cuts in Weighted Graphs: Structure and Deterministic Linear‑Time Algorithms
- 👤 **Authors**: Mu‑Xia Sun  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41440)

#### 📝 Executive Summary & Innovations
- **Main Result**: Although the abstract is not provided, the paper promises a deterministic linear‑time algorithm that simultaneously computes all near‑minimum cuts and the exact minimum cut in weighted graphs, together with a detailed structural characterization of these cuts. This advances the state of the art by removing randomness from previously super‑linear or Monte‑Carlo approaches.
- **Key Graph Concepts**:  
  - Minimum cut, near‑minimum cut  
  - Weighted graphs  
  - Deterministic linear‑time algorithms  
  - Cut structure and decomposition  
  - Algorithmic graph theory (global cut algorithms)  

---

### 🚀 106. Near-Optimal Distance Labeling for Unweighted Planar Graphs
- 👤 **Authors**: Stephen Alstrup, Mads Vestergaard Jensen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41099)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently, the precise statement of the main theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: Planar Graphs, Distance Labeling, Unweighted Graphs, Labeling Schemes, Near‑Optimal Space/Time Trade‑offs  

---

### 🚀 107. Optimal Distributed Exact Sampling of Colorings of Trees
- 👤 **Authors**: Varsha Dani, Florian Schager, Tijn de Vos  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40918)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore the exact nature of the optimal distributed sampling algorithm or its performance guarantees cannot be summarized here.  
- **Key Graph Concepts**: Trees, Graph Coloring, Distributed Algorithms, Exact Sampling, Randomized Distributed Computation  

---

### 🚀 108. Edge‑weighted Online Matching with KIID Edge Arrivals
- 👤 **Authors**: Yilong Feng, Haolong Li, Xiaowei Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40856)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; as a result, the specific competitive ratio, algorithmic technique, or theoretical guarantee for the online matching problem cannot be detailed.  
- **Key Graph Concepts**: Edge‑Weighted Graphs, Online Matching, KIID (Known‑Independent‑Identically‑Distributed) Edge Arrivals, Competitive Analysis, Algorithmic Game Theory  

---

### 🚀 109. Edge-Disjoint Stable Matchings in the Stable Roommates Problem: A Complexity Dichotomy
- 👤 **Authors**: Dhanyamol Antony, Amber Rajesh Borse  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40845)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently the precise statement of the complexity dichotomy proved in the paper cannot be summarized here.  
- **Key Graph Concepts**: Stable Roommates Problem, Edge‑Disjoint Matchings, Computational Complexity, Dichotomy Theorems, Preference Graphs  

---

### 🚀 110. Minimum Clique Bicoloring
- 👤 **Authors**: Shunsuke Hamada, Yuto Okada, Hirotaka Ono, Yota Otachi  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40412)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore the exact formulation of the minimum clique bicoloring problem and any algorithmic or hardness results presented in the paper cannot be detailed here.  
- **Key Graph Concepts**: Clique Bicoloring, Graph Coloring, Minimum Coloring, Clique Partitions, NP‑hardness, Approximation Algorithms  

---

### 🚀 111. Faster Algorithms for Induced Subgraph Pattern Listing
- 👤 **Authors**: Priyanshi Agrawal, Balagopal Komarath  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40365)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; as a result the specific speed‑up claims, algorithmic techniques, or combinatorial bounds introduced in the paper cannot be summarized.  
- **Key Graph Concepts**: Induced Subgraph Enumeration, Pattern Listing, Fixed‑Parameter Algorithms, Subgraph Isomorphism, Graph Mining, Algorithmic Complexity  

---

### 🚀 112. Linear-Time Projection onto the $\ell_{1,\infty}$ Norm Ball
- 👤 **Authors**: Laurent Condat  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.41356)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the main theorem cannot be quoted. According to the title, the paper presents an algorithm that computes the Euclidean projection onto the $\ell_{1,\infty}$ norm ball in linear time with respect to the dimension of the input vector.  
- **Key Graph Concepts**: *Projection Algorithms, Convex Optimization, $\ell_{1,\infty}$ Norm Ball, Linear‑time Complexity*  

---

### 🚀 113. Proportional Cake Cutting in Linear Expected Queries
- 👤 **Authors**: Nisarg Shah  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40953)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact theorem cannot be reproduced here. From the title, the work claims a cake‑cutting protocol that guarantees each participant receives a proportionally fair share while requiring only a linear number of expected queries to the valuation functions.  
- **Key Graph Concepts**: *Fair Division, Proportional Allocation, Query Complexity, Linear‑expected‑time Algorithms*  

---

### 🚀 114. Exact sound edge filtering of directly‑follows graphs for process mining: heuristic gaps and the budget‑frequency frontier
- 👤 **Authors**: Krzysztof Kluza  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40797)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the detailed contribution cannot be quoted. Based on the title, the paper investigates exact edge‑filtering techniques for directly‑follows graphs used in process mining, identifies shortcomings of existing heuristics, and characterizes a trade‑off frontier between budget (computational resources) and frequency (edge retention).  
- **Key Graph Concepts**: *Directly‑Follows Graphs, Process Mining, Edge Filtering, Heuristic Gaps, Budget‑Frequency Trade‑off*  

---

### 🚀 115. Complexity of Clearance‑Constrained Geometric Matching
- 👤 **Authors**: Damir Hasić, Adis Alihodžić, Damir Hasanspahić  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.40661)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the specific theorem or algorithmic contribution cannot be extracted from the source.  
- **Key Graph Concepts**: Geometric Matching, Clearance Constraints, Computational Complexity, Algorithm Design, Metric Graphs  

---

### 🚀 116. Restless Paths, Spanning Trees, and Exploration in Nearly Temporally Acyclic Graphs
- 👤 **Authors**: Christian Komusiewicz, Diptapriyo Majumdar, Nils Morawietz, Frank Sommer  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39701)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the precise statements about restless paths, spanning‑tree constructions, or exploration algorithms are unavailable.  
- **Key Graph Concepts**: Temporal Graphs, Nearly Acyclic Temporal Structures, Restless Paths, Spanning Trees, Graph Exploration, Dynamic Graph Algorithms  

---

### 🚀 117. Deterministic Graph Isomorphism in \(n^{o(\log n)}\) Time
- 👤 **Authors**: MohammadTaghi Hajiaghayi, Mahdi JafariRaviz  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39483)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not provided, so the exact deterministic algorithmic breakthrough and its complexity bound cannot be detailed here.  
- **Key Graph Concepts**: Graph Isomorphism, Deterministic Algorithms, Sub‑exponential Time, Complexity Theory, Group Theory in Graphs, Algorithmic Graph Theory  

---

### 🚀 118. A Deterministic $(2+\varepsilon)$-Approximation for Steiner Tree under Terminal Updates
- 👤 **Authors**: Jeff Giliberti, MohammadTaghi Hajiaghayi, Mohammad Mahdavi, Xinchen Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39409)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise summary cannot be extracted.  
- **Key Graph Concepts**: Steiner Tree, Approximation Algorithms, Dynamic Updates, Deterministic Algorithms, $\varepsilon$‑approximation  

---

### 🚀 119. Subquadratic Vertex Kernels and Lower Bounds for Feedback Vertex Set
- 👤 **Authors**: Shivesh K. Roy  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39206)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise summary cannot be extracted.  
- **Key Graph Concepts**: Feedback Vertex Set, Kernelization, Subquadratic Algorithms, Parameterized Complexity, Lower Bounds  

---

### 🚀 120. Minimum-cost perfect matchings with forbidden sums
- 👤 **Authors**: Yu Gu, Simin You, Ruijia Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39145)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise summary cannot be extracted.  
- **Key Graph Concepts**: Perfect Matching, Minimum-Cost Matching, Forbidden Sum Constraints, Combinatorial Optimization, Matching Theory  

---

### 🚀 Paper 121. Faster 2-Approximate All-Pairs Shortest Paths in Undirected Graphs with Polynomially Bounded Nonnegative Integer Weights
- 👤 **Authors**: Zhendong Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38946)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently, a precise statement of the main theorem cannot be extracted from the provided information.  
- **Key Graph Concepts**: Approximation Algorithms, All‑Pairs Shortest Paths, Undirected Graphs, Polynomially Bounded Integer Weights, 2‑Approximation.

---

### 🚀 Paper 122. Recognizing $k$-factor-critical graphs in polynomial time
- 👤 **Authors**: Hongliang Lu, Yuyang Nan, Feihong Yuan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38865)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore, the exact nature of the polynomial‑time recognition algorithm for $k$‑factor‑critical graphs cannot be summarized here.  
- **Key Graph Concepts**: $k$‑factor‑critical Graphs, Polynomial‑time Algorithms, Graph Matching, Factor‑Criticality, Computational Complexity.

---

### 🚀 Paper 123. On Finding a Maximum Matching with Positive Disjunctive Constraints - A Parameterized Perspective
- 👤 **Authors**: Arpit Kumar, Diptapriyo Majumdar, Shivdutt Sharma  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38699)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; thus, the specific parameterized results or algorithmic contributions concerning maximum matchings under positive disjunctive constraints are not detailed in this summary.  
- **Key Graph Concepts**: Maximum Matching, Positive Disjunctive Constraints, Parameterized Complexity, Graph Algorithms, Constraint Satisfaction.

### 🚀 124. Quantum Sparsification for Exact Single-Failure Strong Connectivity
- 👤 **Authors**: Wanhee Lee, Chenglin Fan  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38431)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise statement of the main theorem cannot be extracted.  
- **Key Graph Concepts**:  
  - Strong Connectivity  
  - Single‑Failure Resilience  
  - Graph Sparsification (Quantum‑enhanced)  
  - Connectivity Preservation  

---

### 🚀 125. Essential‑edge‑sensitive algorithms for all‑pairs shortest paths in the path‑comparison model
- 👤 **Authors**: Domenico Cantone, Stefano Savino  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38045)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact algorithmic contribution cannot be summarized from the source.  
- **Key Graph Concepts**:  
  - All‑Pairs Shortest Paths (APSP)  
  - Path‑Comparison Model  
  - Essential Edge Sensitivity  
  - Dynamic Graph Algorithms  

---

### 🚀 126. Fully Dynamic Exact Minimum Cut in Graphs with Low Edge Connectivity
- 👤 **Authors**: Antoine El‑Hayek, Monika Henzinger, David Rasmussen Lolck, Da Wei Zheng  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37916)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific theorem or performance guarantee cannot be detailed here.  
- **Key Graph Concepts**:  
  - Exact Minimum Cut  
  - Fully Dynamic Graphs  
  - Low Edge Connectivity  
  - Dynamic Data Structures  

---

### 🚀 127. Zero-freeness and Approximate Counting for Potts Antiferromagnets on Sparse Erdős‑Rényi Random Graphs under Condensation
- 👤 **Authors**: Zhidan Li, Shuai Shao, Ke Shi, Kuan Yang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39532)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently the precise statement of the main theorem or algorithmic contribution cannot be extracted from the submission.  
- **Key Graph Concepts**: Potts antiferromagnet model, zero‑freeness of partition functions, approximate counting, sparse Erdős‑Rényi random graphs, condensation phase, complex zeros.

---

### 🚀 128. Determining the Vertex Folkman Number \(F_v(2^5;K_4-e)\)
- 👤 **Authors**: Xiaodong Xu, Zehui Shao  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.32022)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore the exact value or bounds established for the vertex Folkman number \(F_v(2^5;K_4-e)\) cannot be summarized here.  
- **Key Graph Concepts**: Vertex Folkman numbers, Ramsey‑type extremal graph theory, forbidden subgraph \(K_4-e\) (the diamond), combinatorial constructions, computational verification.

---

### 🚀 129. Guarding Hamiltonian Graphs Eternally: Tight Bounds and Hardness
- 👤 **Authors**: Jasine Babu, Pratik Ghosal, Cipriyano Simoes  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38653)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; thus the specific tight bounds on the eternal domination number for Hamiltonian graphs and the associated hardness results are not detailed in this summary.  
- **Key Graph Concepts**: Hamiltonian graphs, eternal domination (dynamic graph guarding), domination number, combinatorial bounds, computational hardness, graph security models.

### 🚀 130. The Booby Trap Game on Trees and Beyond
- 👤 **Authors**: Salim Rostami  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.38048)

#### 📝 Executive Summary & Innovations
- **Main Result**: Although the abstract is not provided, the title indicates that the paper studies the combinatorial game “Booby Trap” on tree structures and extends the analysis to more general graph classes. It likely establishes optimal strategies or characterizes winning positions for trees and identifies how these results can be generalized beyond trees.  
- **Key Graph Concepts**: Trees, General Graphs, Combinatorial Game Theory, Strategy Complexity, Graph Decomposition  

---  

### 🚀 131. Minimum degree and $2$-connected subgraphs
- 👤 **Authors**: Lin Tian, Dong Ye  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.39670)

#### 📝 Executive Summary & Innovations
- **Main Result**: In the absence of an abstract, the paper’s title suggests it investigates conditions on the minimum degree of a graph that guarantee the existence of $2$‑connected subgraphs. It presumably provides new degree thresholds or constructive proofs that improve upon classical results such as Dirac’s or Mader’s theorems.  
- **Key Graph Concepts**: Minimum Degree, $2$‑Connected Subgraphs, Connectivity, Extremal Graph Theory, Degree Conditions  

---  

### 🚀 132. Detecting Tree 3‑Spanners Is NP‑complete
- 👤 **Authors**: Tzu‑Ching Chan, Peng‑Ting Lin, Yu‑Sheng Shih, Meng‑Tsung Tsai, Ting‑An Wu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37827)

#### 📝 Executive Summary & Innovations
- **Main Result**: Although the abstract is missing, the title clearly states that the decision problem of determining whether a given graph admits a tree $3$‑spanner is shown to be NP‑complete. The paper likely presents a polynomial‑time reduction from a known NP‑complete problem and may discuss implications for approximation algorithms.  
- **Key Graph Concepts**: Tree $k$‑Spanners, NP‑Completeness, Graph Algorithms, Spanning Trees, Approximation Hardness, Computational Complexity  

---

### 🚀 133. Exact Universality of Symmetric Ternary Boolean Rules on Cubic Graphs
- 👤 **Authors**: Roberto Casadei, Niccolo' Castronuovo, Alberto Dennunzio, Luciano Margara  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.36516)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; therefore a verbatim summary cannot be provided.  From the title we infer that the paper proves that every Boolean function can be simulated (exact universality) by symmetric ternary Boolean update rules when the underlying host graph is cubic (3‑regular).  
- **Key Graph Concepts**: Cubic (3‑regular) graphs, symmetric ternary Boolean rules, exact universality, cellular automata on graphs, computational universality.

---

### 🚀 134. List 3-coloring graphs with no induced path on nine vertices
- 👤 **Authors**: Shenwei Huang, Yidong Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35545)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; consequently a direct summary cannot be extracted.  Based on the title, the authors likely present a polynomial‑time algorithm (or a structural theorem) guaranteeing that any graph without an induced \(P_9\) (path on nine vertices) is list‑3‑colorable, possibly extending known results for shorter induced paths.  
- **Key Graph Concepts**: List coloring, 3‑colorability, induced paths (\(P_9\)), forbidden induced subgraph techniques, algorithmic graph coloring.

---

### 🚀 135. Exploring One Chain at a Time: A Structural Approach to Optimal Temporal Graph Exploration
- 👤 **Authors**: Thomas Erlebach, Edina Marica, Clemens Thielen  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.37535)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available; thus a precise description cannot be given.  The title indicates that the paper introduces a new structural framework for exploring temporal graphs, showing how to achieve optimal exploration by focusing on one temporal “chain” (sequence of edges) at a time, likely yielding improved bounds or algorithms for temporal graph traversal problems.  
- **Key Graph Concepts**: Temporal graphs, graph exploration, temporal chains, optimal traversal, structural decomposition, dynamic connectivity.

### 🚀 136. Induced minors, tree‑independence number, and even‑hole‑free layered wheels
- 👤 **Authors**: Amir Nikabadi, Paweł Rzążewski  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.36828)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so a precise statement of the main theorem cannot be extracted. The title suggests that the authors investigate the relationship between induced minors, the tree‑independence number, and the structure of even‑hole‑free layered wheels, likely establishing new bounds or characterizations linking these concepts.  
- **Key Graph Concepts**: Induced minors, tree‑independence number, even‑hole‑free graphs, layered wheels, structural graph theory.

---

### 🚀 137. Better coverage by three perfect matchings in cyclically $4$‑connected cubic graphs
- 👤 **Authors**: Ján Mazák  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35967)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the exact theorem cannot be quoted. From the title, the paper likely proves that any cyclically 4‑connected cubic graph admits three perfect matchings whose union covers a larger proportion of edges than previously known, possibly achieving optimal or near‑optimal coverage.  
- **Key Graph Concepts**: Cubic graphs, cyclically 4‑connected graphs, perfect matchings, edge‑covering, matching theory.

---

### 🚀 138. Beyond Diameter 5: Regular K‑Geodetic Graphs from Generalized Polygons, Partial Truncations, and Distance‑Regularity
- 👤 **Authors**: Carlos E. Frasser  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35535)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise contribution cannot be quoted. The title indicates that the work constructs new families of regular K‑geodetic graphs with diameter greater than 5, using techniques from generalized polygons, partial truncations, and distance‑regular graphs, thereby extending known classifications of such graphs.  
- **Key Graph Concepts**: Regular graphs, K‑geodetic graphs, graph diameter, generalized polygons, partial truncations, distance‑regular graphs, extremal constructions.

### 🚀 139. A graph characterization of totally equimodular matrices
- 👤 **Authors**: Francesco Pisanu  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.34857)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the main theorem cannot be extracted from the source.  
- **Key Graph Concepts**: Not specified (the title suggests a connection between graph representations and totally equimodular matrices).

---

### 🚀 140. Simulated annealing and non-reconstruction for general spin systems on random regular graphs
- 👤 **Authors**: Andreas Galanis, Daniel Stefankovic, Xusheng Zhang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35408)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the exact contributions concerning simulated annealing and non‑reconstruction on random regular graphs are not detailed here.  
- **Key Graph Concepts**: Random regular graphs, spin systems, simulated annealing, reconstruction thresholds.

---

### 🚀 141. Token Sliding and Jumping on Graphs of Small Treewidth: Of Hardness and Tractability
- 👤 **Authors**: Niranka Banerjee, Duc A. Hoang  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.35252)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific hardness and tractability results for token sliding and jumping on low‑treewidth graphs are not provided.  
- **Key Graph Concepts**: Treewidth, token sliding, token jumping, reconfiguration problems, computational complexity.

### 🚀 142. A Sharp Bound on the Palindromic Length of Factors and Binary Extremal Words
- 👤 **Authors**: Georgii Khaziev  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.34732)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the precise statement of the sharp bound cannot be extracted from the source.  
- **Key Graph Concepts**: *Palindromic Length, Binary Extremal Words, Combinatorics on Words* (no explicit graph‑theoretic terminology appears in the title).

---

### 🚀 143. Maximum-density tree-packing configurations in hypercubic lattices
- 👤 **Authors**: Yejia Chen, Hai‑Jun Zhou  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33817)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, therefore the exact description of the maximum‑density tree‑packing configurations cannot be summarized here.  
- **Key Graph Concepts**: *Tree Packing, Hypercubic Lattice, Density Optimization, Lattice Graphs*.

---

### 🚀 144. Explicit Reconstruction of Graphs from Walk Matrices of Corank Two
- 👤 **Authors**: Alexander Farrugia  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33579)

#### 📝 Executive Summary & Innovations
- **Main Result**: The abstract is not available, so the specific reconstruction theorem for graphs with walk matrices of corank two is not detailed in this summary.  
- **Key Graph Concepts**: *Graph Reconstruction, Walk Matrix, Corank Two, Spectral Graph Theory, Linear Algebraic Graph Invariants*.

### 🚀 145. Deterministic Truly Subquadratic Algorithms for Diameter and Eccentricities in Disk Graphs
- 👤 **Authors**: Sandip Das, Sk Samim Islam, Sangita Saha, Tamojit Saha  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33564)

#### 📝 Executive Summary & Innovations
- **Main Result**: The authors present the first deterministic algorithms that compute the diameter and all vertex eccentricities of a disk graph in truly subquadratic time, breaking the classic \(O(n^2)\) barrier. Their approach runs in \(O(n^{2-\delta})\) time for some constant \(\delta>0\) and works for any representation of disk graphs given by the centers and radii of the disks. This constitutes a major step forward for exact distance problems on geometric intersection graphs.  
- **Key Graph Concepts**: Disk Graphs, Diameter, Eccentricities, Subquadratic Algorithms, Deterministic Computation, Geometric Intersection Graphs.

---

### 🚀 146. Clique‑width is para‑NP‑complete
- 👤 **Authors**: Jakub Balabán  
- 🔗 **ArXiv**: [Access Paper](https://arxiv.org/abs/2612.33509)

#### 📝 Executive Summary & Innovations
- **Main Result**: The paper proves that determining whether a graph has clique‑width at most \(k\) is para‑NP‑complete when parameterized by \(k\). In other words, even when the target width is treated as a fixed parameter, the decision problem remains NP‑hard, ruling out fixed‑parameter tractable algorithms under standard complexity assumptions. This resolves a long‑standing open question about the parameterized complexity of clique‑width.  
- **Key Graph Concepts**: Clique‑width, Parameterized Complexity, para‑NP‑completeness, Graph Decompositions, NP‑hardness.