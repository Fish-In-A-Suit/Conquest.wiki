OBJ (or .OBJ) is a geometry definition open file format developed by Wavefront Technologies which has been widely adopted. An OBJ file defines the vertices, texture coordinates and polygons that compose a 3D model. It’s a relative easy format to parse since is text based and each line defines an element (a vertex, a texture coordinate, etc.).

Each line in .obj file starts with a token that identifies the type of element it holds:

| token | explanation | example |
| --- | --- | --- |
| # | comment | / |
| v | vertex coordinates (x, y, z) | `v 0.155 0.211 0.32 1.0` |
| vn | vertex normal coordinates (x, y, z) | `vn 0.71 0.21 0.82` |
| vt | texture coordinates (x, y) | `vt 0.500 1` |
| f | polygonal face element (f v1 v2 v3 or f v1/t1/n1 v2/t2/n2 V3/t3/n3) | `f 6 3 1` or `f 6/4/1 3/5/3 7/6/5` |

The token `f` defines a face. With information contained in these lines, the indices array, which is used to tell OpenGL in which order to connect vertices, can be constructed. Note that this .obj parser **only handles faces as triangles** (when exporting .obj models, one must select the checkbox "Triangulate faces").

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

(4) reorder vertices, textures, normals and faces and take care of duplicate vertices

**Important notice**: When creating a model inside a DCC (digital content creation) app, such as Blender, and when texturing that model, one has to mark ie. seams - edges which define where the mesh is "cut apart", so texture can be properly mapped. Vertices at these edges are assigned different texture coordinates, which has to be handled accordingly by the parser.

