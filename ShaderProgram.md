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
**glCreateProgram** creates an empty program object and returns a non-zero value by which it can be referenced. **A program object is an object to which shader objects can be attached**. This provides a mechanism to specify the shader objects that will be linked to create a program. It also provides a means for checking the compatibility of the shaders that will be used to create a program (for instance, checking the compatibility between a vertex shader and a fragment shader). When no longer needed as part of a program object, shader objects can be detached.

One or more executables are created in a program object by successfully attaching shader objects to it with **glAttachShader**, successfully compiling the shader objects with **glCompileShader**, and successfully linking the program object with **glLinkProgram**. These executables are made part of current state when glUseProgram is called. Program objects can be deleted by calling **glDeleteProgram**. The memory associated with the program object will be deleted when it is no longer part of current rendering state for any context.

### createShader(String shaderPath, int shaderType)
This method is used to create different types of shaders (can be one of GL_VERTEX_SHADER, GL_TESS_CONTROL_SHADER, GL_TESS_EVALUATION_SHADER, GL_GEOMETRY_SHADER, GL_FRAGMENT_SHADER or GL_COMPUTE_SHADER), provided that the path to the shader file in the system is specified.

### createVertexShader(String shaderPath)
This method assigns an int value to the vertexShaderID field, which references the created vertex shader object. First, it declares a new variable called **shaderID** and initializes with the value provided by `glCreateShader(shaderType)`. The method **ps int glCreateShader(int type)** creates an empty shader object and returns a non-zero value by which it can be referenced. A shader object is used to maintain the source code strings that define a file of that shader. The **type** parameter indicates the type of shader to be created.


