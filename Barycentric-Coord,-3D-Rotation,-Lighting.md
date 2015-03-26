* non-orthogonal coordinates system
```C
if(coord1 == 0 && ( 0 <= 2 coord <= 1)) {
 located on edge
}
if(coord1 ==1, 2 coord == 0) {
 located at vertex
}
```
* Gouraud shading

1. Determine the normal at each polygon vertex
1. Apply an illumination model to each vertex to calculate the vertex intensity
1. Interpolate the vertex intensities using bilinear interpolation over the surface polygon

 * create smooth lighting on polygonal surfaces without having to calculate lighting for each pixel
 * Using the shading of a triangle as an example, suppose a pure colour is assigned to each vertex. 
 * Using the normalized barycentric coordinates of each point within the triangle, the ratio of colour from each vertex is applied to each pixel.
 * The result is a smooth transition of colour throughout the triangle
![](https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcSXJUNOd0wFjMsK99yDbecQcXwo4PHa-P2yz0Y6lXbQEHweq_z6)

#### 3D Rotation
![](http://upload.wikimedia.org/math/2/8/5/2851c9dc2031127e6dacfb84b96446d8.png)
* [Rotate about x,y,z](http://math.kennesaw.edu/~plaval/math4490/rotgen.pdf)
* [Rotate about arbitrary axis](https://www.siggraph.org/education/materials/HyperGraph/modeling/mod_tran/3drota.htm)
* [More equations](http://inside.mines.edu/fs_home/gmurray/ArbitraryAxisRotation/)

# Lighting
### Ambient Lighting
* Ambient lighting is used to simulate the "radiant" effect in lighting, that is, the effect of light which is "bouncing around" the environment which otherwise isn't accounted for by your lighting model.
* global light can be thought of as "light that is always there"
* a fixed-intensity and fixed-color light source that affects all objects in the scene equally

![](http://http.developer.nvidia.com/CgTutorial/elementLinks/fig5_4.jpg)

* ambient light was handled as a setting declaring each surface's ambient reflectance (a colour), with a set of two "light sources" which would be reflected.

> * Global ambient light
> * Per-light ambient contribution

### Diffuse Lighting
*  reflection of light from a surface such that an incident ray is reflected at many angles rather than at just one angle as in the case of specular reflection
* simulate re-emission from a surface where the re-emittance isn't "ordered"
* amount of light it emits is controlled by the angle at which the light hits the surface

* In order to calculate the diffuse lighting value, we need a number of pieces of information:
 * the angle between the surface and the light
 * the diffuse intensity of the light
 * the diffuse reflectance of the material

![](http://upload.wikimedia.org/wikipedia/commons/thumb/b/bd/Lambert2.gif/220px-Lambert2.gif)

### Specular Lighting
* mirror-like reflection of light (or of other kinds of wave) from a surface, in which light from a single incoming direction (a ray) is reflected into a single outgoing direction
> Specularity : the quantity used in three-dimensional (3D) rendering which represents the amount of reflectivity a surface has

* specularity [0...1], give it a power
* as specularity goes up, light gets dimmer

![](http://upload.wikimedia.org/wikipedia/commons/thumb/1/10/Reflection_angles.svg/170px-Reflection_angles.svg.png)

* Bidirectional Reflection Distribution Function
* light out = BRDF(light in, material)

* ray tracing - light, particle
* global illumination - wave

