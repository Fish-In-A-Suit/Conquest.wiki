# Prerequisite knowledge

# Class layout
## Imports 
  - static org.lwjgl.opengl.GL20.*;

## Private instance fields
  - final int programID
  - vertexShaderID
  - fragmentShaderID

## Public instance fields
/

## Constructors
  - ShaderProgram() throws Exception

## Private methods

## Protected methods
  - int createShader(String shaderPath, int shaderType) throws Exception

## Public methods
  - void createVertexShader(String shaderPath) throws Exception
  - void createFragmentShader(String shaderPath) throws Exception
  - void link() throws Exception
  - void bind()
  - void unbind()
  - void cleanup()
  - void getProgramID()

# Explanation
At the point of creation of any mesh instance (when it's implemented constructor is called), the value of **programID** is determined by **glCreateProgram()**. If this method returns 0, no program was created, which is handled as an exception:
```java
public ShaderProgram() throws Exception {
	programID = glCreateProgram();
		
	if (programID == 0) {
		throw new Exception("Couldn't create shader!");
	}
} 
```
