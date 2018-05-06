## Klee's Art Gallery Problem
[[images/klee's art gallery pro.png|height=200px]]

In 1973, mathematician Victor Klee proposed the “Art Gallery Problem”:“Given the floor plan of any weirdly shaped art gallery with n walls, how many guards are needed so that every bit of wall is visible to a guard?”

The gallery will be represented by a simple polygon. Guards are assumed to have a viewport of 360 degrees. Moreover, they can see as far as nothing is in their way, i.e until there is a wall blocking the view. Guards will be represented by points in the region enclosed by the polygon. Then, we need to find how many guards are needed to guard the whole polygon, i.e to view every point inside the polygon? And where should they be positioned?

## Art Gallery Theorem 

In response to Victor Klee, Vašek Chvátal first discovered and proved the following theorem:

>“Every n-sided gallery needs at most [n/3] guards.” 

If we describe the theorem in words, we have: 
      Suppose we have a polygonal closed curve in the plane with v vertices. Then there are v/3 vertices from which it is possible to view every point on the interior of the curve. If v/3 is not an integer, then the number of vertices we need is the biggest integer less than v/3. 

## Fisk's Proof By Coloring
In 1978, a proof from the book was found by Steve Fisk. Fisk’s proof includes three steps: 
>1. To triangulate a polygon is to partition it into triangles using only diagonals which join pairs of vertices. 
>2. Form a 3--coloring of the triangulation graph so that no two adjacent nodes have the same color.
>3. Place your guards at the vertices which have the minority color. If red is the least popular color of 3-coloring, by the properties of 3 coloring, each triangle contains a red vertex and a guard standing there can obviously watch over every part of that triangle. 

[[images/fisk's proof1.png|height=180px]] 
[[images/fisk's proof2.png|height=180px]]
[[images/fisk's proof3.png|height=180px]]


Since  every vertex of the polygonal curve was colored one of the three colors and we are told that there are total of v vertices, we know that R+Y+B=v. 

And we have three numbers(R,Y, and B) that add up to v, so they can’t all three be bigger than v/3. In the other word, at least one of them must be less than or equal to v/3. 

So, we have just discovered that there must be a color that is used less than or equal to v/3 times. If we look just from the vertices colored with that color, we can see the entire interior of the polygonal curve.  Thus, we are always able to see every point inside from less than or equal to v/3 vertices.  

