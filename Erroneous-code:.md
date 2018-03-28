The goal is to get two quads render to the screen:

Main class
```java
package main;

import static org.lwjgl.glfw.GLFW.*;

import renderEngine.Mesh;
import renderEngine.Renderer;
//import input.Input;

import renderEngine.Window;

public class Main implements Runnable {
	private boolean running = false;
	private Thread renderingThread;

	private Window window = new Window();
	private Renderer renderer = new Renderer();
	private Mesh mesh;
	
	float positions[] = {
			// Left bottom triangle
            -0.5f, 0.5f, 0f,
            -0.5f, -0.5f, 0f,
            0.5f, -0.5f, 0f,
            // Right top triangle
            0.5f, -0.5f, 0f,
            0.5f, 0.5f, 0f,
            -0.5f, 0.5f, 0f
	};

	private void start() {
		running = true;
		renderingThread = new Thread(this, "renderingThread");
		renderingThread.start();
		
	}
	
	public void run() {
		window.init();
		setupMesh(positions);
		
		long lastTime = System.nanoTime();
		double delta = 0.0;
		double ns = 1000000000.0 / 60.0;
		long timer = System.currentTimeMillis();
		int updates = 0;
		int frames = 0;
		
		while(running) {
			long now = System.nanoTime();
			delta += (now - lastTime) / ns;
			lastTime = now;
					
			if (delta >= 1.0) {
				update();
				updates ++;
				delta--;
			}
			renderer.clear();
		    renderer.render(window, mesh);
			frames++;
					
			if (System.currentTimeMillis() - timer > 1000) {
				timer += 1000;
				System.out.println(updates + " ups, " + frames + " fps");
				updates = 0;
				frames = 0;
				runAssertions();
			}
					
			if(glfwWindowShouldClose(window.windowHandle)) {
				glfwTerminate();
				running = false;

				glfwDestroyWindow(window.windowHandle);
				window.keycallback.free();
			}
		}
				
	}
	
	public void update() {
		glfwSwapBuffers(window.windowHandle);
		glfwPollEvents();
		
		if (window.keys[GLFW_KEY_SPACE] == true) {
			System.out.println("SPACEBAR was pressed");
		}
	}
	
	public void setupMesh(float[] vertices) {
		mesh = new Mesh(vertices);
	}
	
	public void runAssertions()  {
		if (mesh == null)  {
			System.out.println("Mesh == null!");
		} else  {
			System.out.println("Mesh exists");
		}
		
		System.out.println("vaoID of mesh: " + mesh.getVaoID());
		System.out.println("Width: " + window.getWidth() + ", Height: " + window.getHeight() );
	}
	
	public static void main(String[] args) {
		new Main().start();
	}	
}
```

Window class:
```java
package renderEngine;

import static org.lwjgl.glfw.GLFW.*;
import static org.lwjgl.opengl.GL11.*;
import static org.lwjgl.system.MemoryUtil.*;

import org.lwjgl.glfw.GLFWKeyCallback;
import org.lwjgl.glfw.GLFWVidMode;
import org.lwjgl.opengl.GL;

//import input.Input;

public class Window {
	public long windowHandle;
	public GLFWKeyCallback keycallback;
	
	private int width = 1920;
	private int height = 1080;
	private String title = "Conquest" ;
	
	private boolean resized = false;
	
	public boolean[] keys = new boolean[35565];

	
	public void init() {
		if(!glfwInit()) {
			throw new IllegalStateException("Unable to initialize GLFW!");
		}
		
		glfwDefaultWindowHints();
		glfwWindowHint(GLFW_VISIBLE, GL_FALSE);
		glfwWindowHint(GLFW_RESIZABLE, GL_TRUE);
		glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
		glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 2);
		glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
		glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GLFW_TRUE);
		
		windowHandle = glfwCreateWindow(width, height, title, NULL, NULL);
		
		if(windowHandle == NULL) {
			throw new RuntimeException("Failed to create the GLFW window!");
		}
		
		glfwSetFramebufferSizeCallback(windowHandle, (window, width, height) -> {
			this.width = width;
			this.height = height;
			this.setResized(true);
		});
		
		glfwSetKeyCallback(windowHandle, keycallback = GLFWKeyCallback.create((window, key, scancode, action, mods) -> {
			if (action != GLFW_RELEASE) {
				keys[key] = true;
			} else {
				keys[key] = false;
			}
		}));
		
		GLFWVidMode vidmode = glfwGetVideoMode(glfwGetPrimaryMonitor());
		glfwSetWindowPos(windowHandle, (vidmode.width() - width) / 2, (vidmode.height() - height) / 2 );
		
		// DEPR: glfwSetKeyCallback(windowHandle, new Input());
		
		glfwMakeContextCurrent(windowHandle);
		glfwShowWindow(windowHandle);
		
		GL.createCapabilities();
		
		glEnable(GL_DEPTH_TEST);
		
		System.out.println("OpenGL version: " + glGetString(GL_VERSION));
	}
	
	public void setResized(boolean resized) {
		this.resized = resized;
	}
	

	public boolean isResized() {
		return false;
	}

	public int getWidth() {
		return width;
	}

	public int getHeight() {
		return height;
	}

}
```

