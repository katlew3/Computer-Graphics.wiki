##### The Graphics Pipeline (representation hierarchy)

a. Vertex Stage - Discretization
1.  Designer's mental image R^3, nonlinear space
1.  Sample piecewise linear - object space
1.  Apply transformations - world space (3 deg rotation / translation)
1.  Adjust view projective space
1.  ... **Discretized** Scene in Float[3] Coordinates (Vertex Processor)

---

* destroy obj, sample this
* only render line segments, pts, triangles
* take obj, take pts, choose triangulation

* apply transformation
 * allow depth
 * have vanishing point

<dl>
<dt> Discretization
<dd> Take some points out of all of these points & connect them
</dl>

* location & connectivity
 * vertex, connectivity betw vertices (edges)
 * store
 * vertices
  * normal
  * texture coordinate
* input - vertex info
 * connectivity info