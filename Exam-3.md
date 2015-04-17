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