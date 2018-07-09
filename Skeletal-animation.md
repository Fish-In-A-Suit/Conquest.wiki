# Introduction
  - programming language: Java
  - export format: collada (.dae)
  - tutorial series used: https://www.youtube.com/watch?v=f3Cr8Yx3GGA&t=1s by ThinMatrix

An animated model has two main components: **skin** (or mesh) and **skeleton**, which is made up of **bones/joints**. Moving a bone also deforms vertices around that bone. Note that bones do not get rendered.

**Animation** is represented as series of poses (known as **keyframes**) at different times. A keyframe is a specific pose of a model at a specific time of the animation.

# Code
This is an overview of the code (classes) that will be used to implement animation:

![animation overview](https://image.ibb.co/idPwnT/animation_overview.png)

