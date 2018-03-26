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