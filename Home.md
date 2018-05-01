# The Computational Complexity of Art Gallery Problems

## Content

1. Introduction to Art Gallery Problems
   * Klee's Art Gallery Problem
   * Art Gallery Theorem
   * Fisk's Proof By Coloring
2. Computational Complexity of Art Gallery Problems
   * Introduction
   * Thereom: Minimal Vertex-Guarding Problem is NP-hard
   * Proof
      * Proof Idea
      * Literal Patterns, Clause Junctions, and Variable Patterns
      * Complete Construction
   * Extension of the theorem
3. Evaluation 
4. References
5. Contributions

## Introduction

### Klee's Art Gallery Problem

In 1973, mathematician Victor Klee proposed the “Art Gallery Problem”:“Given the floor plan of any weirdly shaped art gallery with n walls, how many guards are needed so that every bit of wall is visible to a guard?”

The gallery will be represented by a simple polygon. Guards are assumed to have a viewport of 360 degrees. Moreover, they can see as far as nothing is in their way, i.e until there is a wall blocking the view. Guards will be represented by points in the region enclosed by the polygon. Then, we need to find how many guards are needed to guard the whole polygon, i.e to view every point inside the polygon? And where should they be positioned?

### Art Gallery Theorem 

In response to Victor Klee, Vašek Chvátal first discovered and proved the following theorem:

>“Every n-sided gallery needs at most [n/3] guards.” 


### Fisk's Proof By Coloring
In 1978, a proof from the book was found by Steve Fisk. Fisk’s proof includes three steps: 
>1. To triangulate a polygon is to partition it into triangles using only diagonals which join pairs of vertices. 
>2. Form a 3--coloring of the triangulation graph so that no two adjacent nodes have the same color.
>3. Place your guards at the vertices which have the minority color. If red is the least popular color of 3-coloring, by the properties of 3 coloring, each triangle contains a red vertex and a guard standing there can obviously watch over every part of that triangle. 





## Computational Complexity of Art Gallery Problems

### Introduction
From Fisk's proof, the researchers have shown that there is an O(nlogn) algorithm for locating the set of [n/3] guards, so this problem is not so hard to solve. Though the condition of [n/3] would work for any polygonal gallery, it's not always necessary. For example, in the case of a simple hexagon, [6/3]=2, but only one guard is needed to guard this convex. Therefore, it is possible to find the minimal number of guards that is necessary for each gallery? Unfortunately, the proof by Dr. Lee and Dr. Lin in their paper published in 1986 had shown that the problem is NP-hard.

### Theorem: Minimal Vertex-Guarding Problem is NP-hard
The minimum vertex guard problem for simply connected simple polygonal regions is NP-hard.




### Proof

* #### Proof Idea
  Vertex-Guard Problem can be polynomially reduced from 3-SAT by construction.
* #### Literal Patterns, Clause Junctions, and Variable Patterns
  
[[images/Clause Patterns.png]]


 > Lemma 1: At least three vertices of C are required to cover the region defined by the pattern C.



 > Lemma 2: Only seven three-vertex covers exist that can cover the region defined by the pattern C.
	
 > Lemma 3: The three vertices selected from the clause pattern C=A∨B∨D if and only if the truth values represented by the vertices give a true assignment.

* #### Complete Construction
  STEP 1: Putting variable patterns and clause junctions together

  STEP 2: Augmenting variable patterns with “spikes”

  STEP 3: Replacing spikes by polygonal regions

 > Lemma 4: At least K = 3m + n + 1 vertices are needed for covering the simply connected polygonal region.

 > Lemma 5: The minimum number of vertices needed to cover the simply connected polygonal region is K = 3m + n + 1 if and only if C is satisfiable.







