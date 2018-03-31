The downside with DrawArrays is that you have to specify each vertex of a triangle in your model. A quad may have 4 corners but when a quad is divided in 2 triangles it has 6! With “glDrawElements” we can remove those duplicate vertex definitions. In return we’ll have to tell OpenGL which vertex to use for each triangle by using indices.

To help define how OpenGL should render vertices, use **index buffers** (they define the order in which OpenGL connects vertices in order to make triangles which can be rendered). Rendering with index buffers prevents duplication of vertices, as shown in the image below. This majorly affects performance, especially when it comes to models whose points are shared by several different vertices.

![indexed rendering quad](http://www.opengl-tutorial.org/assets/images/tuto-9-vbo-indexing/indexing1.png)

The process which enables using one vertex over and over is called **indexing**. and is achieved with an **index buffer**.

Using indexing is very simple. First, you need to create an additional buffer, which you fill with the right indices. The code is the same as before, but now, the target in the context is an **ELEMENT_ARRAY_BUFFER**, not an **ARRAY_BUFFER** (this makes sense... a target in the OpenGL context specifies how input data will be used/modified by OpenGL. Since we're performing indexed rather than non-indexed rendering, it makes sense that OpenGL will use vertices differently).
