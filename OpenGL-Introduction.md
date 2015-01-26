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
```