# 1. Theory of rendering
Rendering or image synthesis is the automatic process of generating a photorealistic or non-photorealistic image from a 2D or 3D model (or models in what collectively could be called a scene file) by means of computer programs.

READ:
- [OpenGL object](https://github.com/Fish-In-A-Suit/Conquest/wiki/OpenGL-object)
- [Rendering with OpenGL](https://github.com/Fish-In-A-Suit/Conquest/wiki/Rendering-with-OpenGL)

## 1. 2. Rendering-related terminology
- **Shading** – how the color and brightness of a surface varies with lighting
- **Texture-mapping** – a method of applying detail to surfaces
- **Bump-mapping** – a method of simulating small-scale bumpiness on surfaces
- **Fogging/participating medium** – how light dims when passing through non-clear atmosphere or air
- **Shadows** – the effect of obstructing light
- **Soft shadows** – varying darkness caused by partially obscured light sources
- **Reflection** – mirror-like or highly glossy reflection
- **Transparency (optics), transparency (graphic) or opacity** – sharp transmission of light through solid objects
- **Translucency** – highly scattered transmission of light through solid objects
- **Refraction** – bending of light associated with transparency
- **Diffraction** – bending, spreading, and interference of light passing by an object or aperture that disrupts the ray
- **Indirect illumination** – surfaces illuminated by light reflected off other surfaces, rather than directly from a light source (also known as global illumination)
- **Caustics** (a form of indirect illumination) – reflection of light off a shiny object, or focusing of light through a transparent object, to produce bright highlights on another object
- **Depth of field** – objects appear blurry or out of focus when too far in front of or behind the object in focus
- **Motion blur** – objects appear blurry due to high-speed motion, or the motion of the camera
- **Non-photorealistic rendering** – rendering of scenes in an artistic style, intended to look like a painting or drawing

## 1. 3. Prerequisite knowledge
### 1. 3. 1. What does "construct" mean in terms of programming?
First, you need to understand that a **constructed language** is a language which was developed for human-like communication, instead of having developed naturally.

The English language (a natural language) has **tokens** 'A-Z/0-9/,;"...' which we use to build **WORDS** and we use language rules to build sentences out of words. So, in the English language a construct is what we build out of tokens.

Consider this brick-and-mortar example: Imagine if you set out to build a house, the basic materials you might use are: sand, iron, wood, cement, water (just four for simplicity). Anything you build out of these 4 or 5+ items would be **CONSTRUCT**, which in turn helps you build your house.

A language construct is a piece of language syntax. For example, the following is a language construct in C that lets you control the flow of a program:
```C
if ( condition ) {
  /* when condition is true */
} else {
  /* when condition is false */
}
```

# 2. Rendering with LWJGL (OpenGL)
Submitting vertex data for rendering requires creating a stream of vertices, and then telling OpenGL how to interpret that stream. It stores the **format of the vertex data** as well as the **Buffer Objects (VBOs)** providing the vertex data arrays.

## 2. 1. Vertex array object
A Vertex Array Object (VAO) is an OpenGL Object that stores all of the state needed to supply vertex data. 

- Creation: **void glGenVertexArrays(GLsizei n​, GLuint arrays​);**
  - **n**: specifies the number of vertex array object names to generate
  - **arrays**: specifies an array in which the generated vertex array object names are stored

- Deletion: **void glDeleteVertexArrays(GLsizei n​, const GLuint arrays​);**
  - **n**: specifies the number of vertex array object names to generate
  - **arrays**: specifies the address of an array containing the n​ names of the objects to be deleted

**glDeleteVertexArrays(...)** deletes **n​** vertex array objects whose names are stored in the array addressed by **arrays**​. Once a vertex array object is deleted it has no contents and its name is again unused.

- Binding: **void glBindVertexArray(GLuint array​);**
  - **array**: specifies the name of the vertex array to bind

**glBindVertexArray(...)** binds the vertex array object with name **array​**. **array**​ is the name of a vertex array object previously returned from a call to **glGenVertexArrays(...)**, or **zero** to break (to unbind) the existing vertex array object binding.

## 2. 2. Vertex buffer objects
A Vertex Buffer Object (VBO) is the common term for a normal Buffer Object when it is used as a source for vertex array data.

## 2. 3. Shaders



## 1. 4. OpenGL rendering pipeline
![OpenGL rendering pipeline](https://www.khronos.org/opengl/wiki_opengl/images/RenderingPipeline.png)

This image depicts the programmable OpenGL rendering pipeline. Back in the day it was fixed so the programmers were quite restrained regarding rendering. Although it's now more comprehensive, it provides much more flexibility than the fixed rendering pipeline.

### 1. 4. 1. Vertex speicification
Rendering in OpenGL comes down to two main components: **vertex buffer** and **shader**. The vertex buffer is a buffer (an array of bytes in memory), which stores information about various vertices. The difference between the vertex buffer and a normal buffer (for example if an array of chars was to be created - that's a normal buffer - it just stores various bytes of information in memory) is that the vertex buffer resides of the GPU - in the video RAM. 

So the process goes like: define data that represents the model (i. e. vertices), put it inside the GPU's RAM and issue a draw call (CPU: Hey, GPU! Read from that bunch of data that you've got and draw it on the screen!). Furthermore, we can define how the GPU interprets that data in the vertex buffer and puts it onto the screen. This is what the shader does. It is a program that runs on the GPU.

[SilverTiger rendering tutorial](https://github.com/SilverTiger/lwjgl3-tutorial/wiki/Rendering)
## VBOs - Vertex Buffer Objects
[Using VBOs](http://wiki.lwjgl.org/wiki/Using_Vertex_Buffer_Objects_(VBO).html)
[Quad with draw array](http://wiki.lwjgl.org/wiki/The_Quad_with_DrawArrays.html)





## Difference between a framebuffer and a color buffer
The framebuffer contains (often) the depth, stencil, color, and accumulation buffers. The color buffers are the most important part, but they are only one part. You can create more color buffers, and you can also create more framebuffers in OpenGL.

When you say "virtual framebuffer" that sometimes means a framebuffer which is not drawn to the screen (e.g., it is written to disk, or used as a texture).

## void glClear(GLbitfield mask) 
This method clears buffers to preset values. It sets the bitplane area of the window to values previously selected by **glClearColor**, **glClearIndex**, **glClearDepth**, **glClearStencil**, and **glClearAccum**. 

The _**mask**_ parameter is "bitwise OR of masks that indicate the buffers to be cleared. The four masks are: _**GL_COLOR_BUFFER_BIT**_, _**GL_DEPTH_BUFFER_BIT**_, _**GL_ACCUM_BUFFER_BIT**_, _**GL_STENCIL_BUFFER_BIT**_. 

The pixel ownership test, the scissor test, dithering, and the buffer writemasks affect the operation of glClear. The scissor box bounds the cleared region. Alpha function, blend function, logical operation, stenciling, texture mapping, and depth-buffering are ignored by glClear.

glClear takes a single argument that is the bitwise OR of several values indicating which buffer is to be cleared.

The values are as follows:

GL_COLOR_BUFFER_BIT
Indicates the buffers currently enabled for color writing.

GL_DEPTH_BUFFER_BIT
Indicates the depth buffer.

GL_ACCUM_BUFFER_BIT
Indicates the accumulation buffer.

GL_STENCIL_BUFFER_BIT
Indicates the stencil buffer.

The value to which each buffer is cleared depends on the setting of the clear value for that buffer.

If a buffer is not present, then a glClear directed at that buffer has no effect.

## glBegin() and glEnd()
[glBegin reference](http://docs.gl/gl3/glBegin)

This is the old way of using OpenGL. The modern way to render in OpenGL is to use VBO and shaders. Example of the old way (this code would be put inside the render() method of the Renderer class:

        `glBegin(GL_QUADS);
            glColor4f(0, 1, 0, 0);
            glVertex3f(-0.5f, 0.5f, 0.5f);
            
            glColor4f(0, 1, 0, 0);
            glVertex3f(0.5f, 0.5f, 0.5f);
            
            glColor4f(0, 1, 0, 0);
            glVertex3f(0.5f, -0.5f, 0.5f);
            
            glColor4f(0, 1, 0, 0);
            glVertex3f(-0.5f, -0.5f, 0.5f);
        glEnd();
        
        glBegin(GL_TRIANGLES);
            glColor4f(1, 0, 0, 0);
            glVertex3f(-0.7f, -0.7f, 0.6f);
        
            glColor4f(1, 0, 0, 0);
            glVertex3f(0.7f, 0.7f, 0.3f);
        
            glColor4f(1, 0, 0, 0);
            glVertex3f(0.7f, -0.7f, 0.6f);
		glEnd();
		`

# 3. Useful references
* [OpenGL framebuffers](https://open.gl/framebuffers)
* [[yt] OpenGL color buffer](https://www.youtube.com/watch?v=S_xUgzFMIso)