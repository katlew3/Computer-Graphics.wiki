* right way to deal w/ this cube is to give it coordinates that were + or - 1
* we must have 8 vertices for this 3D cube
* We can cut this into 6 tetrahedra
* Every vertex has 3 faces surround it
* faces have 4 vertices each

> What object has {4, 3} 4 faces & 3 sided/vertices
* octahedron from a cube
 * For every vertex you're switching the vertices & the faces
 * for every face you put a vertex

* icosa - hedron = 20
 * has 12 vertices, will be the dual of the dodeca
 * close as possible to a sphere
* dodeca - hedron  = 12

* hexagons do not give you curvature

#### Project 1C
* push a button, 
* move it in +-z direction, but on screen nothing happens because your in the orthogonal view
* if you have a perspective world, it will be looking like this
* If you move in orthogonal direction it will just stay where it is
* Change the z coordinate of your points
* then re evaluate, change the x,y,&z
* How do you show that you're changing 
 * black far away
 * white is closer
* we're just going to do 2 of these views (I, II coordinate)
* show the object twice in 1 window
* instead of gong w/ the model view of the different direction, rotate the object
* that's the same thing, whether your camera is moving from a different direction or whether your object has turned
* if you have just 1 object in the scene you can't tell
* inverse operation of the camera is the same thing as moving the camera

* There's the base triangle, equilateral triangle, you intersect on top or bottom
* gives you a square root or something

### Alternative way
* take your red pen
* mark 1 vertex red
* then you go to neighbor vertex, but mark its neighbor red
* do the same thing in each direction
* these 4 points form a tetrahedron
 * a regular tetrahedron
 * connect them
 * points are 2 * a part of them
* give me coordinates of the tetrahedron?

##### Sphere
* either take 
* sphere implicit
 * {x^2 + y^2 + z^2 - 1 = 0}
* This { x^2 + y^2 + z^2 } it's just a polynomial in 3 variables

> Parametric 

* Quadric Surfaces
* when you 1st do the little brothers, you remember the conic sections
* double cone stuck to gether
* conics by slicing
* right straight through the center, you get an X
* Go to a cone in a 4th dimension, cut in a 3D plane
* switch from geometric view to algebraic view
* quadratic equation that said = 0
* [[Wiki Conic Section | http://en.wikipedia.org/wiki/Conic_section]]
 * Cartesian Coordinates
 * quadratic polynomial in power form > 
 * polynomial in 2 variables in degree 2 left hand side of cartesian coordinates equation
* (Dimension of # of variables + the degree) choose dimension
* (Dimension + degree)! / ( (dim)! (deg)! )
* ***Describe conics as the 0 set of polynomials***
* Quadratic polynomial in 3 variables degree 2 - how many terms? 
 * 10 (5 choose 3)
* [[Quadric | http://en.wikipedia.org/wiki/Quadric]]
* Problem - imaginary #'s w/ quadratic polynomials
 * x^2 + 1 = 0

######Task 2
* Translate & Change Projection Matrix 
* If you change it for view matrix it will change it for both
* Matrix is called - product of MVP (model view projection) - wrong name b/c it should really be called PVM - way it's modeled for mathematics
* Mathematics you execute going from right side to left side
* MVP - applies M, then apply V, then apply P
* Beware that MVP really gets executed by M, V, P
* If we don't want to diddle w/ view matrix we do Model Matrix
* Projection Matrix - want to leave it as just the identity w/ 0 put into the z column row / orthogonal matrix 
* Model Matrix 
 * Rotate it -90 around the y axis
* Does it matter if we first rotate & translate, it does matter.
* PVMv
* Yellow dot move around 
* if you have something as nice as spline curves, you can have a camera that moves along in 3 space or an object that follows a race tract
* The dot has the advantage that you don't have to worry about front face
* We just worked on models