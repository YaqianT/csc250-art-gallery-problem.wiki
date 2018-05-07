## Introduction
From Fisk's proof, the researchers have shown that there is an O(nlogn) algorithm for locating the set of [n/3] guards, so this problem is not so hard to solve. Though the condition of [n/3] would work for any polygonal gallery, it's not always necessary. For example, in the case of a simple hexagon, [6/3]=2, but only one guard is needed to guard this convex. Therefore, it is possible to find the minimal number of guards that is necessary for each gallery? Unfortunately, the proof by Dr. Lee and Dr. Lin in their [paper](https://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=1057165) published in 1986 had shown that the problem is NP-hard.

## Minimal Vertex-Guarding Problem is NP-hard

Theorem: It is NP-hard to find the minimal number of guards that can watch an n-wall art gallery.

(Notice that this result applies to the simply connected simple polygon, which means that no two non-consecutive edges intersect and that it contains no holes. )

## Proof

* ### Proof Idea
 Vertex-Guard Problem can be polynomially reduced from 3-SAT which is proven to be NP-hard.

* ### Literal Patterns and Clause Junctions
  
[[images/Literal Patterns.png|height = 100px ]]

Firstly, we want to construct the literal patterns. The marked point is only visible for the guards in either vertex a or vertex b, and no other vertices would work. So we must select one of a or b to guard the gallery. 

[[images/Truth.png|height = 100px]] [[images/False.png|height = 100px]]

Secondly, according to our choice, we can assign the truth value to the literal pattern. To be specific, if a is chosen instead of b, the literal pattern is assigned to be "True"; otherwise, if b is chosen instead of a, the literal pattern is assigned to be "False."

[[images/Clause Patterns.png|height = 200px ]]

> At least three vertices of C are required to cover the region defined by the pattern C. The three vertices selected from the clause pattern C=A∨B∨D iff the truth values represented by the vertices give a true assignment.

Then, by putting three literal patterns together, we can construct a clause. Since each marked point in each literal pattern needs a guard, at least three vertices of the clause are required to cover the region. Further, in order to guard the region R, at least one of the truth value (vertex a) in the literal patterns should be chosen. Therefore, the three vertices selected to guard the gallery must give a true assignment to the clause pattern C=A∨B∨D. 

* ### Variable Patterns
[[images/Variable Patterns.png|height = 150px ]]

Similarly, for each marked point in a variable pattern, we must choose a vertex from ti1, ti2, ti3, ti5, ti6, or ti8 to cover it. For convenience, We'll refer to the polygonal regions of the variable patterns as the "wells."

* ### Complete Construction
**STEP 1: Putting variable patterns and clause junctions together**

[[images/Put Together.png|height = 200px ]]

Each variable pattern corresponds to a literal pattern. The vertex w is able to guard all the areas of the variable patterns except for the spiky region △ti1 ti2 ti3. The vertex w at the upper left corner of the large rectangle can watch all the wells of the variable patterns.

**STEP 2: Augmenting variable patterns with polygonal regions**

[[images/Spike.png|height = 200px ]]

At this stage, it's still possible for the same literal in different clauses to be true and false at the same time. Therefore, the spikes and the polygonal regions in order to force the truth value of the same literal pattern to agree on each other. The two polygonal regions can only be watched by ah1, ah3, ti5, or ti8, and no other vertex would work. 

[[images/Agreement.png|height = 200px]]

To be specific, one right well of the variable pattern represent T, and the left well represents F. Without loss of generality, if and only if the truth value of the same literal patterns is all true, all the spikes on the right well can be guarded by the guards on the vertex of the clause patterns. Thus, only one additional guard is needed to be placed on the right corner vertex of the other well to guard its own spikes. Alternatively, if the truth value of the same literal pattern contradicts, more than one guard is needed, and therefore the number of guards is no longer the minimal as we wanted.


 > At least K = 3m + n + 1 vertices are needed for covering the simply connected polygonal region. (m is the number of literal patterns; n is the number of the variable patterns.)

As we have illustrated before, 3m+n guards are necessary and sufficient to guard all the regions of the variable patterns and the spikes literal patterns, and one more guard is needed to be placed on the vertex of the upper left corner w to watch the large rectangular regions and the wells. Thus, the minimal number of guards is K= 3m+n+1.


> The minimum number of vertices needed to cover the simply connected polygonal region is K = 3m + n + 1 if and only if C is satisfiable.


Finally, we only need to prove that our construction meet the requirement of a satisfiable 3-SAT boolean. Suppose that there is a satisfiable boolean, we can firstly assign 3m guards to the vertices of each literal pattern according to the truth value. Then, n guards can be assigned to T or F of the variable pattern accordingly. At last, one additional guard can be placed on w in order to guard the whole region.

[[images/Example.png|height = 250px]]

Since we only need to go through each literal once, there must be a polynomial algorithm to complete the transformation. So we have shown that the problem of minimal vertex guard can be polynomially transformed from 3-SAT problem, and thus it is NP-hard because 3-SAT is proven to be NP-hard.






