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

#### Barycentric
* 