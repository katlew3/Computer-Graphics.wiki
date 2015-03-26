* non-orthogonal coordinates system
```C
if(coord1 == 0 && ( 0 <= 2 coord <= 1)) {
 located on edge
}
if(coord1 ==1, 2 coord == 0) {
 located at vertex
}
```
* Gouraud shading
 * create smooth lighting on polygonal surfaces without having to calculate lighting for each pixel
 * Using the shading of a triangle as an example, suppose a pure colour is assigned to each vertex. 
 * Using the normalized barycentric coordinates of each point within the triangle, the ratio of colour from each vertex is applied to each pixel.
 * The result is a smooth transition of colour throughout the triangle
![](https://encrypted-tbn3.gstatic.com/images?q=tbn:ANd9GcSXJUNOd0wFjMsK99yDbecQcXwo4PHa-P2yz0Y6lXbQEHweq_z6)

#### 3D Rotation
***
<dl>
<dd><img class="mwe-math-fallback-image-inline tex" alt="
\begin{alignat}{1}
R_x(\theta) &amp;= \begin{bmatrix}
1 &amp; 0 &amp; 0 \\
0 &amp; \cos \theta &amp;  -\sin \theta \\[3pt]
0 &amp; \sin \theta  &amp;  \cos \theta \\[3pt]
\end{bmatrix} \\[6pt]
R_y(\theta) &amp;= \begin{bmatrix}
\cos \theta &amp; 0 &amp; \sin \theta \\[3pt]
0 &amp; 1 &amp; 0 \\[3pt]
-\sin \theta &amp; 0 &amp; \cos \theta \\
\end{bmatrix} \\[6pt]
R_z(\theta) &amp;= \begin{bmatrix}
\cos \theta &amp;  -\sin \theta &amp; 0 \\[3pt]
\sin \theta &amp; \cos \theta &amp; 0\\[3pt]
0 &amp; 0 &amp; 1\\
\end{bmatrix}
\end{alignat}
" src="//upload.wikimedia.org/math/2/8/5/2851c9dc2031127e6dacfb84b96446d8.png"></dd>
</dl>
***
* [Rotate about x,y,z](http://math.kennesaw.edu/~plaval/math4490/rotgen.pdf)
* [Rotate about arbitrary axis](https://www.siggraph.org/education/materials/HyperGraph/modeling/mod_tran/3drota.htm)
* [More equations](http://inside.mines.edu/fs_home/gmurray/ArbitraryAxisRotation/)