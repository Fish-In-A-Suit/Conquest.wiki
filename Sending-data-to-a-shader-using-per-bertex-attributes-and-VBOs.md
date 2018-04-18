Per vertex attributes are declared with the keyword **in** (inside a shader written in GLSL). Data for tgese attributes must be supplied by the "main source code" - the game engine.

```
//vertex shader
#version 400

in vec3 VertexPosition;
in vec3 VertexColour;

out vec3 Colour;

void main() {
    Colour = VertexColour;
    gl_Position = vec4(VertexPosition, 1)
    //gl_Position is a built-in output variable
}
```

```
//fragment shader
#version 400

in vec3 Colour;

out vec4 FragColour;

void main() {
    FragColour = vec4(Colour, 1);
}
```

1. Define the mapping prior to linking the program
```
glBindAttribLocation(programID, 0, "VertexPosition")
glBindAttribLocation(programID, 0, "VertexColour")
```
2. Create the VAO
```
int vaoID = glGenVertexArrays();
```
3. Create and populate vertex buffer objects for each attribute
```
float[] positionData = {
    -0.5f, 0.5f, 0f,
    -0.5f, -0.5f, 0f,
            
     0.5f, -0.5f, 0f,
     0.5f, 0.5f, 0f
};

int[] indices = {
    0, 1, 3, //top left triangle (V0, V1, V3)
    3, 1, 2 //bottom right triangle (V3, V1, V2)
};

float[] colourData = {
    1.0f, 0.0f, 0.0f,
    0.0f, 1.0f, 0.0f,
    0.0f, 0.0f, 1.0f,
    1.0f, 1.0f, 0.0f
};
```
4. Create and populate vertex buffer objects for each attributes