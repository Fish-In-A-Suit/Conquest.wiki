This class uses the functionality of underlying math classes (Matrix4f, Vector3f, Vector4f) to provide methods regarding transformations - that is, methods which create transformation and projection matrices. Currently, only translation and perspective projection matrices are supported.

# Class layout
## Imports 
 - math.Matrix4f;
 - math.Vector3f;
## Private instance fields
  - Matrix4f translationMatrix;
  - Matrix4f projectionMatrix;

## Public instance fields

## Constructors
  - default
    - translationMatrix = new Mateix4f()
    - projectionMatrix = new Matrix4f()

## Public methods
  - Matrix4f getTranslationMatrix(float x, float y, float z);
  - Matrix4f getTranslationMatrix(Vector3f vec)
  - Matrix4f getProjectionMatrix(float fovy, int width, int height, float zNear, float zFar)

# Explanation
**getTranslationMatrix(float x, float y, float z)** creates a translation matrix out of x, y and z parameters, stores them inside **translationMatrix** and returns it.

**getTranslationMatrix(Vecotr3f vec) calls **translate(Vector3f vec)** of _**Matrix4f**_ class on **translationMatrix**. It returns the modified **translationMatrix**.

