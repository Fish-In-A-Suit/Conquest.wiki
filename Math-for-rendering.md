## Homogenous coordinates
Vectors in 3D are usually considered as an (x, y, z) triplet. However, adding a fourth conponent makes vector math much easier. For rotation, making vectors homogenous makes no difference. For translation, however, it makes life hella easier. This fourth component is known as **w**.

  - If w == 1, then the vector (x,y,z,1) is a position in space
  - If w == 0, then the vector (x,y,z,0) is a direction