Mesh class:
```java
package renderEngine;

import java.nio.FloatBuffer;
import static org.lwjgl.opengl.GL11.*;
import static org.lwjgl.opengl.GL15.*;
import static org.lwjgl.opengl.GL20.*;
import static org.lwjgl.opengl.GL30.*;

import org.lwjgl.BufferUtils;

public class Mesh {
	private int vaoID;
	private int verticesVboID;
	private int vertexCount;
	private FloatBuffer verticesBuffer;
	
	public Mesh(float[] vertices) {
		// FloatBuffer verticesBuffer = null;

			vertexCount = vertices.length/3;
			
			vaoID = glGenVertexArrays();
			glBindVertexArray(vaoID);
			
			verticesVboID = glGenBuffers();
			
			verticesBuffer = BufferUtils.createFloatBuffer(vertices.length);
			verticesBuffer.put(vertices);
			checkVerticesBufferContent();
			verticesBuffer.flip();

			System.out.println("Number of vertices: " + vertexCount);
			
			glBindBuffer(GL_ARRAY_BUFFER, verticesVboID);
			glBufferData(GL_ARRAY_BUFFER, verticesBuffer, GL_STATIC_DRAW);
			glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0);
			
			glBindBuffer(GL_ARRAY_BUFFER, 0);
			glBindVertexArray(0);

	}

	public int getVaoID() {
		return vaoID;
	}

	public int getVertexCount() {
		return vertexCount;
	}
	
	public int getVerticesVboID() {
		return verticesVboID;
	}
	
	public void checkVerticesBufferContent() {
		System.out.println("The contents of verticesBuffer:"
				+ "[0]: " + verticesBuffer.get(0) + ", "
				+ "[1]: " + verticesBuffer.get(1) + ", "
				+ "[2]: " + verticesBuffer.get(2) + ", "
				+ "[3]: " + verticesBuffer.get(3) + ", "
				+ "[4]: " + verticesBuffer.get(4) + ", "
				+ "[5]: " + verticesBuffer.get(5) + ", "
				+ "[6]: " + verticesBuffer.get(6) + ", "
				+ "[7]: " + verticesBuffer.get(7) + ", "
				+ "[8]: " + verticesBuffer.get(8) + ", "
				+ "[9]: " + verticesBuffer.get(9) + ", "
				+ "[10]: " + verticesBuffer.get(10) + ", "
				+ "[11]: " + verticesBuffer.get(11) + ", "
				);
		
		if(verticesBuffer.hasArray()) {
			System.out.println("verticesBuffer is backed by an accessible float array");
		} else {
			System.out.println("verticesBuffer isn't backed by an accessible float array!");
		}
	}
	
	public void cleanUp() {
		glDisableVertexAttribArray(0);
		
		glBindBuffer(GL_ARRAY_BUFFER, 0);
		glDeleteBuffers(verticesVboID);
		
		glBindVertexArray(0);
		glDeleteVertexArrays(vaoID);
	}

}
```

