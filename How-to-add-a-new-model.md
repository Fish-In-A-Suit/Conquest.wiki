This way of adding models is very likely to be changed in the future, as it's currently quite tedious and repetitive, not counting the fact that the models currently have to be hard-coded.

### Creating a model based on vertices, indices and colours
* Create a new class representing the specific model (eg. cube) inside the **models** package and define it's vertex positions, indices and colours
* Define the model from step one to be a private member of class _**Game**_. Then initialize it at the start of the constructor of _**Game**_.
* Create a new **_GameEntity_** instance out of the data defined in step one inside the constructor of **_Game_**. Add this entity to the **entities** array of type _**GameEntity**_ in the same constructor.
* Implement keyboard input logic for that model (access it by an index in the **entities** array) inside Game.updateLogic(Window window)

### Creating a textured model
* Create a new class representing the model (eg. cube) inside the **models** package and define its vertex positions (coordinates), indices and texture coordinates
* Define the model to be a private member of class _**Game**_. Then initialize it at the start of the constructor (`Game.Game`). This model will be used to provide data for the constructor of _**GameEntity**_ to create a new entity representing that model.
* Create a new GameEntity instance inside a try clause of Game.Game and specify vertex positions (first param), indices (second param), texture coordinates (third param) and the String representing the path to where the PNG texture image is stored (fourth param)
* Add this newly created _**GameEntity**_ instance to the array _**GameEntity**_ **entities**
* If the model is going to be affected by input events, set according responses using if statements in the `Game.updateLogic` method

### Create and implement a shader
* Create the shader file (text file, you can add extension like .vs for vertex shader etc) inside the **shaders** package
* Add a private int field to represent id of that shader inside _**ShaderProgram**_ (ex. **vertexShaderID**)
* Add a public method of name createSHADERNAMEshader(String shaderPath) (ex. createVertexShader), which calls an another private method whose function is to create a new shader based on the shader type, compile the shader , attache the shader to the program and return the shaderID (which is in turn assigned to the private field of the class)
* Call the method to create a new shader type, using **FileUtilities.loadResource** method to read the text file of the shader and pass the whole source code of the shader to this method (ex.`shaderProgram.createVertexShader(FileUtilities.loadResource("/shaders/vertexShader.vs"));`) inside `Renderer.init`

### Create and define a new uniform variable
* First of all, add that uniform variable to some shader
* Use createUniform(String uniformName) to create the mapping ("tunnel") between that uniform location and the java code inside `Renderer.defineUniformLocations` (ex. `shaderProgram.createUniform("viewMatrix");`)
* Send data to the uniform variable wherever necessary from the java code (for example, if you have the view matrix calculated inside the render method, then it would be logical to send this newly calculated data to the uniform in the next line of code). Use `shaderProgram.setUniformMatrix` (to send 4x4 matrix data) or `shaderProgram.setUniformInt` (to send integer data); ex. `shaderProgram.setUniformMatrix("viewMatrix", viewMatrix);` "viewMatrix" represents the name of the uniform which is to recieve the data, while viewMatrix represents the data to be sent to that uniform