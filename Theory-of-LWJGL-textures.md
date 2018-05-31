A texture is an image which is used to draw the colour of the pixels of a certain model. You can think of a texture as a skin that is wrapped around a 3D model. To apply a texture to a model, you hae to assign points in the image texture to the vertices of the model. With that information OpenGL is able to calculate the colout to apply to the other pixels based on the texture image. The texture doesn't have to be the same size as the model. It can be larger or smaller.
![texture mapping](http://www.real3dtutorials.com/images/img00017.png)

### Texture coordinates
Texture is a 2D image, so the coordinates only have two components, x and y. The origin of the texture coordinate space is set in the top left corner of the image and the maximum value for both x and y is 1. Texture coordinates are basically a set of x and y components, where x and y are anywhere between 0 and 1.
![texcoords](http://www.real3dtutorials.com/images/img00018.png)