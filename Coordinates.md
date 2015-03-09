# Coordinate Spaces
* 2 types of coordinates
 * xyz
 * polynomials of bernstein bezier form
  * this much of 1st polynomial
  * this much of 2nd polynomial

* Taking your standard rgb cube
* looking at it as a cube in 3 space
* entry that you specify as color 
 * 4 tuple in color space - (1,0,0,1)
* White - (1,1,1)

* Take color cube and look along its diagonal
* xyz coordinates to polar coordinates - hue circle
* going into black board - intensity > black to white
* Saturation, 
## Affine Space
* points & vectors, they're 2 different object
* Graphics - vertex > corner of polygon
 * Vertex has location or position, and it has other properties attributes such as texture coordinates / normal associated w/ it

* 4 tuple of x,y,z,w - homogenous 
* Affine space - super set of the purely euclidean space
* Affine space - points - location, vectors - direction (difference between points)
* If I take a linear combination of vectors, 
* Arbritrary of linear combination of points

* Writing a points having a 4th entry 1, last entry = sum of lambda i
* stays a point if the last entry stays 1
* Can you add a vector to a pt > you get a point

#####Translation
* Here's your typical object, what happens to a point when you apply the matrix, it becomes a point again
* x,y,z get an extra t

#####Rotate
* If it has 1 on diagonal you know what axis you're rotating about
* How do you rotate about the x axis? 
 * put a 1 into upper left hand corner, do something else w/ cos & sin

#### Orthographic Projection
* gets rid of the z coordinate, it's the P matrix
* What does the view matrix do?
 * gets multiplied on top of the stack, multiple M, V, P
 * create an MVP matrix where you do the horrible, you first compute the product of matrices and apply it to a vector
 * it's efficient if you apply it to 10,000 vectors,
 * apply it once do - PVMv
##### Plane w/ normal n
* Dealing w/ vector valued objects & points, 
* let's look at all points that satisfy this equation, dot product of [n n n n] * pt = 0
* 4 tuples are good for you 

#####Conic 
* NEED TO LOOK AT WIKI PAGE
* multiply left and from the right, it would have 9 terms, quadratic polynomial x,y
* how many terms does a quadratic polynomial w/ 
* quadratic degree 2, x,y, - 6
* If you multiply this out, you get xy, yx term
* Q - Quadratic
* L - linear

##### Quadric  
* 5 choose 3, 10 different entries
* end up w/ 10 terms, 4D conic cuts

##### Shortcomings of Affine Space for Graphics
* rational function - polynomial / polynomial
* P_i - maps it into 2 entries (R2) etc. etc.
* w_i - scalar values
* Modeling conics
 * express all conics in Bezier form, as long as you make it rational

#####
* CPU - matrix glm
* GPU - built in on shader GPU
* data - take level set where the function that lives on the whole space takes on a certain value
* Quadrics are implicitly represented, set to 0
* Bernstein Bezier - add control points b/c they're always weighted with control points that add up to 1
* Couldn't represent Projections

##### Projective Space, Homogenous Coordinates
* get 1 more coord, don't really care whether it's 0 or 1, when one o these entries is 0
* when you normalize you divide by the last entry, dividing by 0 goes to infinity
 * Blue > additional info

### Perspective Scaling
* 1/k in the 16th entry of our matrix, gives us a scaling by k, inverse operation
* Frustum, Clipping
 * we have the world coordinates and we want to move it to your favorite coordinates
 * squeeze the whole world into it
 * if you're original box was really a box, if it was originally a width of delta x, your world went from - 10 to + 10, and you want to squeeze it so it goes from -1 to + 1, you need to divide by the x component, scale it by 1/10
 * 4th column in glFrustum
 * shift whole thing to center so center = 0
* glPerspective - things that are farther away get smaller
 * AKA non uniform for shortening
  * instead of the standard box, we describe a box by looking in -z direction
  * you have an angle of opening, every point that lies on the line through the origin will be appearing in the same pixel
 * view Plane is nonsense
 * everything inside the open box & nothing else, clipped, sort them by depth (z) some things will not be visible b/c they're occluded by other objects

* perspective scaling w/ respect to z
* multiply matrix * the point
* then you do triple bar > equal to 
* normalize, divide everything by (z/d)
* d - distance in this formula
* if you push your front plane further out, towards the object
* front plane gets closer to object, your object increases in size
* pull front plane farther away, object gets smaller

###### Shortcomings
* homogeneous space - 3 entries, you're in homogeneous 2 space, you need that extra one to make it homogeneous
* They lie on the same line through the origin
* normalize them - get the same top 2 entries
* Working in projective space - we carry around an extra entry, 
 * 0 for a vector 
 * 1 for a pt
* careful - addition doesn't work
* 1 full tuple have another full tuple add them together it won't work
* They are equivalent you must normalize first
* last bullet
 * when you take combination of b_i functions (bezier)
 * make them weights, what you're forming is a convex combo of points
 * need to be careful with adding such 4 points
* deal w/ BB form - 

Is it a circle? 
* It's not a circle 
* 2 points w/ different radius
* circle has the same distance from the center
* even the limit in task 1 will not be a circle
* Task 1 will be degree b-spline curve

HW 2
* separate geometry from connectivity
* 8 vertices
* unit cube

* 4 - 1 face that has 4 vertices, called 0, 1, 3, 2
* how you enumerate - counter clockwise from the outside