Renderer class:
```java
package renderEngine;

import static org.lwjgl.opengl.GL11.*;
import static org.lwjgl.opengl.GL20.*;
import static org.lwjgl.opengl.GL30.*;
/**
 * 
 * @author Aljoša
 * 
 * This class deals with rendering to the window
 */

public class Renderer {
	public void clear() {
		glClearColor(0.0f, 0.0f, 0.0f, 0.0f);
		glClear(GL_COLOR_BUFFER_BIT | GL_DEPTH_BUFFER_BIT);
	}
	
	public void render(Window window, Mesh mesh) {
		if (window.isResized()) {
			glViewport(0, 0, window.getWidth(), window.getHeight());
			window.setResized(false);
		}
		System.out.println("vaoID of mesh prior to binding it in the render(...) method: " + mesh.getVaoID());
		
		glBindVertexArray(mesh.getVaoID());
		glEnableVertexAttribArray(0);

        System.out.println("vertexCount of mesh prior to glDrawArrays: " + mesh.getVertexCount());
		
		glDrawArrays(GL_TRIANGLES, 0, mesh.getVertexCount());
		glDisableVertexAttribArray(0);
		glBindVertexArray(0);
	}

}
```

The above classes all make up the program that should open a glfw window, set it's background colour to black and render two triangles to form a squad.

