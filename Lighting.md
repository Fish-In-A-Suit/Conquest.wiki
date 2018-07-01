In the real world, we see things because they reflect light from a light source or because they are light sources themselves. In computer graphics, just as in real life, we won’t be able to see an object unless it is illuminated by or emits light (or at least, they will appear 2D). However, real-world lighting is way too complex to be simulated by a computer, at least not in real time. Therefore, we are forced to use approximations in order to simulate real-world as realistic as possible in real time. Lighting computations should be performed on the GPU (fragment and vertex shader).

This is a 3D model, which is not lit by any light source:

![pine tree](https://image.ibb.co/ezUhuy/pineTree.png)

## Lighting models
### Classic lighting model (Blinn-Phong model)
This lighting model adds up a set of independently computed lighting components to get a total lighting effect for a particučar spot on a material surface. These components are **ambient**, **diffuse** and **specular**.

![blinn phong model](https://learnopengl.com/img/lighting/basic_lighting_phong.png)

  - **ambient lighting**: objects are almost never completely dark (even when it is dark there is usually still some light somewhere, such as a moon, for example). To simulate this we use _ambient lighting constant_ that always gives objects some colour.
  - **diffuse lighting**: simulates the directional impact a light has on an object. This is the most visually significant component of the lighting model, since the more a part of an object faces a light source, the brighter it becopmes.
  - **specular lighting**: simulates the bright spot of a light that appears on shiny objeccts. Specular highlights are often more inclined to the colour of the light than the colour of the object (for example, if a purple light shines on a white shiny surface, the surface appears purple). Do note, however, that this lighting component is not used in flat shading technique (low-poly style, where each face has the same colour).