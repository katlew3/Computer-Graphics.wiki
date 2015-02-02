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

---

```glm::unProject(glm::vec3(x, y, 0.0), ModelMatrix, ProjectionMatrix, Viewport)```

 * since the system already knows what your MVP (Model View Projection), if you reverse it
 * you give it the screen coordinates
 * z coordinate doesn't matter, orthogonal projection
 * Otherwise you can extract it, it's called depth value (stored in a depth buffer)

#### Question
> Why when we look at the color buffer, we only look at the r element
* we have less than 256 elements
* put #'s from 0 - 4 (5 pts), those numbers we put as colors
* If you look at the vertex shader, you set the r component of the (r,g,b,a)
* It's an abuse of the color channel

#### Martin Review HW 1 A
* What you had to do in the beginning to get the mapping correct
* comment out 
```C++
glm::mat4 ProjectionMatrix = glm::perspective (45.0f, 4.0f / 3.0f, 0.1f, 100.0f);
```
replace
```C++
glm::mat4 ProjectionMatrix = glm::ortho(-4.0f, 4.0f, -3.0f, 3.0f, 0.0f, 100.0f);
```
* Vertices has 2 arrays w/i struct

```C++
unsigned short Indices[]
```
* for adjusting points
```C++
pickingColor[indexCount]
```
* encode your color
* these are all floating points

In Picking.vertexshader

```C++
vs_vertexColor = vec4(PickingColorArray[gl_VertexID]
```
* you have access to gl_VertexID, it's pre-defined
* only picking red color
* ```vs_vertexColor``` defined as the output from the vertex shader (out)

* it's your input in the fragment shader

* You only needed to modify in the pickingProgram is a shader program
* it's like a 1 run of the pipeline
 * points to your shader program
 * vertices, vertices become primitives, vertices beocme pixels
 * is there a loop so that you run it once for each of the 4 points
 * Answer is no
  * you do this in parallel
  * each of the processes you get a name/number for the process 
  * There's 4 parallel threads ( 256 ) threads
* Fill in buffer w/ data, span GPU 
* Contents of the vertex shader is what 1 of the treads executes, therefore there's no for loop
* b/c it's done for every one of the threads
* the threads know their ID
* execute the lines of code

* ```glUniform1fv``` > send uniform information to your buffer
* you extract your x pos & y pos given your cursor position
* take into a account ```glReadPixels```

* set direction towards orthogonal
* extract vertex coordinates
* You need to modify viewPort 
* It goes from your xy position back to world space
* ```viewPort``` specifies the dimensions of your screen
Project 1 B
* associate w/ every point a piece of the curve
* going to follow the outlines
* these points that you're drawing will be level above Bezier points (big brother - B spline)

##### Sydney's Problem
* 5th point wasn't being picked
* in the picking ID array [0/255.0, added a 4/255.0] 
* recognizes it as 

* Tells you on Friday, you'll have 10 days for Project 1 B
* Exam in class
* 3 types of questions
 * basic mathematics
 * programming
 * Bezier Curves 
 * Friday > test question
 * no matrice math
2nd test covers matrix operations
 * Programming matrices will not be asked
 
#### Jorg Notes
* Univariate Bernstein-Bezier form
* u - unknown var
 * you could mult it out & write it out to the power of u
 * lose all geometric content
 * A fast way to evaluate a function 
 * Horner's - powerform to evaluate it efficiently
  * 3t^2 + 2t + 1
  * (3t+2)t + 1 
* Equivalent to Casteljau's algorithm for Bezier form

* Click on applets
* Bernstein polynomials
* (1-t) & t
* b _ n-i, i
 * drawn in applet
 * 3 functions that cover all quadratics
 * mapping from R to R
 * take a combination of these functions w/ weights
 * coefficients * scalar functons > c_n-i, i
 * coefficients live in 2 space / 3 Space
 * could be colored points on a screen
 * if they're on the screen you see x & y
 * because this now has an x & y coordinate * scalar value function
 * sum all of these together
  * map from R to R2 