Submitting vertex data for rendering requires creating a stream of vertices, and then telling OpenGL how to interpret that stream. It stores the **format of the vertex data** as well as the **Buffer Objects (VBOs)** providing the vertex data arrays.

Basics summed up: 
  - take coordinates of object's vertices
  - store them in a VBO
  - create a VAO
  - store the VBO into one of the attribute lists of the VAO
  - use id of the VAO to tell OpenGL to render it's contents.

# OpenGL rendering pipeline
![OpenGL rendering pipeline](https://www.khronos.org/opengl/wiki_opengl/images/RenderingPipeline.png)

This image depicts the programmable OpenGL rendering pipeline. Back in the day it was fixed so the programmers were quite restrained regarding rendering. Although it's now more comprehensive, it provides much more flexibility than the fixed rendering pipeline.


## Vertex speicification
**Setting up a VAO, or any other object for that matter, follows the following rules**:
  - Request a memory location (returns integer number, the ID of the object)
  - Bind the object using the ID
  - Manipulate the object (the object is whichever object OpenGL is currently bound to=
  - Unbind the currently bound object using the ID

Make sure not to forget to unbind the objects (VAOs, VBOs) once they are no longer needed!

### Defining the vertices
OpenGL draws anything in triangles. !** Vertices need to be ordered in a counter-clockwise order**! The default OpenGL coordinate system goes from -1 to 1 in all axes. This coordinate system is mapped to the entire screen:
![OpenGL default coordinates](http://wiki.lwjgl.org/images/5/53/Defaultcoordinates.png)

Before using the vertices by OpenGL methods, they have to be wrapped in a bytebuffer (usually of type FloatBuffer). Make sure to flip the FloatBuffer once you are done writing to it!

Make sure to keep track of the vertex count, as this will be needed by the **glDrawArrays()** method.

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
A Vertex Buffer Object (VBO) is a memory buffet in the high speed memory of your video card designed to hold information about vertices. In it's simplest explanation, a VBO is just data. It may contain the following information:
  - coordinates of vertices
  - colours associated with each vertex
  - normals
  - texture coordinates
  - indices

### Rendering with VAOs, VBOs and glDrawArrays
Rendering to the window oconsists of two parts: submitting vertices to memory (this operation is performed only once) and actually rendering those vertices on the window (this operation is performed inside the main loop).

**a) Submitting vertices to memory**
  1. Initialize a float array of vertices:
```java
    float[] vertices = {
                // Left bottom triangle
                -0.5f, 0.5f, 0f,
                -0.5f, -0.5f, 0f,
                0.5f, -0.5f, 0f,
                // Right top triangle
                0.5f, -0.5f, 0f,
                0.5f, 0.5f, 0f,
                -0.5f, 0.5f, 0f
    };
```
  2. Store this array of vertices in a floatbuffer and prepare it to be read from (flip it):
```java
        FloatBuffer verticesBuffer = BufferUtils.createFloatBuffer(vertices.length);
        verticesBuffer.put(vertices);
        verticesBuffer.flip();
```
  3. Create a new vertex array object in memory and select (bind) it:
```java
        vaoId = glGenVertexArrays();      
        glBindVertexArray(vaoId);
```
  4. Create a new VBO in memory and select (bind) it:
```java
        vboId = glGenBuffers();
        glBindBuffer(GL_ARRAY_BUFFER, vboId);
```
  5. Send the data from the floatbuffer which contains vertices to the currently selected VBO and specify the frequency of data usage (third parameter):
```java
    glBufferData(GL_ARRAY_BUFFER, verticesBuffer, GL_STATIC_DRAW);
```
To put the data in the VBO, use the **glBufferData(...)** method. Take note of the following params:
  - the type (we're using GL_ARRAY_BUFFER, a default definition for generic data)
  - the buffer (the FloatBuffer that hold the positions of the vertices)
  - the usage (our vertices won't move or change, so the usage is GL_STATIC_DRAW)

  6. Put the VBO in one of the attribute lista of the VAO:
```java
    glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0);
```
When putting a VBO in an attribute list of a certain VAO you should first bind the VAO and then call **glVertexAttribPointer(...)** which needs the ID of the list (0 to 15 by default). When using the **glVertexAttribPointer(...)**, which puts the VBO in a specified attribute list of the VAO, you have to be familiar with the following parameters:
  - Index of the attribute lsit (0 in our case)
  - How many values define one data definition (3 floats per one vertex in our case)
  - What types the values have (floats in our case)
  - The stride and offset (set them to 0, not dealing with interleaving data atm)

  7. Deselect the VBO and VAO (bind both to 0)
```java
        glBindBuffer(GL_ARRAY_BUFFER, 0);
        glBindVertexArray(0);
```
Taken all of the above knowledge:
```java
// Create a new Vertex Array Object in memory and select it (bind)
// A VAO can have up to 16 attributes (VBO's) assigned to it by default
vaoId = GL30.glGenVertexArrays();
GL30.glBindVertexArray(vaoId);
 
// Create a new Vertex Buffer Object in memory and select it (bind)
// A VBO is a collection of Vectors which in this case resemble the location of each vertex.
vboId = GL15.glGenBuffers();
GL15.glBindBuffer(GL15.GL_ARRAY_BUFFER, vboId);
GL15.glBufferData(GL15.GL_ARRAY_BUFFER, verticesBuffer, GL15.GL_STATIC_DRAW);
// Put the VBO in the attributes list at index 0
GL20.glVertexAttribPointer(0, 3, GL11.GL_FLOAT, false, 0, 0);
// Deselect (bind to 0) the VBO
GL15.glBindBuffer(GL15.GL_ARRAY_BUFFER, 0);
 
// Deselect (bind to 0) the VAO
GL30.glBindVertexArray(0);
```

## Rendering with glDrawArrays
The glDrawArrays(...) method needs the following params:
  - how to draw the vertices (for example, GL_TRIANGLES)
  - the first index (start from the beginning at 0)
  - The vertex count (number of vertices of the model)

OpenGL must also have the VAO (and as a result the linked VBO’s) active in memory so we’ll have to bind them before drawing. Our VBO is linked with the attribute list 0 of our VAO, so we’ll have to enable that list as well. When we’ve drawn our quad we’ll unbind and disable everything again. The render code is this:
```java
GL11.glClear(GL11.GL_COLOR_BUFFER_BIT);
 
// Bind to the VAO that has all the information about the quad vertices
GL30.glBindVertexArray(vaoId);
GL20.glEnableVertexAttribArray(0);
 
// Draw the vertices
GL11.glDrawArrays(GL11.GL_TRIANGLES, 0, vertexCount);
 
// Put everything back to default (deselect)
GL20.glDisableVertexAttribArray(0);
GL30.glBindVertexArray(0);
```

## Cleaning up the memory
Before the application exits:
```
// Disable the VBO index from the VAO attributes list
GL20.glDisableVertexAttribArray(0);
 
// Delete the VBO
GL15.glBindBuffer(GL15.GL_ARRAY_BUFFER, 0);
GL15.glDeleteBuffers(vboId);
 
// Delete the VAO
GL30.glBindVertexArray(0);
GL30.glDeleteVertexArrays(vaoId);
```

## Vertex shader



# Terminology
  - **shader**: a program that runs on the GPU which defines how the GPU interprets the data in the vertex buffer and how it is renderer

# References
- [SilverTiger rendering tutorial](https://github.com/SilverTiger/lwjgl3-tutorial/wiki/Rendering)
- [Using VBOs](http://wiki.lwjgl.org/wiki/Using_Vertex_Buffer_Objects_(VBO).html)
-[Quad with draw array](http://wiki.lwjgl.org/wiki/The_Quad_with_DrawArrays.html)