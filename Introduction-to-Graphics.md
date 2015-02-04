##### The Graphics Pipeline (representation hierarchy)

a. Vertex Stage - Discretization

1. Designer's mental image R^3, nonlinear space
1. Sample piecewise linear - object space
1. Apply transformations - world space (3 deg rotation / translation)
1. Adjust view projective space
1. ... **Discretized** Scene in Float[3] Coordinates (Vertex Processor)

---

* destroy obj, sample this
* only render line segments, pts, triangles
* take obj, take pts, choose triangulation

* apply transformation
 * allow depth
 * have vanishing point

<dl>
<dt> Discretization
<dd>- Take some points out of all of these points & connect them
<br>- Pts to vertices
</dl>

* location & connectivity
 * vertex, connectivity betw vertices (edges)
 * store
 * vertices
  * normal
  * texture coordinate
* input - vertex info
 * connectivity info

---

b. pixel stage - quantize

1. Assign pixels N^2, rasterized
1. Display pixels on monitor N^2, window placement
1. ... **Rasterized** Scene in 2D coordinates (fragment processor)

* regain color
* rasterizing - put into 2D array pixels
 * quantize
* take graphics window, grab environment

a | to | b
---|---|---
triangles | > | pixels

* pt on screen has max intensity
* pixel system - grid
 * color smears out
 * 3 vertices that are red
 * avg all the values out
 * whole triangle becomes red

---

#### Modern Graphics Architecture
**Italics - Buffer / Texture**

1. Input / User Interface
1. **Vertex Processing** - Transformations
1. **Geometry Setup** - Connectivity (facets)
1. Occlusion Culling - clipping, projection, & culling
1. Rasterization - create fragments spanning vertices
1. **Fragment Processor** - Color & Depth Determination
1. **Render to Buffer**

