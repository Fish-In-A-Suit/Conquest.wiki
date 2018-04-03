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