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

