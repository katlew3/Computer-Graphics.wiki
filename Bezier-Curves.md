Homework - Wikipedia Page - Bezier Curve

* control points, will be numbers * some functions (coefficients)
* coefficients & control points are the same thing for Bezier form
* when t = 0, you're always in 1st point, t = 1, you're always at last point
 * in this case we have 4 points 3 segments, 
 * trace arc polynomial of deg 3

* Tangent at P0 is exactly the same line between pt 1 & pt 0
* if you draw the control polygon it gets you a caricature of the true curve
* you know what tangent is at the endpoint, you need to look at the next 2 endpts
 * But what if I took 3 points what would that tell me?
 * difference of a difference (2nd difference) of points gives you something that looks like a 2nd derivative
 * Curving of the curve, you'd look at the 1st 3 control points
 * as you outline your curve, those 3 points will give you shape that you're looking for
 * shape = curvature

---
* Put them together
* connect pieces, reuse P3 for the next piece
* to make them smoothly connected you continue line P2 to next one, have it tangent continuous
* really really smooth, look at 1st 3 points
* you can look at shape of control structure to see what type of geometry you're creating
* caricature of the final mathematics exact curve
* Algebraically we see the average of the average

---
> Coefficients of the derivatives are the differences of the coefficients / control pts

* Degree 1 - Linear
* Degree 2 - Quadratic
* Degree 3 - Cubic
* Degree 4 - Quartet

#####Recursive Definition
* subscript > list every point that had some influence on the value
* Jorg used 2 subscripts who's son who is the degree to be resolved
* some of the subscripts was the level at which you were, level 0 was the answer

#####Explicit Definition
* bb form can also be binomial
* our whole probability space adds up 1, breaking it up into pieces that we assoc w/ vertices
* as you walk through probability space, take weights that sum to 1
* attach to it the vertex which is the coefficient / control point
*  **Formula can be written out into B_P0P1P2P3P4P5(t) = B(t) expression**
* Take the sum, as i is changing, you get (1-t)^n P0,
* n choose 0 is 1, 0! = 1
* n choose 1 is n
* n choose 2 is 

#####Polynomial Form
* This is wrong, this is the power form
* _never use the power form for graphics_

<dl>
<dd>Polynomial </dd>
<dt> What is a polynomial as opposed to Bezier form / in power form <br>
 - A polynomial isn't a curve, it's a scalar valued, when you multiply it times those coefficients it gets you to R2 space <br>
- curve it self is something you trace out<br>
- polynomial - function, you only have 1 val for every pt in the domain<br>
- you can differentiate it as often as you want<br>
- polynomial - infinitely differential constant, express it in Bezier form, where it's (1-t)^3 * 3(1-t^2)t
</dl>