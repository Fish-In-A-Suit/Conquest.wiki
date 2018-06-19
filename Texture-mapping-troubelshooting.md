### Resources
cube.obj
```
v 1.000000 -1.000000 -1.000000
v 1.000000 -1.000000 1.000000
v -1.000000 -1.000000 1.000000
v -1.000000 -1.000000 -1.000000
v 1.000000 1.000000 -0.999999
v 0.999999 1.000000 1.000001
v -1.000000 1.000000 1.000000
v -1.000000 1.000000 -1.000000
vt 0.2766 0.2633
vt 0.5000 0.4867
vt 0.2766 0.4867
vt 0.7234 0.4867
vt 0.9467 0.2633
vt 0.9467 0.4867
vt 0.0533 0.4867
vt 0.0533 0.2633
vt 0.2766 0.0400
vt 0.5000 0.2633
vt 0.0533 0.7100
vt 0.7234 0.2633
vt 0.0533 0.0400
vt 0.2766 0.7100
vn 0.0000 -1.0000 0.0000
vn 0.0000 1.0000 0.0000
vn 1.0000 -0.0000 0.0000
vn 0.0000 -0.0000 1.0000
vn -1.0000 -0.0000 -0.0000
vn 0.0000 0.0000 -1.0000
f 2/1/1 4/2/1 1/3/1
f 8/4/2 6/5/2 5/6/2
f 5/7/3 2/1/3 1/3/3
f 6/8/4 3/9/4 2/1/4
f 3/10/5 8/4/5 4/2/5
f 1/3/6 8/11/6 5/7/6
f 2/1/1 3/10/1 4/2/1
f 8/4/2 7/12/2 6/5/2
f 5/7/3 6/8/3 2/1/3
f 6/8/4 7/13/4 3/9/4
f 3/10/5 7/12/5 8/4/5
f 1/3/6 4/14/6 8/11/6
```
### Explanation
When the obj file is read up until the lines beginning with `f`, the following occurs:
  - construct a new _**Vector3f**_ out of data of each of the lines starting with `f` and add it to **vertices** ArrayList
  - construct a new _**Vector2f**_ out of data of each of the lines starting with `vt` and add it to **textures** ArrayList
  - construct a new _**Vector3f**_ out of data of each of the lines starting with `vn` and add it to **normals** ArrayList

When the above is performed, the individual ArrayLists look like:

**vertices**:
```
(0) 1.000000 -1.000000 -1.000000
(1) 1.000000 -1.000000 1.000000
(2) -1.000000 -1.000000 1.000000
(3) -1.000000 -1.000000 -1.000000
(4) 1.000000 1.000000 -0.999999
(5) 0.999999 1.000000 1.000001
(6) -1.000000 1.000000 1.000000
(7) -1.000000 1.000000 -1.000000
```
**textures**:
```
(0) 0.2766 0.2633
(1) 0.5000 0.4867
(2) 0.2766 0.4867
(3) 0.7234 0.4867
(4) 0.9467 0.2633
(5) 0.9467 0.4867
(6) 0.0533 0.4867
(7) 0.0533 0.2633
(8) 0.2766 0.0400
(9) 0.5000 0.2633
(10) 0.0533 0.7100
(11) 0.7234 0.2633
(12) 0.0533 0.0400
(13) 0.2766 0.7100
```
>the **normals** ArrayList is excluded since it's not necessary for texture mapping

---

// this is wrong, since you have to duplicate positional vectors for vertices and it's therefore too fast to define sizes of arrays for textures and normals based on how much positional vectors for vertices there are at this moment

Then, the size of **texturesArray** (the final array which holds ordered texture coordinates) and **normalsArray** are created based on the amount of vertices (which is given by their positions, which are held in **vertices** ArrayList):
```java
int numVertices = vertices.size();
texturesArray = new float[numVertices*2];
normalsArray = new float[numVertices*3];
```

---

Lines starting with `f` define so-called **face elements**. These are defined using vertex positional vector (**VPV**), texture and normal indices. In the case for this parser, all, a VPV, texture coordinate and normal vector are used to define a face element:  `f v1/vt1/vn1 v2/vt2/vn2 v3/vt3/vn3`. Based on this lines, data for VPVs, texture coordinates and normals is sorted from ArrayLists to corresponding arrays of corresponding type (float or int) and then passed to the constructor (for **GameEntity**) to create a new renderable model.

When the lines starting with f are read, each line is first split into a String array based on spacebar elements. For example, if line `f 8/4/2 6/5/2 5/6/2` is split based on spacebar elements, the String array would comprise of the following strings: `f`, `8/4/2`, `6/5/2`, `5/6/2`.

Then, each of the String-defined number-clusters (which defines attributes for one vertex of a face), is split into a separate String array based on slash elements. For example if String `8/4/2` is split based on slashes, then the resulting String array comprises of the following Strings: `8`, `4`, `2`. Then, this last String array which only contains numbers (actually indices, which point to which VPV, texture coordinate and normal vector should be used for the corresponding vertex of the corresponding face) is sent to the **processVertex** method.

>The first part of the explanation of the following method is incomplete and wrong, since vertices aren't duplicated. Therefore, the same vertex is assigned different texture coordinates which results in the model texture being rendered  wrongly.

**processVertexprocessVertex(String[] vertexData, List<Integer> indices, List<Vector2f> textures, List<Vector3f> normals, float[] textureArray, float[] normalsArray)**
  - **vertexData**: A String array specifying attributes for one vertex of a face
  - **indices**: An ArrayList of indices, ie numbers that tell OpenGL how vertices should be connected with one another
  - **textures**: An ArrayList of texture coordinates, which are not yet in correct order
  - **normals**: An ArrayList of normal vectors, which are not yet in correct order
  - **textureArray**: An empty float array which is to be populated with texture coordinates in correct order
  - **normalsArray**: An empty float array which is to be populated with normal vector components in correct order

This method first defines which VPV is used for that vertex of the face out of the first String of **vertexData** (which in fact refers to the vertex positional vector of that face). Since OpenGL connects vertices by defining their position (and only after that their texture coordinate and normal vectors), this first number of **vertexData** is considered and index and should therefore be added to **indices** ArrayList:

```java
int currentVertexPointer = Integer.parseInt(vertexData[0]) - 1;
indices.add(currentVertexPointer);
```

>Note that 1 is substracted from the indices defining VPVs, texture coordinates and normal vectors, since indexing in wavefront file format starts with 1, whereas indexing in Java starts at 0.

Corresponding texture coordinates for the face are then "extracted" from the **textures** ArrayList (where all texture coordinates are stored as _**Vector2f**_-s) based on the second number of **vertexData**. This data has to be stored in **textureArray** (which is a float array, since this is what OpenGL uses to perform texture mapping). The index of **textureArray** where texture coordinates for a specific vertex should be stored are determined by the index of that vertex (which had been resolved from the first number of **vertexData**). However, since each vertex has two associated vertex coordinates, the index of the vertex has to be multiplied by two:

```java
Vector2f currentTex = textures.get(Integer.parseInt(vertexData[1]) - 1);
textureArray[currentVertexPointer*2] = currentTex.x;
textureArray[currentVertexPointer*2 + 1] = 1.0f - currentTex.y;
```





