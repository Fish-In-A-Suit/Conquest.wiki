This class represents a renderable model (mesh) along with it's rotation, position in the world and scale.


# Class layout
## Imports 
  - import math.Vector3f;
  - import models.Mesh;


## Private instance fields
  - Mesh mesh
  - Vector3f position
  - Vector3f rotation
  - float scale

## Constructors
  - GameEntity(float[] vPositions, int[] indices, float[] colours)

## Public methods
  - Vector3f getPosition()
  - void updatePosition(float x, float y, float z)
  - Vector3f getRotation()
  - void setRotation(float x, float y, float z)
  - void increaseRotation(float rotx, float roty; float rotz)
  - float getScale()
  - void setScale(float scale)
  - Mesh getMesh()

# Explanation
The constructor **GameEntity(float[] vPositions, int[] indices, float[] colours)** first creates a new Mesh instance out of the given data (which is then stored inside the vao). Then, it sets the default position, rotation and scale. Default position is considered to be (0, 0, 0), scale = 1 and rotation (0, 0, 0).

**getPosition()** returns Vector3f position of the GameEntity instance. This method is used inside Renderer.render() to construct a translation matrix to move the GeEntity around the virtual world: `Matrix4f translationMat = transformation.getTranslationMatrix(entity.getPosition());`
