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

* Illuminate according to lighting and reflectance. If the teapot is a brilliant white color, but in a totally black room, then the camera sees it as black. In this step the effect of lighting and reflections are calculated.[3]
Projection transformation
For more details on this topic, see 3D projection.

Transform the 3d world coordinates into the 2d view of the camera, for instance the object the camera is centered on would be in the center of the 2d view of the camera.[3] In the case of a Perspective projection, objects which are distant from the camera are made smaller. This is achieved by dividing the X and Y coordinates of each vertex of each primitive by its Z coordinate(which represents its distance from the camera). In an orthographic projection, objects retain their original size regardless of distance from the camera.
Clipping
For more details on this topic, see Clipping (computer graphics).

Geometric primitives that now fall completely outside of the viewing frustum will not be visible and are discarded at this stage.
Scan conversion or rasterization
For more details on this topic, see Render output unit.

Rasterization is the process by which the 2D image space representation of the scene is converted into raster format and the correct resulting pixel values are determined. From now on, operations will be carried out on each single pixel. This stage is rather complex, involving multiple steps often referred as a group under the name of pixel pipeline.
Texturing, fragment shading
For more details on this topic, see Texture mapping unit.

At this stage of the pipeline individual fragments (or pre-pixels) are assigned a color based on values interpolated from the vertices during rasterization, from a texture in memory, or from a shader program.

##### The graphics pipeline in hardware

The rendering pipeline is mapped onto current graphics acceleration hardware such that the input to the GPU is in the form of vertices. These vertices then undergo transformation and per-vertex lighting. At this point in modern GPU pipelines, a custom vertex shader program can be used to manipulate the 3D vertices prior to rasterization. Once transformed and lit, the vertices undergo clipping and rasterization resulting in fragments. A second custom shader program can then be run on each fragment before the final pixel values are output to the frame buffer for display.

The graphics pipeline is well suited to the rendering process because it allows the GPU to function as a stream processor since all vertices and fragments can be thought of as independent. This allows all stages of the pipeline to be used simultaneously for different vertices or fragments as they work their way through the pipe. In addition to pipelining vertices and fragments, their independence allows graphics processors to use parallel processing units to process multiple vertices or fragments in a single stage of the pipeline at the same time.