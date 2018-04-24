## Homogenous coordinates
Vectors in 3D are usually considered as an (x, y, z) triplet. However, adding a fourth conponent makes vector math much easier. For rotation, making vectors homogenous makes no difference. For translation, however, it makes life hella easier. This fourth component is known as **w**.

  - If w == 1, then the vector (x,y,z,1) is a position in space
  - If w == 0, then the vector (x,y,z,0) is a direction

Note that vectors may represent anything fron colours to the vertices (points) tht define a 3D model. In the case of a model, all vertices (points) are specified locally regarding some point around (or inside) the model, known as the origin/center of the model. Each vertex can then be specified as a vector between the origin and the vertex itself.

## Matrices
Matrices are just arrays witg predefined number of rows and columns. In computer graphics, mostly 4x4 (columns×rows) matrices are used so as to transform the (x,y,z,w) vertices. To transform a vertex, multiply that vertex by the matrix. Yes, order matters! **matrix x vertex = transformed vertex**:
![mtvtmul](http://www.opengl-tutorial.org/assets/images/tuto-3-matrix/MatrixXVect.gif)

Note that matrices have to be in **column-major** order for OpenGL to function correctly. The following picture depicts row-major matrix format (above) and a column-major format (below):
![colrow](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4d/Row_and_column_major_order.svg/340px-Row_and_column_major_order.svg.png)
