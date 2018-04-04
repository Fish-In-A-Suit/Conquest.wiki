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

Then, the **indices** array is bound to a VBO through the method `bindIndicesBuffer(int[] indices` (**NOTE: Move this method to BufferUtilities class**). This method first creates a new VBO object and references it to **indicesVboID**. Then, it adds the int value of the vbo to the **vbos** ArrayList** ( will be used l8r for cleanup purposes). After that, it binds the new vbo into context, therefore enabling operations to be performed on it. Just after that, it creates a new IntBuffer called **indicesBuffer** inside which the contents of the **indices** array are stored. Then, it sends (buffers) that IntBuffer to the currently bound (active) vbo.

A new vertex buffer object for storing the contents of **vertices** is then created (`int verticesVboID = glGenBuffers()`) and added to the ArrayList vbos (will be used l8r for cleanup). Then, as previously, we need some sort of storage (a buffer) to store the contents of **vertices** - they can't be just passed inside the vbo in their raw form. Since the vertices are represented as floats, we'll be using a FloatBuffer. This is achieved by `verticesBuffer = BufferUtilities.storeDataInFloatBuffer(vertices);`. The method **storeDataInFloatBuffer(float[] result)** takes in an array of floats and returns a FloatBuffer populated with the input array, which can be read from (it's flipped). This FloatBuffer is assigned to **verticesBuffer**.

Then, **verticesBuffer** has to be passed inside the vbo **verticesVboID**. To achieve this, first bind (activate) **verticesVboID** by binding it to the GL_ARRAY_BUFFER target in the OpenGL context: `glBindBuffer(GL_ARRAY_BUFFER, verticesVboID);`. Any further buffer-related method calls will now impact the currently bound buffer - the **verticesVboID**. For example, when calling **glBufferData**, it will affect only the currently bound buffer (which is currently in our case **verticesVboID**)

Then, having bound (activated) **verticesVboID**, you need to store the vertex data inside it. This is done with the method **glBufferData(...)**: ` glBufferData(GL_ARRAY_BUFFER, verticesBuffer, GL_STATIC_DRAW);`.

