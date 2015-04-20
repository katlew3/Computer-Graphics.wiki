#### Surfaces
##### 11.1 3D Texture Mapping
* create a 3D texture that defines an RGB value at every pt in 3D space

* 2 dimensions to be mapped - u,v
* n_x by n_y img used as texture
* need every (u,v) to have an associated color found from the img
* remove integer portion of (u,v) so that it lies in unit square
* interpolation strategies to compute img color for that coordinate

1. nearest-neighbor
2. bilinear
3. hermite

#### NURBS
http://www.rw-designer.com/NURBS
* Non-uniform rational basis spline
* NURBS surfaces are functions of 2 parameters mapping to a surface in 3D space
* They are invariant under affine transformations:[5] operations like rotations and translations can be applied to NURBS curves and surfaces by applying them to their control points.
* For a curve of degree d, the weight of any control point is only nonzero in d+1 intervals of the parameter space. Within those intervals, the weight changes according to a polynomial function (basis functions) of degree d. At the boundaries of the intervals, the basis functions go smoothly to zero, the smoothness being determined by the degree of the polynomial.
*  NURBS curves also feature a scalar weight for each control point. This allows for more control over the shape of the curve without unduly raising the number of control points. In particular, it adds conic sections like circles and ellipses to the set of curves that can be represented exactly. The term rational in NURBS refers to these weights.

* knot vector is a sequence of parameter values that determines where and how the control points affect the NURBS curve. The number of knots is always equal to the number of control points plus curve degree plus one
* degree = order - 1
* 2nd order curves are linear curves
* 3rd order curves are quadratic curves

#### Graphics Pipeline
* create a 2D raster representation of a 3D scene.
* turn 3D model into what the computer displays. 

##### Stages of Graphics Pipeline
1. 3D geometric primitives
 * scene is created out of geometric primitives

2. Modelling and transformation
 * local coordinate system to the 3d world coordinate system. A model of a teapot in abstract is placed in the coordinate system of the 3d world.

3. Camera transformation
 * Transform the 3d world coordinate system into the 3d camera coordinate system, with the camera as the origin

4. Lighting
 * Illuminate according to lighting and reflectance. If the teapot is a brilliant white color, but in a totally black room, then the camera sees it as black. 
 * effect of lighting and reflections are calculated.

5. Projection transformation
 * Transform the 3d world coordinates into the 2d view of the camera, for instance the object the camera is centered on would be in the center of the 2d view of the camera. In the case of a Perspective projection, objects which are distant from the camera are made smaller. This is achieved by dividing the X and Y coordinates of each vertex of each primitive by its Z coordinate(which represents its distance from the camera). In an orthographic projection, objects retain their original size regardless of distance from the camera.

6. Clipping
 * Geometric primitives that now fall completely outside of the viewing frustum will not be visible and are discarded at this stage.

7. Scan conversion or rasterization
 * 2D image space converted into raster format and the correct resulting pixel values are determined. From now on, operations will be carried out on each single pixel. AKA pixel pipeline.

8. Texturing, fragment shading
 * At this stage of the pipeline individual fragments (or pre-pixels) are assigned a color based on values interpolated from the vertices during rasterization, from a texture in memory, or from a shader program.

##### The graphics pipeline in hardware
* The rendering pipeline is mapped onto current graphics acceleration hardware such that the input to the GPU is in the form of vertices. These vertices then undergo transformation and per-vertex lighting. At this point in modern GPU pipelines, a custom vertex shader program can be used to manipulate the 3D vertices prior to rasterization. Once transformed and lit, the vertices undergo clipping and rasterization resulting in fragments. A second custom shader program can then be run on each fragment before the final pixel values are output to the frame buffer for display.

* The graphics pipeline is well suited to the rendering process because it allows the GPU to function as a stream processor since all vertices and fragments can be thought of as independent. This allows all stages of the pipeline to be used simultaneously for different vertices or fragments as they work their way through the pipe. In addition to pipelining vertices and fragments, their independence allows graphics processors to use parallel processing units to process multiple vertices or fragments in a single stage of the pipeline at the same time.

#### Concepts
##### View Frustum
* clip forms view frustum
* Frustum = xMax - xMin
* glFrustum(xmin, xmax, ymin, ymax, near, far)
* viewing frustum (rect box) to [-1,1] ^ 3
 * **pt between xmin to xmax mapped to interval [-1,1]**
* -(xMax + xmin) / delta X = 1

