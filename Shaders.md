# Introduction
When you run the game, a lot of the processing such as game logic, other caclulations and gameplay are run on the CPU. When it comes to rendering the scene, however, the GPU comes into action (for example, by calling **glDrawElements**). The GPU renders the objects to the window and determines exactly how they are displayed. It determines whether they have a colour, texture, changes position/scale of objects, does lighting calculations, adds particle/fog effects etc. In the old OpenGL, there existed a finite list of methods which could be called in order to achieve the aforementioned results. This was proven to be quite limited and therefore none of those methods exist now. It's now up to the programmer to implement these effects by himself  - you have to program the GPU yourself to tell it exactly how you want the objects to be rendered. This can be achieved through **shaders** - programs that run on the GPU. **GLSL** (OpenGL shading language) is used to perform shader programming.

The OpenGL rendering pipeline defines the following shaders, with their enumerator name:

| shader type | enumerated name |
| :---: | :---: |
| vertex shader | GL_VERTEX_SHADER |
| tesselation control and evaluation shader  | GL_TESS_CONTROL_SHADER and GL_TESS_EVALUATION_SHADER |
| geometry shader | GL_GEOMETRY_SHADER |
| fragment shader | GL_FRAGMENT_SHADER |
| compute shader | GL_COMPUTE_SHADER |


  - tesselation control and evaluation shader: GL_TESS_CONTROL_SHADER and GL_TESS_EVALUATION_SHADER
  - geometry shaders: GL_GEOMETRY_SHADER
  - fragment shaders: GL_FRAGMENT_SHADER
  - compute shaders: GL_COMPUTE_SHADER

# Types of shaders
## Vertex shader
The vertex shader executes one time for each vertex of the object that's being rendered. For this, object's model data is used which is stored in the VAO of that object as the input to the vertex shader. Vertex shader performs the following major operations on the input data:
  - determine whether the vertex that is being processed should be rendered onto the window or not (by determining the position of that vertex)
  - output per vertex values (can be any values, whatever you program them to be - 3 floats, 3floats and a 2d vector or any combination of floats, vectors and matrices)



## Fragment shader
Fragment shader executes one time for each pixel that the object covers on the window. Each time it runs, it uses the output of the vertex shader to caclulate what the final colour of the final pixel should be. The output of the fragment shader is always a colour in rgba format - it represents the colour of the pixel that is being processed.

---

Say you've got two triangles, which form a quad and you want to draw it onto the screen. The vertex shader is executed once for each vertex of the quad (that is, 4times), while the fragment shader is executed for each pixel that is covedered by the surface of the quad (that is, it's executed like 10000+ times)
