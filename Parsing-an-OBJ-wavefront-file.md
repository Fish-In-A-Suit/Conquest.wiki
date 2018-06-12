OBJ (or .OBJ) is a geometry definition open file format developed by Wavefront Technologies which has been widely adopted. An OBJ file defines the vertices, texture coordinates and polygons that compose a 3D model. It’s a relative easy format to parse since is text based and each line defines an element (a vertex, a texture coordinate, etc.).

Each line in .obj file starts with a token that identifies the type of element it holds:

| token | explanation | example |
| --- | --- | --- |
| # | comment | / |
| v | vertex coordinates (x, y, z) | `v 0.155 0.211 0.32 1.0` |
| vn | vertex normal coordinates (x, y, z) | `vn 0.71 0.21 0.82` |
| vt | texture coordinates (x, y) | `vt 0.500 1` |
| f | polygonal face element (f v1 v2 v3 or f v1/t1/n1 v2/t2/n2 V3/t3/n3) | `f 6 3 1` or `f 6/4/1 3/5/3 7/6/5` |

The token `f` defines a face. With information contained in these lines, the indices array can be constructed. Note that this .obj parser **only handles faces as triangles** (when exporting .obj models, one must select the checkbox "Triangulate faces").

---

### How it works
(1) Read all of the lines of a file

(2) Initialize the following storage containers into which parsed values from lines are stored
  - List<Vector3f> **vertices** = new ArrayList<>();
  - List<Vector2f> **textures** = new ArrayList<>();
  - List<Vector3f> **normals** = new ArrayList<>();
  - List<Face> **faces** = new ArrayList<>();

(3) Parse the lines based on the starting token
  - case "v": create a new _**Vector3f**_ out of line data and add it to **vertices**
  - case "vt": create a new _**Vector2f**_ out of line data and add it to **textures**
  - case "vn": create a new _**Vector3f**_ out of line data and add it to **normals**
  - case "f": create a new _**Face**_ out of three PFE tokens (v/vt/vn eg. `8/4/2`) and add it to **faces**

(4) reorder vertices, textures, normals and faces

---

_**Face**_ represents a definition of a face. It is composed by a list of indices groups (since we are dealing with triangles, we will have three indices groups):

![index groups of a face](https://blobscdn.gitbook.com/v0/b/gitbook-28427.appspot.com/o/assets%2F-LAK9UyzFQ1YYLFNUZNX%2F-LAKB-DQUH1vdJpebr5H%2F-LAKB4oWMV41e-eh7lOQ%2Fface_definition.png?generation=1523995180863369&alt=media)

Class _**IndexGroup**_ holds the information for a specific group of indices of a face:
```java
protected static class IdxGroup {
​
    public static final int NO_VALUE = -1;
​
    public int idxPos;
​
    public int idxTextCoord;
​
    public int idxVecNormal;
​
    public IdxGroup() {
        idxPos = NO_VALUE;
        idxTextCoord = NO_VALUE;
        idxVecNormal = NO_VALUE;
        }
}
```

And this is the _**Face**_ class:
```java
protected static class Face {
​
    /**
     * List of idxGroup groups for a face triangle (3 vertices per face).
    */
    private IdxGroup[] idxGroups = new IdxGroup[3];
​
    public Face(String v1, String v2, String v3) {
        idxGroups = new IdxGroup[3];
        // Parse the lines
        idxGroups[0] = parseLine(v1);
        idxGroups[1] = parseLine(v2);
        idxGroups[2] = parseLine(v3);
    }
​
    private IdxGroup parseLine(String line) {
        IdxGroup idxGroup = new IdxGroup();
​
        String[] lineTokens = line.split("/");
        int length = lineTokens.length;
        idxGroup.idxPos = Integer.parseInt(lineTokens[0]) - 1;
        if (length > 1) {
            // It can be empty if the obj does not define text coords
            String textCoord = lineTokens[1];
            idxGroup.idxTextCoord = textCoord.length() > 0 ? Integer.parseInt(textCoord) - 1 : IdxGroup.NO_VALUE;
            if (length > 2) {
                idxGroup.idxVecNormal = Integer.parseInt(lineTokens[2]) - 1;
            }
        }
​
        return idxGroup;
    }
​
    public IdxGroup[] getFaceVertexIndices() {
        return idxGroups;
    }
}
```

