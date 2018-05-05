### Introduction
From Fisk's proof, the researchers have shown that there is an O(nlogn) algorithm for locating the set of [n/3] guards, so this problem is not so hard to solve. Though the condition of [n/3] would work for any polygonal gallery, it's not always necessary. For example, in the case of a simple hexagon, [6/3]=2, but only one guard is needed to guard this convex. Therefore, it is possible to find the minimal number of guards that is necessary for each gallery? Unfortunately, the proof by Dr. Lee and Dr. Lin in their paper published in 1986 had shown that the problem is NP-hard.

### Minimal Vertex-Guarding Problem is NP-hard

**Theorem: It is NP-hard to find the minimal number of guards that can watch an n-wall art gallery.**

(Notice that this result applies to the simply connected simple polygon, which means that no two non-consecutive edges intersect and that it contains no holes. )

### Proof

* #### Proof Idea
 ** Vertex-Guard Problem can be polynomially reduced from 3-SAT by construction.**

* #### Literal Patterns and Clause Junctions
  
[[images/Literal Patterns.png|height = 100px ]]

Firstly, we want to construct the literal patterns. The marked point is only visible for the guards in either vertex a or vertex b, and no other vertices would work. So we must select one of a or b to guard the gallery. 

[[images/Truth.png|height = 100px]] [[images/False.png|height = 100px]]

Secondly, according to our choice, we can assign the truth value to the literal pattern. To be specific, if a is chosen instead of b, the literal pattern is assigned to be "True"; otherwise, if b is chosen instead of a, the literal pattern is assigned to be "False."

[[images/Clause Patterns.png|height = 200px ]]

Then, by putting three literal patterns together, we can construct a clause. Since each marked point in each literal pattern needs a guard, at least three vertices of the clause are required to cover the region. Further, in order to guard the region R, at least one of the truth value (vertex a) in the literal patterns should be chosen. Therefore, the three vertices selected to guard the gallery must give a true assignment to the clause pattern C=A∨B∨D. 

* #### Variable Patterns
[[images/Variable Patterns.png|height = 150px ]]

Similarily, for each marked point in variable pattern, we must choose a vertex from ti1, ti2, ti3, ti5, ti6, or ti8 to cover it. In the final construction, one such pattern will exist per variable.

* #### Complete Construction
  STEP 1: Putting variable patterns and clause junctions together

  STEP 2: Augmenting variable patterns with “spikes”

  STEP 3: Replacing spikes by polygonal regions

 > Lemma 4: At least K = 3m + n + 1 vertices are needed for covering the simply connected polygonal region.

 > Lemma 5: The minimum number of vertices needed to cover the simply connected polygonal region is K = 3m + n + 1 if and only if C is satisfiable.







