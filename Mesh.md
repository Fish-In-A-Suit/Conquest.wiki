# Prerequisite knowledge
  - [Rendering with OpenGL](https://github.com/Fish-In-A-Suit/Conquest/wiki/Rendering-with-OpenGL)

# Class layout
## Imports 
* import java.nio.FloatBuffer;
* import java.nio.IntBuffer;
* import java.util.ArrayList;

* import static org.lwjgl.opengl.GL11.*;
* import static org.lwjgl.opengl.GL15.*;
* import static org.lwjgl.opengl.GL20.*;
* import static org.lwjgl.opengl.GL30.*;

## Private instance fields
* int vaoID;
* int verticesVboID;
* int indicesVboID;
* int vertexCount;
* FloatBuffer verticesBuffer;

## Public instance fields

## Package acces instance fields
* ArrayList<Integer> vaos
* ArrayList<Integer> vbos

## Constructors
* public Mesh(float[] vertices, int[] indices)

## Private methods
* void bindIndicesBuffer(int[] indices)

## Public methods
* int getVaoID()
* int getVertexCount()
* int getVerticesVboID()
* int getIndicesVboID()
* void checkVerticesBufferContent(float[] vertices)

# Explanation
The Mesh class represents a way to create objects which can be drawn to the screen. The vertex attribute of the mesh delivers all of the information the renderer needs for rendering that object (currently that's indices and shaders).

## Instance creation
The constructor `Mesh(float[] vertices, int[] indices)` enables you to pass the corresponding arrays of vertices and indices to the creation process of the Mesh instance. 

First, it sets the value of **vertexCount** to match the number of indices (`vertexCount = indices.length)).Then, a new vertex array object is created and bound to the context:
``` java
vaoID = glGenVertexArrays();
vaos.add(vaoID);
glBindVertexArray(vaoID);
``` 

Then, the **indices** array is bound to a VBO through the method `bindIndicesBuffer(int[] indices` (**NOTE: Move this method to BufferUtilities class). This method first creates a new VBO object and references it to **indicesVboID**. Then, it adds the int value of the vbo to the **vbos** ArrayList** ( will be used l8r for cleanup purposes). After that, it binds the new vbo into context, therefore enabling operations to be performed on it. Just after that, it creates a new IntBuffer called **indicesBuffer** inside which the contents of the **indices** array are stored. Then, it sends (buffers) that IbtBuffer to the currently bound (active) vbo.