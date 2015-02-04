<dl>
  <dt>OpenGL</dt>
  <dd>A standard that tells you what to expect when you have certain calls</dd>

  <dt>GLEW</dt>
  <dd>W - Wrangler</dd>
  <dd> makes the program platform independent </dd>

  <dt>GLUT</dt>
  <dd>U - Utility </dd>

  <dt>GLFW</dt>
  <dd>Deals with windows</dd>
</dl>
---
```glfwWindowHint(GLFW_CONTEXT_VERSIONMAJOR, 3)```
 * we want openGL  
```C++
GLFWwindow* window
glewInit // query your graphics card, include extensions
glfwSetInputMode(window, GLFW_STICKY_KEYS, GL_TRUE)
```
* GLFW_STICKY_KEYS - events
* openGL internally runs an infinite loop
```C++
glfwPollEvents() 
```
* cache events
* talks to your outside window system
* poll the events 
 * ex. Mouse click
```C++
glfwSwapBuffers(window)
```
* 1 buffer - hardware accesses & updates so you don't see flickering
* 2nd buffer - runs openGL
* Back buffer becomes front buffer
 * If you don't put that
  * Remove that from your code and if you were alternating red to green
  * you will see nothing

* Here is your infinite loop
```C++
while(glfwGetKey(window, GLFW_KEY_ESCAPE != GLFW_PRESS && glfwWindowShouldClose(window) == 0);
```
---
<dl>
<dt>VAO</dt>
<dd>
<li><b>Attribute</b>
<li>What is the structure of the objects / data
<li>How to access it
<blockquote>I'm going to hand you a bunch of data, every 3rd entry is a color entry</blockquote>
<li> <b>VA Pointer 
<li> Structure details
<li> Disable, no longer talking about the jth entry of array
</dl>
* **Generation** both for VAO & VBO
 * Give me another that hasn't been used in the system
 * I will call an attribute being used by that # (ID)
* Bind
 * From now on what comes below this pertains to the object we just bound
 * If we read in any data it'll be read into that buffer
* Enable
 * Going to talk about something that has a subscript J
 * Means to communicate betw CPU & GPU
 * J is the jth argument to the vertex shader


<dt>VBO</dt>
<dd>
<li><b>Buffer </b>
<li>Array that contains the data
```C++
B.Data // data command
Bind // bind to 0, equal to mil
```
<li>Will tell us what data are accessible, storage buffer, where you're sending data from the CPU to GPU
<li>Transfer a model that you created in maya
<li> Read it in CPU > if you wanted to do something on the graphics card w/ that data pack it into a 
buffer
<li> Vertex buffer object and then hand it over to that graphics processing unit
<li> buffer has actual data in it
</dd>
</dl>

```C++
glDrawArray
```
* Take / interpret array as bunch of traingles
* 3 vertices starting @ 0

* Bind
 * Fill something into it
```C++
glBufferData
```
* go back to the VAO
 * enable it > talking about the 0th entry
 * we're going to put something & disable it
```C++
glVertexAttribPointer
```
* how data is going to be understood
* ascii char will become shaders

---
### [Tutorial 2](http://www.opengl-tutorial.org/beginners-tutorials/tutorial-2-the-first-triangle/)
```C++
Gluint VertexArrayID; // VAO 
```
* I want to have a handle (a name / int) to name this object that I'm going to create
* O is just the object, just talking about VA
* Describes the structure
* Give me something to name this by, generate something that I can use
* That something might be #55 which hasn't been used by ```vertexArrayID```
* Give me a new #
```C++
glBindVertexArray(VertexArrayID);
```
* I'm going to talk about this particular 1
* openGL is not object oriented but is state based
<dl>
<dt> State 
<dd> Whatever comes below is about this vertex array that we've given this ID to
</dl> 
* Create a triangle  
```C++
Vector_buffer_data[]
```
* Drawing our triangle
<dl>
<dt>VBO</dt>
<dd>Vertex Buffer </dd>
<dd> Give a handle, # pointing to it </dd>
</dl>
```C++
glGenBuffers 
```
* gives you back the #
```C++
&vertexbuffer // going to have some int assoc w/ it

glBindBuffer(GL_ARRAY_BUFFER, vertexbuffer);
```
* talks about something of type ```GL_ARRAY_BUFFER // constant```
* assoc w/ some location in memory
* now something actually happens
```C++
// declare it's going to get used for drawing
glBufferData(GL_ARRAY_BUFFER, sizeof(g_vertex_buffer_data), g_vertex_buffer_data, GL_STATIC_DRAW); 
```
* put something into buffer
* there is a location in storage we're going to access
* say how large this array is going to be
* and what it's going to get filled with  
```C++
g_vertex_buffer_data // triangle that we defined before
GL_STATIC_DRAW // declare it's going to get used for drawing
```
* we just filled the buffer
* We're going to use the attribute ```glBindBuffer(GL_ARRAY_BUFFER, vertexbuffer);```
* Dealing w/ VAO

