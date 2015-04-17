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


