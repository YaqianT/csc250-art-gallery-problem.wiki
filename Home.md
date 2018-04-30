# The Computational Complexity of Art Gallery Problems
***
## Content

1. Introduction to Art Gallery Problems
   * Klee's Art Gallery Problem
   * Art Gallery Theorem
   * Fisk's Proof By Coloring
2. Computational Complexity of Art Gallery Problems
   * Proof Idea
   * Proof
      * Literal Patterns, Clause Junctions, and Variable Patterns
      * Complete Construction
   * Theorem and More
3. Evaluation 

***

## Minimal Vertex-Guard Problem is NP-hard
Though the condition of [n/3] is sufficient, it’s not always necessary. For example, in the case of a simple hexagon, [6/3]=2, but only one guard is needed to guard the gallery. Therefore, our problem becomes that can we find the minimal number of guards k that is necessary for each gallery? Unfortunately, the proof by Dr. Lin and Dr. Lin had shown that the problem is NP-hard.


***
 > Lemma 1: At least three vertices of C are required to cover the region defined by the pattern C.  
     > Lemma 2: Only seven three-vertex covers exist that can cover the region defined by the pattern C.	


***
