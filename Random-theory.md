## What does "construct" mean in terms of programming?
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


## Difference between a framebuffer and a color buffer
The framebuffer contains (often) the depth, stencil, color, and accumulation buffers. The color buffers are the most important part, but they are only one part. You can create more color buffers, and you can also create more framebuffers in OpenGL.

## glBegin() and glEnd() - the old way of performing rendering
[glBegin reference](http://docs.gl/gl3/glBegin)

This is the old way of using OpenGL. The modern way to render in OpenGL is to use VBO and shaders. Example of the old way (this code would be put inside the render() method of the Renderer class:
```java
         glBegin(GL_QUADS);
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
```

### Why is the windowHandle of type long?
Shouldn't it be an object? LWJGL is an extension library for OpenGL (which was written in C). There are no objects in C. Instead, you create them as "handles" - which point to a specific memory location. Therefore, the **windowHandle** field is of type long - it holds numbers which point to a location in memory.

### Difference between C and Java methods
C is a function (method) - oriented language, while Java is object oriented. In C you therefore pass an "object" reference as a parameter. This looks like:

_**glfwMakeContextCurrent(long window)**_

In Java, on the other hand, you first create an object reference of a particular type/class and then call the type-specific methods of that class through the reference created.

`Window window = new Window();`

`window.makeContextCurrent();`
(only as an example)

### The ? : operator in Java
The value of a variable often depends on whether a particular boolean expression is or is not true and on nothing else. For instance one common operation is setting the value of a variable to the maximum of two quantities. In Java you might write
```java
if (a > b) {
  max = a;
}
else {
  max = b;
}
```
Setting a single variable to one of two states based on a single condition is such a common use of if-else that a shortcut has been devised for it, the conditional operator, ?:. Using the conditional operator you can rewrite the above example in a single line like this:

`max = (a > b) ? a : b;`

`(a > b) ? a : b;` is an expression which returns one of two values, `a` or `b`. The condition, `(a > b)`, is tested. If it is true the first value, `a`, is returned. If it is false, the second value, `b`, is returned. Whichever value is returned is dependent on the conditional test, `a > b`. The condition can be any expression which returns a boolean value.