The working code, all jumbled up in one class:
```java
package quad;

import java.nio.FloatBuffer;
 
import org.lwjgl.BufferUtils;
import org.lwjgl.glfw.GLFWVidMode;
import org.lwjgl.opengl.GL;

import static org.lwjgl.system.MemoryUtil.*;
import static org.lwjgl.glfw.GLFW.*;
import static org.lwjgl.opengl.GL11.GL_FALSE;
import static org.lwjgl.opengl.GL11.GL_TRUE;

import static org.lwjgl.opengl.GL.*;
import static org.lwjgl.opengl.GL11.*;
import static org.lwjgl.opengl.GL15.*;
import static org.lwjgl.opengl.GL20.*;
import static org.lwjgl.opengl.GL30.*;

 
public class Quad {
    // Entry point for the application
    public static void main(String[] args) {
        new Quad().start();
    }
     
    // Setup variables
    private long window;
    private final String WINDOW_TITLE = "The Quad: glDrawArrays";
    private final int WIDTH = 1920;
    private final int HEIGHT = 1080;
    // Quad variables
    private int vaoId = 0;
    private int vboId = 0;
    private int vertexCount = 0;
    
    private boolean running = false;
     
    public void start() {
    	running = true;
    	setupOpenGL();
    	setupQuad();
    	
        while (running) {
            loopCycle();
            update();
            
            // System.out.println(glGetError()); - always 0 if there are no error
            if(glfwWindowShouldClose(window)) {  
            	running = false;
            }
        }
        
        destroyOpenGL();
    }
     
    public void setupOpenGL() {
		if(!glfwInit()) {
			throw new IllegalStateException("Unable to initialize GLFW!");
		}
		
    	glfwDefaultWindowHints();
		glfwWindowHint(GLFW_VISIBLE, GL_FALSE);
		glfwWindowHint(GLFW_RESIZABLE, GL_TRUE);

    	window = glfwCreateWindow(WIDTH, HEIGHT, WINDOW_TITLE, NULL, NULL);
    	if (window == NULL) {
    		throw new RuntimeException("Cannot create window!");
    	}
    	
    	glfwMakeContextCurrent(window);
    	
		GLFWVidMode vidmode = glfwGetVideoMode(glfwGetPrimaryMonitor());
		glfwSetWindowPos(window, (vidmode.width() - WIDTH) / 2, (vidmode.height() - HEIGHT) / 2);
    	glfwShowWindow(window);
    	
    	
    	GL.createCapabilities();

        //glClearColor(0.0f, 0.0f, 0.0f, 0.0f); //specified in the cycle loop

        //glViewport(0, 0, WIDTH, HEIGHT);
    }
     
    public void setupQuad() {       
        // OpenGL expects vertices to be defined counter clockwise by default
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
        // Sending data to OpenGL requires the usage of (flipped) byte buffers
        FloatBuffer verticesBuffer = BufferUtils.createFloatBuffer(vertices.length);
        verticesBuffer.put(vertices);
        
        if(verticesBuffer.hasArray() == true) {
        	System.out.println("verticesBuffer is backed by an accessible array");
        } else {
        	System.out.println("verticesBuffer isn't backed by an accessible array");
        }
        
        verticesBuffer.flip();
         
        vertexCount = 6;
         
        // Create a new Vertex Array Object in memory and select it (bind)
        // A VAO can have up to 16 attributes (VBO's) assigned to it by default
        vaoId = glGenVertexArrays();
        
        glBindVertexArray(vaoId);
         
        // Create a new Vertex Buffer Object in memory and select it (bind)
        // A VBO is a collection of Vectors which in this case resemble the location of each vertex.
        vboId = glGenBuffers();
        glBindBuffer(GL_ARRAY_BUFFER, vboId);
        glBufferData(GL_ARRAY_BUFFER, verticesBuffer, GL_STATIC_DRAW);
        
        //start to comment out this if section A is to be enabled
        // Put the VBO in the attributes list at index 0
        glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0);
        // Deselect (bind to 0) the VBO
        glBindBuffer(GL_ARRAY_BUFFER, 0);
         
        // Deselect (bind to 0) the VAO
        glBindVertexArray(0);
        
        
    }
     
    public void loopCycle() {
    	/*sectionA - beginning
    	glEnableVertexAttribArray(0);
    	glBindBuffer(GL_ARRAY_BUFFER, vaoId);

    	 // Put the VBO in the attributes list at index 0
        glVertexAttribPointer(0, 3, GL_FLOAT, false, 0, 0);
        
        glDrawArrays(GL_TRIANGLES, 0, 3);
        
        glDisableVertexAttribArray(0);
        // Deselect (bind to 0) the VBO
        glBindBuffer(GL_ARRAY_BUFFER, 0);
        
        // Deselect (bind to 0) the VAO
        glBindVertexArray(0);
        sectionA - end*/
        
    	//clear the colour buffer
    	glClearColor(0.0f, 0.0f, 0.0f, 0.0f);
        glClear(GL_COLOR_BUFFER_BIT);
        
         
        // Bind to the VAO that has all the information about the quad vertices
        glBindVertexArray(vaoId);
        //If enabled, the values in the generic vertex attribute array will be accessed and used for rendering when calls are made to vertex array commands
        //such as glDrawArrays, glDrawElements, glDrawRangeElements, glMultiDrawElements, or glMultiDrawArrays.
        glEnableVertexAttribArray(0);
         
        // Draw the vertices
        glDrawArrays(GL_TRIANGLES, 0, vertexCount);
         
        // Put everything back to default (deselect)
        glDisableVertexAttribArray(0);
        glBindVertexArray(0);
        
    }
     
    public void destroyOpenGL() {       
        // Disable the VBO index from the VAO attributes list
        glDisableVertexAttribArray(0);
         
        // Delete the VBO
        glBindBuffer(GL_ARRAY_BUFFER, 0);
        glDeleteBuffers(vboId);
         
        // Delete the VAO
        glBindVertexArray(0);
        glDeleteVertexArrays(vaoId);
         
        glfwDestroyWindow(window);
        glfwTerminate();
    }
    
    public void update() {  
    	glfwSwapBuffers(window);
    	glfwPollEvents();
    }
}
```
FIX TO THE PROBLEM: the two triangles in my application are actually drawn, but in black colour. Since the colour of the background is black, they can't be seen. To fix it, change glClearColor(0.0f, 0.0f, 0.0f, 0.0f) to glClearColor(1.0f, 1.0f, 1.0f, 1.0f) and see the results 💃💯 now just figure out how to change the colour of the drawn triangles and that's it


