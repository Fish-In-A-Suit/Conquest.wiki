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

>The first part of the explanation of the following method is incomplete and wrong, since vertices aren't duplicated. Therefore, the same vertex is assigned different texture coordinates which results in the model texture being rendered  wrongly.





