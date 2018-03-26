# 2. Rendering with LWJGL (OpenGL)
Submitting vertex data for rendering requires creating a stream of vertices, and then telling OpenGL how to interpret that stream. It stores the **format of the vertex data** as well as the **Buffer Objects (VBOs)** providing the vertex data arrays.

## 2. 1. Vertex array object
A Vertex Array Object (VAO) is an OpenGL Object that stores all of the state needed to supply vertex data. 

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

## 2. 2. Vertex buffer objects
A Vertex Buffer Object (VBO) is the common term for a normal Buffer Object when it is used as a source for vertex array data.

## 2. 3. Shaders



## 1. 4. OpenGL rendering pipeline
![OpenGL rendering pipeline](https://www.khronos.org/opengl/wiki_opengl/images/RenderingPipeline.png)

This image depicts the programmable OpenGL rendering pipeline. Back in the day it was fixed so the programmers were quite restrained regarding rendering. Although it's now more comprehensive, it provides much more flexibility than the fixed rendering pipeline.

### 1. 4. 1. Vertex speicification
Rendering in OpenGL comes down to two main components: **vertex buffer** and **shader**. The vertex buffer is a buffer (an array of bytes in memory), which stores information about various vertices. The difference between the vertex buffer and a normal buffer (for example if an array of chars was to be created - that's a normal buffer - it just stores various bytes of information in memory) is that the vertex buffer resides of the GPU - in the video RAM. 

So the process goes like: define data that represents the model (i. e. vertices), put it inside the GPU's RAM and issue a draw call (CPU: Hey, GPU! Read from that bunch of data that you've got and draw it on the screen!). Furthermore, we can define how the GPU interprets that data in the vertex buffer and puts it onto the screen. This is what the shader does. It is a program that runs on the GPU.

[SilverTiger rendering tutorial](https://github.com/SilverTiger/lwjgl3-tutorial/wiki/Rendering)
## VBOs - Vertex Buffer Objects
[Using VBOs](http://wiki.lwjgl.org/wiki/Using_Vertex_Buffer_Objects_(VBO).html)
[Quad with draw array](http://wiki.lwjgl.org/wiki/The_Quad_with_DrawArrays.html)





## Difference between a framebuffer and a color buffer
The framebuffer contains (often) the depth, stencil, color, and accumulation buffers. The color buffers are the most important part, but they are only one part. You can create more color buffers, and you can also create more framebuffers in OpenGL.

When you say "virtual framebuffer" that sometimes means a framebuffer which is not drawn to the screen (e.g., it is written to disk, or used as a texture).