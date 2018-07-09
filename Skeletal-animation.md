# Introduction
  - programming language: Java
  - export format: collada (.dae)
  - tutorial series used: https://www.youtube.com/watch?v=f3Cr8Yx3GGA&t=1s by ThinMatrix

An animated model has two main components: **skin** (or mesh) and **skeleton**, which is made up of **bones/joints**. Moving a bone also deforms vertices around that bone. Note that bones do not get rendered.

**Animation** is represented as series of poses (known as **keyframes**) at different times. A keyframe is a specific pose of a model at a specific time of the animation.

Joints/bones of a model are **arranged in a hierarchy** - each joint can have a parent joint and multiple children joints. For example, the hand joint is the child of the lower arm joint. When a joint is moved, all of its children move with it; when the lower arm joint is moved, the hand joint moves with it. The **root joint** of a model is a joint which only has children and no parent  - think of it as a "starting" joint in the hierachy.

![joint hierarchy](https://preview.ibb.co/i6UAgo/joint_hierarchy.png)

# Code
This is an overview of the code (classes) that will be used to implement animation:

![animation overview](https://image.ibb.co/idPwnT/animation_overview.png)

