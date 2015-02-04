##### The Graphics Pipeline (representation hierarchy)

a. Vertex Stage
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