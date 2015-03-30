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

#### 3D Rotation Trackball
* camera moves on a virtual sphere
* screen location in 2D projects onto the virtual sphere in 3D 
* [Trackball Resource](http://twu.seanho.com/09spr/cmpt370/lectures/15-quaternions.pdf)
* [Trackball Resource 2](http://www.cs.olemiss.edu/~jxue/teaching/csci581_F12/notes/581F12_w4_trackball.pdf)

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

#### Raytracing
* capture depth
* start from screen, computes exactly what you want to compute
* shoot out 1 ray, cone tracing
* loop of spheres organize them against hierarchy
 * data structure - hierarchy
* test intersection of obj - finding the closest point

**Wiki**
* generating an image by tracing the path of light through pixels in an image plane and simulating the effects of its encounters with virtual objects.
* send rays away from the camera
* overwhelming majority of light rays from a given light source do not make it directly into the viewer's eye, a "forward" simulation could potentially waste a tremendous amount of computation on light paths that are never recorded.
* shortcut taken in raytracing is to presuppose that a given ray intersects the view frame. After either a maximum number of reflections or a ray traveling a certain distance without intersection, the ray ceases to travel and the pixel's value is updated.

![](http://upload.wikimedia.org/wikipedia/commons/thumb/8/83/Ray_trace_diagram.svg/300px-Ray_trace_diagram.svg.png)

#### Global Illumination
* A "global illumination model" adds to the local model the light that is reflected from other surfaces to the current surface

[Lighting Tutorial](http://ogldev.atspace.co.uk/www/tutorial18/tutorial18.html)
* Phong Shading
 * vertex normal is the average of the normals of all the triangles that share the vertex. Instead of having the vertex shader calculate the diffuse light we only pass through the vertex normal as an attribute to the fragment shader and nothing more. The rasterizer will get three different normals and will need to interpolate between them. 
 * fragment shader will be invoked for each pixel with the specific normal for this pixel. We can then calculate the diffuse light at the pixel level using that specific normal. The result will be a lighting effect which nicely changes across the triangle face and between neighboring triangles

1. The normal passed from the vertex shader is normalized before it is used. This is because the interpolation the vector went through may have changed its length and it is no longer a unit vector.
2. The light direction is reversed. If you think about this for a moment you will see that light that hits a surface at a right angle is actualy 180 degrees away from the surface normal (which simply points back at the light source). By reversing the direction of light in this case we get a vector which equals the normal. Therefore, the angle between them is zero, which is what we want.
3. The light vector is not normalized. It will be a waste of GPU resources to normalize the same vector over and over again for all pixels. Instead, we make sure we normalize the vector the application passes is normalized before the draw call is made.