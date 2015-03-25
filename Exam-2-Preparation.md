##### Tutorial 3
* (x,y,z,w)

```C
if(w == 1)
  vector (x,y,z,1) is a position in space

if(w == 0) 
  vector (x,y,z,0) is a direction
```

* Matrix * Vertex = Transformed Vertex
* ![](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/MatrixXVect-300x71.gif) 

```C
mat4 myMatrix;
vec4 myVector;
/* fill myMatrix and myVector somehow */
vec4 transformedVector = myMatrix * myVector;
```