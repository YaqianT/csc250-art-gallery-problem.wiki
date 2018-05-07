##  Extension of the Theorem

###  Guards not on the vertices

The previous results indicated that, compared to placing the guards arbitrarily in the interior of the polygon, restricting the guards to the vertices of the polygon wouldn't affect the outcome of the minimal number of guards.

### Minimum edge guard problem

An edge guard is a guard that can move along an edge to watch the gallery. By slightly modifying the literal patterns, variable patterns, and the vertex W, the paper also shows that the minimum edge guard problem for simply connected polygonal regions is also NP-hard.

## Variations of Art Gallery Problem and Their Computational Complexity

The proof only considers the most basic case of the art gallery problem. However, there are multiple variations of the problem that set up various conditions of the guards as well as the gallery, so we think the computational complexity of these problems is also interesting to consider in the future work. Below are some questions we came up with in regards to the variations.

### Gallery with holes

Our proof only studied on the "simply polygon" which doesn't contain any holes. So what is the computational complexity for the minimal guard problem if the n-sided gallery does contain holes? In fact, through the reduction from 3-SAT, [research](http://cgm.cs.mcgill.ca/~athens/cs507/Projects/2001/CW/holeproof.html) has shown that this problem is also NP-hard.

### Gallery with curved-walls

What if the gallery has curved-walls instead of straight line? We think that if the wall curves out the polygon, the change wouldn't affect the visibility of the guard, but if the wall curves into the polygon, the visibility of the guard would be affected. The problem might can be solved by decomposing a "curved-in" wall into two straight lines and thus transform it into the case of the polygonal gallery. If this assumption holds, it's likely that the minimal vertex guard problem is also NP-hard.

[[images/Curve.JPG|height = 200px ]] [[images/Decomposition.JPG|height = 200px ]]

### Zookeeper's problem 

As the art gallery problem considers how the interior of the polygon can be guarded, zookeeper's problem examines how a polygon can be guarded from the exterior. In terms of its computational complexity, we think it's likely that the zookeeper's problem can be reduced from the art gallery problem, so we guess it's also NP-hard.

Thinking exercise:

Given a simple polygon P and a set S of convex disjoint convex polygons inside P called cages, each sharing one edge of P, compute a shortest closed path within P that visits every cage but does not enter the interior of any cage.


###  Gallery with mirrors 

[[images/Discussion mirror.png|height = 200px ]]

What if the edges of the polygon is minor instead of the wall, let's consider a square room whose walls are mirrors, but whose vertices do not reflect any light. Prove that it is impossible to shine a light beam from a corner of the room which returns to the same corner. Is it possible to trap light from a point source in the plane with a finite number of disjoint line segment mirrors? 

We might be able to see all points inside the galley by using mirrors. How can we prove visibility always exists? 

Also, after reflection, the image may become indistinguishable since the light loses intensity. How can we determine the reflection times? 

##  Guarding an art gallery in the reality

Though the minimal vertex-guard problem is proven to be NP-hard, which means that it's extremely difficult to find the optimized solution, the galleries in the real world are well-guarded even without finding this optimized solution. 

Further, the art gallery problem assumes that the layout of the gallery is determined and then trying to find the set of guards from this fixed assumption. However, in the actual construction of a gallery, the layout would never be weirdly-shaped like this since the safety reason has been taking into consideration.

Therefore, it's interesting to consider that this seeming application problem by name is actually theoretical--Art Gallery Problem doesn't help to guard a real gallery.