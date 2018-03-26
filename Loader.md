```java
package renderEngine;

import static org.lwjgl.opengl.GL30.*;
import static org.lwjgl.opengl.GL20.*;
import static org.lwjgl.opengl.GL15.*;
import static org.lwjgl.opengl.GL11.*;

import static utils.BufferUtilities.*;

import java.awt.List;
import java.nio.FloatBuffer;
import java.util.ArrayList;

/**
 * @author Aljoša
 * 
 * This class loads 3D models into memory by storing positional data about the model in a VAO
 *
 */
public class Loader {
	
	private ArrayList<Integer> vaos = new ArrayList<Integer>();
	private ArrayList<Integer> vbos = new ArrayList<Integer>();
	
	public Model loadToVAO(float[] positions) {
		int vaoID = createVAO();
		storeDataInAtrributeList(0, positions);
		unbindVAO();
        return new Model(vaoID, (int) positions.length/3);
	}
	
	private int createVAO() {
		int vaoID = glGenVertexArrays();
		vaos.add(vaoID);
		glBindVertexArray(vaoID);
		return vaoID;
	}
	
	public void cleanUp() {
		for (int vao:vaos) {
			glDeleteVertexArrays(vao);
		}
		
		for (int vbo:vbos) {
			glDeleteBuffers(vbo);
		}
	}
	
	private void storeDataInAtrributeList(int attributeNumber, float[] data) {
		int vboID = glGenBuffers();
		vbos.add(vboID);
		glBindBuffer(GL_ARRAY_BUFFER, vboID);
		FloatBuffer buffer = createFloatBuffer(data);
		glBufferData(GL_ARRAY_BUFFER, buffer, GL_STATIC_DRAW);
		glVertexAttribPointer(attributeNumber, 3, GL_FLOAT, false, 0, 0);
		glBindBuffer(GL_ARRAY_BUFFER, 0);
	}
	
	private void unbindVAO() {
		glBindVertexArray(0);
	}

}
```
## Prerequisites:
  - ArrayList
  - OpenGL object
  - Rendering with OpenGL

## Explanation
This class deals with loading 3D models into memory by storing positional data about the model in a VAO.

The `loadToVAO(float[] positions){...}` takes in positions of the model's vertices, loads them to VAO and returns information about that VAO as an instance of _**Model**_.

`createVAO()` creates an empty VAO by: `int vaoID = glGenVertexArrays()`. (GL30) **public static int glGenVertexArrays()** generates a vertex object array name.

`storeDataInAttributeList(attributeNumber, float[] data)` stores the coordinates of the model's vertices (float[] data) inside one of attribute lists of the VAO. Prior to that, a VBO is created and the model's vertex coordinates data are passed to the VBO.
  - **atributeNumber**: the number of the attribute list of the VAO inside which we want the data to bo stored
  - **float[] data**: an array of coordinates of vertices of the model