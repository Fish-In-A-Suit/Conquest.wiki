Submitting vertex data for rendering requires creating a stream of vertices, and then telling OpenGL how to interpret that stream. It stores the **format of the vertex data** as well as the **Buffer Objects (VBOs)** providing the vertex data arrays.

Basics summed up: take coordinates of object's vertices, store them in a VBO, create a VAO, store the VBO into one of the attribute lists of the VAO, then use id of the VAO to tell OpenGL to render it's contents.

# OpenGL rendering pipeline
![OpenGL rendering pipeline](https://www.khronos.org/opengl/wiki_opengl/images/RenderingPipeline.png)

This image depicts the programmable OpenGL rendering pipeline. Back in the day it was fixed so the programmers were quite restrained regarding rendering. Although it's now more comprehensive, it provides much more flexibility than the fixed rendering pipeline.


## Vertex speicification
Rendering in OpenGL comes down to two main components: **vertex buffer** and **shader**. The vertex buffer is a buffer (an array of bytes in memory), which stores information about various vertices. The difference between the vertex buffer and a normal buffer (for example if an array of chars was to be created - that's a normal buffer - it just stores various bytes of information in memory) is that the vertex buffer resides of the GPU - in the video RAM. 

So the process goes like: define data that represents the model (i. e. vertices), put it inside the GPU's RAM and issue a draw call (CPU: Hey, GPU! Read from that bunch of data that you've got and draw it on the screen!). Furthermore, we can define how the GPU interprets that data in the vertex buffer and puts it onto the screen. This is what the shader does. It is a program that runs on the GPU.

### Vertex array object
A Vertex Array Object (VAO) is an OpenGL Object which stores one or more vertex buffer objects (VBOs) and is designed to store information for a complete rendered object. It is an object in which you can store data about a 3D model. It has a load of slots in which you can store data and these slots are called AttributeLists (VAO usually has around 16). You store different sets of data into different attribute lists (in one attribute list, you might store all the vertex positions, in another all the colours of the vertices, texture coordinates, normal vector of each vertex, etc). The aforementioned data sets are stored in attribute lists of the VAO as vertex buffer objects - VBOs.

How to access the data? Each VAO has a unique ID. Whenever a VAO is stored in memory, we can access it by using it's ID.

- Creation: **void glGenVertexArrays(GLsizei n​, GLuint arrays​);**
  - **n**: specifies the number of vertex array object names to generate
  - **arrays**: specifies an array in which the generated vertex array object names are stored

- Deletion: **void glDeleteVertexArrays(GLsizei n​, const GLuint arrays​);**
  - **n**: specifies the number of vertex array object names to generate
  - **arrays**: specifies the address of an array containing the n​ names of the objects to be deleted

**glDeleteVertexArrays(...)** deletes **n​** vertex array objects whose names are stored in the array addressed by **arrays**​. Once a vertex array object is deleted it has no contents and its name is again unused.

- Binding: **void glBindVertexArray(GLuint array​);**
  - **array**: specifies the name of the vertex array to bind

**glBindVertexArray(...)** binds the vertex array object with name **array​**. **array**​ is the name of a vertex array object previously returned from a call to **glGenVertexArrays(...)**, or **zero** to break (to unbind) the existing vertex array object binding.

### Vertex buffer objects
A Vertex Buffer Object (VBO) is a memory buffet in the high speed memory of your video card designed to hold information about vertices. In it's simplest explanation, a VBO is just data. Each VBO can be put in a separate attribute list in a VAO. It may contain the following information:
  - coordinates of vertices
  - colours associated with each vertex
  - normals
  - texture coordinates
  - indices

## Vertex shader

# References
- [SilverTiger rendering tutorial](https://github.com/SilverTiger/lwjgl3-tutorial/wiki/Rendering)
- [Using VBOs](http://wiki.lwjgl.org/wiki/Using_Vertex_Buffer_Objects_(VBO).html)
-[Quad with draw array](http://wiki.lwjgl.org/wiki/The_Quad_with_DrawArrays.html)