# Prerequisite knowledge
  - [Rendering with OpenGL](https://github.com/Fish-In-A-Suit/Conquest/wiki/Rendering-with-OpenGL)
  - [Rendering with index buffers](https://github.com/Fish-In-A-Suit/Conquest/wiki/Rendering-with-index-buffers)
  - [Implementation of shaders](https://github.com/Fish-In-A-Suit/Conquest/wiki/Implementation-of-shaders)

# Class layout
## Imports 
  - static org.lwjgl.opengl.GL11.*;
  - static org.lwjgl.opengl.GL15.*;
  - static org.lwjgl.opengl.GL20.*;
  - static org.lwjgl.opengl.GL30.*;

  - shaders.ShaderProgram;
  - utils.FileUtilities;

## Private instance fields
  - ShaderProgram shaderProgram;

## Public instance fields
/

## Constructors
  - Renderer()

## Private methods
/

## Public methods
  - void init()
  - void clear()
  - void render(Window window, Mesh mesh)
  - void cleanup()
  - void runAssertions()

# Explanation
The Renderer class provides the functionality to draw onto the window.

### void init()
This method is responsible for setting up the shaders. As the rest of the rendering process is determined upon successfully created shaders, it should be called prior to the main game loop (more specifically, it is called from the `init()` method of the window.

`shaderProgram = new ShaderProgram();` creates a new instance (object) of the ShaderProgram class. It sets the programID of that instance to a value specified by `glCreateProgram()`. Then, it prints out that programID to console for debugging purposes. The glCreateProgram() method returns 0 if a shader program couldn't be created. Therefore, if programID is 0, an exception "Couldn't create shader! (class ShaderProgram)" is thrown:
```java
	public ShaderProgram() throws Exception {
		programID = glCreateProgram();
		System.out.println("programID: " + programID);
		
		if (programID == 0) {
			throw new Exception("Couldn't create shader! (class ShaderProgram)");
		}
	} 
```
Now, explanation for this piece of code: `shaderProgram.createVertexShader(FileUtilities.loadResource("/shaders/vertexShader.vs"));`. Obviously, the `public void createVertexShader(String shaderPath) throws Exception` is called by the **shaderProgram** instance. The `FileUtilities.loadResource("/shaders/vertexShader.vs")` part specifies the full String file path to the specified file (vertexShader.vs). So, long story short, the **full file path of the vertexShader.vs file is passed into the createVertexShader(String shaderPath) method of class ShaderProgram**.


 