```C++
glVertexAttribPointer()
```
* Structure how we're going to use that buffer
* Specify VA

 0 | Come in as entry # 0 
---|---
 3 | Size 3  
GL_FLOAT | Type 
GL_FALSE | Normalized? 
0 | Stride -> how big to get to the next element 
---
###### Tutorial 2 in Review
* load shaders
* read code from a file
* load shaders reads in a bunch of strings that will be compiled into the runnable GPU, runnable shader program

<dl>
<dt>Vertex Shader
<dd> A long string in the syntax allowed to you by the syntax description <br> - version 330 core = 3.3
</dl>

* Layout ( location = 0 )
 * in vec3 vertexPosition_modelspace;
 * enable j
 * disable
 * VAO 
 > jth arg that we're specifying
 * the jth argument we were specifying > will come in as location j
 * in our case b/c we specify j = 0, it's location = 0

 * 0th argument is going to be an incoming obj of type vec3 called ```vertexPosition_modelspace```
  * vertices of the triangle
 * packed it in the buffer
 * specified that its buffer corresponds to entry j, location = entry j
 * therefore, what the buffer content will be matched w/ vertex position model space
 * specifies the space in which the model was built

* Vertex is an object
 * "in" input data

```C++
glPosition.xyz
```
* compiler knows that's something special
* b/c if you have a vertex object > it will output a vertex position

* Assign a triple to a triple
> overloaded, set the 2 triples equal to each other

```C++
gl_position.w
```
* you can access **.x** & **.z** 

> What if you removed gl_Position.w ?
```C++
glGlear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT)
```
* Projection happens

* Compute stuff on GPU, transfer as little as possible before going to CPU
* transform triangles on GPU
* convert curve into linear line segments > GPU

> Why can shader execution be more efficient than CPU code
* Architecturally, the CPU is composed of a only few cores with lots of cache memory that can handle a few software threads at a time. In contrast, a GPU is composed of hundreds of cores that can handle thousands of threads simultaneously. The ability of a GPU with 100+ cores to process thousands of threads can accelerate some software by 100x over a CPU alone. What’s more, the GPU achieves this acceleration while being more power- and cost-efficient than a CPU. 
* data is not transferred directly to GPU, read by the Operating System
* parallelism on GPU program - See more at: http://blogs.nvidia.com/blog/2009/12/16/whats-the-difference-between-a-cpu-and-a-gpu/#sthash.PzM18Cex.dpuf

###### Math
<dl> <dd> Projection 
<dt> - Takes something in R3 and it loses dimensions, Cannot increase <br> - Projection is any operator that if you apply it twice it's the same as if you apply it once </dl>

##### Next to come
[Picking an openGL hack](http://www.opengl-tutorial.org/miscellaneous/clicking-on-objects/picking-with-an-opengl-hack/)

##### Question 
> Why are shaders not compiled together & at the same time as the main graphics (OpenGl program)
* When you're compiling shader > you need to know what GPU it is (Nvidia)
* You don't know what GPU you're going to compile on
* Different GPU's use different assembly code, no common assembly code
* Compile source code to assembly code for that specific GPU in running
* Shaders are programs executed on GPU
 * they are strings that get compiled at runtime
 * by the already compiled C++ program
* You could rewrite our shader in the C Program
