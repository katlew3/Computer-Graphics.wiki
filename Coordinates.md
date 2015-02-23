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

