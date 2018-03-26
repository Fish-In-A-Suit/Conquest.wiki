# 1. Theory of rendering
Rendering or image synthesis is the automatic process of generating a photorealistic or non-photorealistic image from a 2D or 3D model (or models in what collectively could be called a scene file) by means of computer programs.

READ:
- 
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

### 1. 3. 2. OpenGL object
An **OpenGL Object** is an **OpenGL construct** that contains some state. When they (objects) are bound to the context, the state that they contain is mapped into the context's state. Thus, changes to context state will be stored in this object, and functions that act on this context state will use the state stored in the object.

OpenGL is defined as a **state machine**. The various API calls change the OpenGL state, query some part of that state, or cause OpenGL to use its current state to render something. Because of this, an OpenGL object mustn't be treated as a regular object. Instead, you set a series of states. 

> For example: Instead of saying "Hey, draw me a triangle", and passing in all of the stuff that OpenGL needs to draw that triangle, OpenGL knows already what it has to use to draw that triangle, as that is part of the state. You say: "I want you to select this buffer.", "I want you to select this shader.", "Now, draw a triangle." Based on which buffer and which shader is selected, that's going to determine what triangle gets drawn.

**1. 3. 2. 1. OBJECT CREATION AND DESTRUCTION:**
To create an object, you generate the **object's name** (which is represented as an **integer** - the reference must be an int). This creates a reference to that object. However, this does not necessarily create the object's state data. For most object types, the object will only contain its default state when it is first bound to the context; **until it is bound, attempting to use it will fail.**

The methods to generate object names are of the form **glGen***, where * is the object's type in plural form (for example, **glGenVertexArrays**). All methods have the same signature:
`void glGen*(GLsizei n, GLuint * objects)`.

This method generates **n** objects of the given type, storing them in the array given by the **objects** parameter. This allows you to create multiple objects with one call.

