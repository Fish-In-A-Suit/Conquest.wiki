## Using layout qualifers
We can avoid the need to call `glBindAttribLocation` within the OpenGL program by
using layout qualifers to define the attribute index within the shader itself. For example, we
could remove the two calls to `glBindAttribLocation`, and change the input variable
declarations in our vertex shader to:
```
layout (location = 0) in vec3 VertexPosition;
layout (location = 1) in vec3 VertexColor;
```

This would indicate to the linker that **VertexPosition** should correspond to generic
attribute index **0** and **VertexColor** to index 1.

We can use a layout qualifer to define the color number for our fragment output variables
as well:
```
layout (location = 0) out vec4 FragColor;
```
This would tell the linker to bind the output variable FragColor to color number 0, avoiding
the need to call glBindFragDataLocation within our OpenGL program.
Using element arrays
                 