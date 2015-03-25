##### Tutorial 3
* (x,y,z,w)

```C
if(w == 1)
  vector (x,y,z,1) is a position in space

if(w == 0) 
  vector (x,y,z,0) is a direction
```

* Matrix * Vertex = Transformed Vertex <br>
![](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/MatrixXVect-300x71.gif) 

```C
mat4 myMatrix;
vec4 myVector;
/* fill myMatrix and myVector somehow */
vec4 transformedVector = myMatrix * myVector;
```

* Example of translation
* translate the vector (10,10,10,1) of 10 units in the X direction

![](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/translationExamplePosition1.png)

```C
mat4 myMatrix = translate(10.0f, 0.0f, 0.0f);
vec4 myVector(10.0f, 10.0f, 10.0f, 0.0f);
vec4 transformedVector = myMatrix * myVector; // guess the result

/* Scale */
mat4 myScalingMatrix = scale(2.0f, 2.0f ,2.0f);

/* Rotate */
vec3 myRotationAxis( ??, ??, ??);
rotate( angle_in_degrees, myRotationAxis );

/* Transform */
TransformedVector = TranslationMatrix * RotationMatrix * ScaleMatrix * OriginalVector;
```
* performs 
1. scaling 
2. rotation
3. translation

```C
mat4 myModelMatrix = myTranslationMatrix * myRotationMatrix * myScaleMatrix;
vec4 myTransformedVector = myModelMatrix * myOriginalVector;
```

### Model View Projection Matrices
####Model Matrix
![](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/model.png)
* vertices defined relative to object's center
* Move this model
 * apply this matrix to all your vertices at each frame (in GLSL, not in C++!) and everything moves

![](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/model_to_world.png)
* Model Space - vertices defined relatively to center of model
* World Space - vertices defined to center of the world
![](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/M.png)

#### View Matrix
![](http://www.opengl-tutorial.org/wp-content/uploads/2011/04/model_to_world_to_camera.png)
*  initially your camera is at the origin of the World Space
* In order to move the world
> Example - move your camera of 3 units to the right (+X). 
This is equivalent to moving your whole world 3 units to the LEFT (-X)

```C
mat4 CameraMatrix = lookAt(
    cameraPosition, // the position of your camera, in world space
    cameraTarget,   // where you want to look at, in world space (origin)
    upVector        // vec3(0,1,0)
);
```