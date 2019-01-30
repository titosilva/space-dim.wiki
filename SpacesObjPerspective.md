# Trying to make things simple

The perspective method I used is simply an application of triangles similarity. This leads us to a vectorial equation:

 K = (v.r/|r|²).r
 p = (v - k)/|k|

Where v is the vector being projected, r is the camera direction vector, the '.' is scalar multiplication(dot product), k is just other vector, to make the equation easier to write :laughing:, and p is the final vector generated, which is one dimension smaller than the original. What this equation does is take the vector v, make its projection over the camera direction vector ( v.r/|r|² is the factor that, when multiplied by the vector r, gives the component of the vector v in the direction of r), and makes a triangle similarity, dividing the component(perpendicular to r) of v by the norm of the vector v.

As the camera has a position too, the vector v used is the difference between the original vector and the camera position vector. It is important to say that the points behind the camera would have a projection too, so in the implementation it is important to make sure the points with negative projection(v.r/|r|²) will not be drawn.

## For Multidimensional things
In the code of the SpacesObjPerspective file, the function perspective does not forbid any dimensions. This means you can use some kind of "n-dimensional" perspective. I added this possibility just for fun! :rofl:
