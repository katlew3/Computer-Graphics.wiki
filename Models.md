###Hierarchical Graphics
* haptic { {vec3 translate} , {rotate} }
* depth first search traversal apply matrices from root > child ... go to sibling
* rotate(matrix, rotational angle, axis you're rotating about vec3(0,1,0))
* scale(matrix, 2);
* translate(matrix, translation vec3)



* Half Edge

#### Robot
* code - typedef
* transformation matrix for that branch that transforms the arm
* then there's the geometry, extruded cube from your obj file
* go depth first traversal
* walk through whole graph
* have on top the matrix to apply everything below
* get into the torso mode, walk into the arm node, and so your matrix gets accumulated from the torso to the arm
* multiplied onto each other from the left, and the combination matrix gets applied at the bottom

* when you specify the object you attach the matrix to
* PVM > system state, as you drop an object into it, it will have that transformation

* 4 tuples
* 4 diff vertices in a row
* x,y,z,w
 * w - when you normalize homogenous coord > 3D coordinates
  * normalize - project into screen coordinates
* another 4 tuple 
 * rgba

* CUDA - compute unified device architecture

> More 4 tuples

#### Gouraud Shading
 'Gouraud shading' [GOUR71], also called 'intensity interpolation shading' or 'color interpolation shading', eliminates intensity discontinuities. Color Plate II.30 uses Gouraud shading. Although most of the Mach banding of Color Plate II.29 is no longer visible in Color Plate II.30, the bright ridges on objects such as the torus and cone are Mach bands caused by a rapid, although not discontinuous, change in the slope of the intensity curve; Gouraud shading does not completely eliminate such intensity changes.

Gouraud shading extends the concept of interpolated shading applied to individual polygons by interpolating polygon vertex illumination values that take into account the surface being approximated. The Gouraud shading process requires that the normal {perpendicular vector} be known for each vertex of the polygonal mesh. Gouraud was able to compute these 'vertex normals' directly from an analytical description of the surface. Alternatively, if the vertex normals are not stored with the mesh and cannot be determined directly from the actual surface, then, Gouraud suggested, we can approximate them by averaging the surface normals of all polygonal facets sharing each vertex (Fig 16.18). If an edge is meant to be visible (as at the joint between a plane's wing and body), then we find two vertex normals, one for each side of the edge, by averaging the normals of polygons on each side of the edge separately. Normals were not averaged across the teapot's patch cracks in Color Plate II.30.

The next step in Gouraud shading is to find 'vertex intensities' by using the vertex normals with any desired illumination model. Finally, each polygon is shaded by linear interpolation of vertex intensities along each edge and then between edges along each scan line (Fig. 16.19) in the same way that we describe interpolating z values in Section 15.4. The term 'Gouraud shading' is often generalized to refer to intensity interpolation shading of even a single polygon in isolation, or to the interpolation of arbitrary colors associated with polygon vertices {as is the case in computer games}.

The interpolation along edges can easily be integrated with the scan-line visible-surface algorithm of section 15.6. With each edge, we store for each color component {red, green and blue} the starting intensity and the change of intensity for each unit change in y. A visible span on a scan line is filled in by interpolating the intensity values of the two edges bounding the span. As in all linear-interpolation algorithms, a difference equation may be used for increased efficiency.

#### Problems w/ Gouraud Shading
* Specular reflection - highlight falls off w/ cos^n(alpha)
* gouraud shading linear interpolates - makes highlight too big
* gouraud shading may well miss a highlight that occurs in the middle of the face