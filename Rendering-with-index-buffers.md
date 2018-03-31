To help define how OpenGL should render vertices, use **index buffers** (they define the order in which OpenGL connects vertices in order to make triangles which can be rendered). Rendering with index buffers prevents duplication of vertices, as shown in the image below. This majorly affects performance, especially when it comes to models whose points are shared by several different vertices.

![indexed rendering quad](http://www.opengl-tutorial.org/assets/images/tuto-9-vbo-indexing/indexing1.png)

