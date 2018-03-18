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

## glBegin()
[glBegin reference](http://docs.gl/gl3/glBegin)

# Useful references
* [OpenGL framebuffers](https://open.gl/framebuffers)
* [[yt] OpenGL color buffer](https://www.youtube.com/watch?v=S_xUgzFMIso)