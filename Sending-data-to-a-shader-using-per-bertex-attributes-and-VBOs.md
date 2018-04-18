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