An object name is always a **GLuint**. These names are not pointers, nor should you assume that they are. They are references, numbers that identify an object. They can be any 32-bit unsigned integer except 0. The **GLsizei** is a 32 bit non-negative integer. The **GLuint** and **GLsizei** are just one of the many OpenGL data types, which can be seen [here](https://www.khronos.org/opengl/wiki/OpenGL_Type).

Once you are finished with an object, you should delete it. The methods for performing object deletion are of type **glDelete***, using the same naming convention as the methods for creating objects:
`void glDelete*(GLsizei n, const GLUuint *objects);`

**1. 3. 2. 2. OBJECT USAGE - BINDING IT TO THE CONTEXT**
Because objects in OpenGL are defined as a collections of state, to modify objects, you must first bind them to the OpenGL context. Binding objects to the context causes the state in them to be set to be the current context's state. This means that any functions that change the state governed by that object will simply change the state within the object, thus preserving that state.

Binding a newly generated object name will create new state for that object. In some cases, the target to which it is first bound (see below) will affect properties of the newly created state for the object.

Different objects have different binding functions. They do share a naming convention and general parameters:` void glBind*(GLenum targed, GLuint object);`
  - the * is the type of the object and the **object** is the object to be bound
  - The **target​** is where different object types differ. Some objects can be bound to multiple targets in the context, while others can only be bound to a single specific place. For example, a buffer object can be bound as an array buffer, index buffer, pixel buffer, transform buffer, or various other possibilities. 

**1. 3. 2. 3. Buffer object**
Buffer objects are OpenGL objects that store an array of memory allocated by the OpenGL context (aka the GPU). They can be used to store [vertex data](https://www.khronos.org/opengl/wiki/Vertex_Specification#Vertex_Buffer_Object) = VBO, [pixel data retrieved from images or the framebuffer](https://www.khronos.org/opengl/wiki/Pixel_Buffer_Object), [etc](https://www.khronos.org/opengl/wiki/Buffer_Object#General_use).
- Creating buffer objects: **void glGenBuffers(GLsizei n, GLuint buffers)**
  - **n**: specifies the number of buffer object names to be generated
  - **buffers**: specifies an array in which the generated buffer object names are stored.
- Deleting buffer objects: **void glDeleteBuffers(GLsizei n, cont GLuint buffers)**
  - **n**: specifies the number of buffer objects to be deleted
  - **buffers**: specifies an array of buffer objects to be deleted
- Binding buffer objects: **void glBindBuffer(enum target, uint bufferName)**
  - **target:** specifies the target buffer object and must be one of the following for example (**GL_ARRAY_BUFFER** or **GL_UNIFORM_BUFFER**). Take a look [here](https://www.khronos.org/opengl/wiki/GLAPI/glBindBuffer) to see all of the possible **target** values
  - **buffer**: specifies thge name of a buffer object

Buffer objects hold memory. This memory must be allocated before it can be uploaded or used. There are two ways to allocate storage for buffer objects: **mutable** or **immutable**. Allocating immutable storage for a buffer changes how you can interact with the buffer object.

To create **MUTABLE STORAGE** for a buffer object, use: **void glBufferData(enum target, sizeiptr size, const void data, enum usage)**
- **target** parameter is just like the one for glBindBuffer; it says which bound buffer to modify
- **size** represents how many bytes you want to allocate in this buffer object
- **data** parameter is a pointer to user memory that will be copied into the buffer object's data store. If this value is **NULL**, then no copying will occur, and the buffer object's data will be undefined
- **usage** specifies the expected usage pattern of the data store. The symbolic constant must be GL_STREAM_DRAW, GL_STREAM_READ, GL_STREAM_COPY, GL_STATIC_DRAW, GL_STATIC_READ, GL_STATIC_COPY, GL_DYNAMIC_DRAW, GL_DYNAMIC_READ, or GL_DYNAMIC_COPY

**glBufferData** creates a new **data store** (a repository for persistently storing and managing collections of data) for the buffer object currently bound to **target​**. Any pre-existing data store is deleted. The new data store is created with the specified size​ in bytes and usage​. If **data​** is not **NULL**, the data store is initialized with data from this pointer. In its initial state, the new data store is not mapped, it has a NULL mapped pointer, and its mapped access is **GL_READ_WRITE**.

**usage​** is a hint to the GL implementation as to how a buffer object's data store will be accessed. This enables the GL implementation to make more intelligent decisions that may significantly impact buffer object performance. It does not, however, constrain the actual usage of the data store. usage​ can be broken down into two parts: first, **the frequency of access** (modification and usage), and second, the **nature of that access**. The frequency of access may be one of these:
- **STREAM**: The data store contents will be modified once and used at most a few times.
- **STATIC**: The data store contents will be modified once and used many times.
- **DYNAMIC**: The data store contents will be modified repeatedly and used many times.

The nature of access may be one of these:
- **DRAW**: The data store contents are modified by the application, and used as the source for GL drawing and image specification commands - the user will be writing data to the buffer, but the user will not read it
- **READ**: The data store contents are modified by reading data from the GL, and used to return that data when queried by the application - the user will not be writing data, but will be reading it back
- **COPY**: The data store contents are modified by reading data from the GL, and used as the source for GL drawing and image specification commands - the user will be neither writing nor reading data


**DRAW** is useful for, as the name suggests, drawing. The user is uploading data, but only the GL is reading it. Buffer objects holding vertex data are generally specified as DRAW, though there can be exceptions.

**READ** is used when a buffer object is used as the destination for OpenGL commands. This could be rendering to a Buffer Texture, using arbitrary writes to buffer textures, doing a pixel transfer into a buffer object, using Transform Feedback, or any other OpenGL operation that writes to buffer objects.

**COPY** is used when a buffer object is used to pass data from one place in OpenGL to another. For example, you can read image data into a buffer (you've got an image and perform a read operation on it: the OpenGL reads data from the picture and puts it inside the buffer object), then use that image data as vertex data in a draw call. Your code never actually sends data to the buffer directly, nor does it read data back. You can also use Transform Feedback to achieve the same thing in a more direct way. You have the feedback data go to a buffer object, then use that buffer object as vertex data. And while the user is causing the buffer to be updated via rendering commands, at no time is the user directly either reading from or writing to the buffer's storage.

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