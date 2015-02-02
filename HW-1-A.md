* Draw it for picking
* 1st time in loop
 * draw vertices in buffer w/ ID color
* GL use program to
* Draw points but you don't want to see them, slight shades of red, when the vertex shader comes in
* find out whether mouse sits on top of the pixel & what color it is, that's your ID
 * That's how you identify it
 * Just colored obj by its ID
 * Reading back the color
 * Draw once for picking, draw once for visual
 * by changing the mouse change the world coordinates
```glm::unProject(glm::vec3(x, y, 0.0), ModelMatrix, ProjectionMatrix, Viewport)```
* unProject > 
 * since the system already knows what your MVP (Model View Projection), if you reverse it
 * you give it the screen coordinates
 * z coordinate doesn't matter, orthogonal projection
 * Otherwise you can extract it, it's called depth value (stored in a depth buffer)