##### Wiki
> 3D region which is visible on the screen, the "viewing frustum", which is formed by a clipped pyramid
* space in the modeled world that may appear on the screen;
* field of view of the notional camera
* view frustum is typically obtained by taking a frustum—that is a truncation with parallel planes—of the pyramid of vision, which is the adaptation of (idealized) cone of vision that a camera or eye would have to the rectangular viewports
* View frustum culling is the process of removing objects that lie completely outside the viewing frustum from the rendering process.
* Rendering these objects would be a waste of time since they are not directly visible. To make culling fast, it is usually done using bounding volumes surrounding the objects rather than the objects themselves

![](http://upload.wikimedia.org/wikipedia/commons/thumb/0/02/ViewFrustum.svg/220px-ViewFrustum.svg.png)

##### Painter's Algorithm
* painter's algorithm is an alternative to Z-buffering -> both are solutions to visibility problem
* The painter's algorithm sorts all the polygons in a scene by their depth and then paints them in this order, farthest to closest
* ordering used by the algorithm is called a 'depth order'
* algorithm can fail in some cases, including cyclic overlap or piercing polygons

##### Z-buffering
* more efficient depth buffering
* When an object is rendered, z coordinate is stored in a z-buffer (the z-buffer or depth buffer)
 * arranged as a two-dimensional array (x-y) with 1 element/screen pixel. 

```
if(another object must be rendered in the same pixel)
    compare(depth1, depth2)
    override the current pixel if the object is closer to the observer.
    replace old z-buffer
```
Conclusion : z-buffer allow depth perception: close obj hides a farther one (AKA z-culling)

##### Z-Culling
* early pixel elimination based on depth
 * consequence of z-buffering, where the depth of each pixel candidate is compared to the depth of existing geometry

* When using a z-buffer, a pixel can be culled (discarded) as soon as its depth is known, which makes it possible to skip the entire process of lighting and texturing a pixel that would not be visible anyway. 
* While z-buffering allows the geometry to be unsorted, sorting polygons by increasing depth (thus using a reverse painter's algorithm) allows each screen pixel to be rendered fewer times -> increase performance

##### Bump Mapping
* change appearance of object by randomly perturbing its surface normal
* unlike displacement mapping, the surface geometry isn't modified -> faster performance
* only the surface normal is modified as if the surface had been displaced. 
* modified surface normal is then used for lighting calculations

##### Bresenham's algorithm
* quantize line segments, discretize by evaluating Nurb Curve
*  algorithm that determines the points of an n-dimensional raster that should be selected in order to form a close approximation to a straight line between two points. 
![](http://upload.wikimedia.org/wikipedia/commons/thumb/a/ab/Bresenham.svg/300px-Bresenham.svg.png)
![](http://www.idav.ucdavis.edu/education/GraphicsNotes/Bresenhams-Algorithm/img27.gif)
![](http://www.idav.ucdavis.edu/education/GraphicsNotes/Bresenhams-Algorithm/img27.gif)

##### Simplex
* generalization of the notion of a triangle or tetrahedron to arbitrary dimensions. Specifically, a k-simplex is a k-dimensional polytope which is the convex hull of its k + 1 vertices.
* vertices are affinely independent
* regular simplex[1] is a simplex that is also a regular polytope. A regular n-simplex may be constructed from a regular (n − 1)-simplex by connecting a new vertex to all original vertices by the common edge length.
* dimensions higher than four, there are only three convex regular polytopes: the simplex, the hypercube, and the cross-polytope.[7] In three dimensions, these coincide with the tetrahedron, the cube, and the octahedron

##### Icosahedron
* 3D simplex is a platonic solid like an icosahedron

#### Texture Mapping
* subdivision map in texture space
* works for each point
* subdivision scheme
* flat grid of quad will refine, the same rules apply to an image
* u,v mapping to s,t and to x,y,z

#### Subdivision
* 1 step of Doo-Sabin = 2 steps of Simplest
 * connectivity is the same, but locations will be diff
* Doo-Sabin rounds out more

* Doo Sabin
 * replace each vertex with a face
* Catmull 
 * 1 face -> 4 faces
* Simplest
 * midpoint connect

![](http://www.renderosity.com/mod/forumpro/media/folder_7/file_347856.jpg)

### Resources
* [Curves & Surfaces](https://www.cs.cmu.edu/~fp/courses/02-graphics/asst4/solution/asst4-sol.pdf?hc_location=ufi)
* [Bump Mapping pg. 49](http://www.cs.cmu.edu/~djames/15-462/Fall03/notes/09-texture.pdf)