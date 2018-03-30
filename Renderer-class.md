# 1. Prerequisite knowledge
Rendering or image synthesis is the automatic process of generating a photorealistic or non-photorealistic image from a 2D or 3D model (or models in what collectively could be called a scene file) by means of computer programs.

## 1. 1. Make sure to read:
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

# Code explanation
```java
package renderEngine;

import static org.lwjgl.opengl.GL11.*;
import static org.lwjgl.opengl.GL20.*;
import static org.lwjgl.opengl.GL30.*;

/**
 * 
 * @author Aljoša
 * 
 * This class deals with rendering to the window
 */

public class Renderer {

/*
  - mozno je da si pozabu dt GL_CLEAR_DEPTH_BUFFER_BIT k si popraulu renderer class in je mozno da to vrze pol error zto kr mas depth test enejblan.
*/
    public void prepare() {
        glClearColor(1, 0, 0, 1);
        glClear(GL_CLEAR_COLOR_BUFFER_BIT | GL_CLEAR_DEPTH_BUFFER_BIT);
    }

    public void render(Model model) {
        glBindVertexArrat(model.getVaoID());
        glEnableVertexAttribArray(0);
        glDrawArrays(GL11.GL_TRIANGLES, 0, model.getVertexCount());
    }

}
```

# 3. Useful references
* [OpenGL framebuffers](https://open.gl/framebuffers)
* [[yt] OpenGL color buffer](https://www.youtube.com/watch?v=S_xUgzFMIso)