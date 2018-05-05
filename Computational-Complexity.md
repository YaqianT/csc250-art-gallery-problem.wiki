### Introduction
From Fisk's proof, the researchers have shown that there is an O(nlogn) algorithm for locating the set of [n/3] guards, so this problem is not so hard to solve. Though the condition of [n/3] would work for any polygonal gallery, it's not always necessary. For example, in the case of a simple hexagon, [6/3]=2, but only one guard is needed to guard this convex. Therefore, it is possible to find the minimal number of guards that is necessary for each gallery? Unfortunately, the proof by Dr. Lee and Dr. Lin in their paper published in 1986 had shown that the problem is NP-hard.

### Theorem: Minimal Vertex-Guarding Problem is NP-hard

**It is NP-hard to find the mininal number of guards that can watch an n-wall art gallery.**

(Notice that this result applies to the simply connected simple polygon, which means that no two non-consecutive edges intersect and that it contains no holes. )

### Proof

* #### Proof Idea
  Vertex-Guard Problem can be polynomially reduced from 3-SAT by construction.

* #### Literal Patterns, Clause Junctions, and Variable Patterns
  

[[images/Clause Patterns]]

 > Lemma 1: At least three vertices of C are required to cover the region defined by the pattern C.



 > Lemma 2: Only seven three-vertex covers exist that can cover the region defined by the pattern C.
	
 > Lemma 3: The three vertices selected from the clause pattern C=A∨B∨D if and only if the truth values represented by the vertices give a true assignment.

* #### Complete Construction
  STEP 1: Putting variable patterns and clause junctions together

  STEP 2: Augmenting variable patterns with “spikes”

  STEP 3: Replacing spikes by polygonal regions

 > Lemma 4: At least K = 3m + n + 1 vertices are needed for covering the simply connected polygonal region.

 > Lemma 5: The minimum number of vertices needed to cover the simply connected polygonal region is K = 3m + n + 1 if and only if C is satisfiable.







