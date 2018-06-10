This class is responsible for reading geometry data from a wavefront .obj file and passing it in the correct order to the constructor `GameEntity(float[] vPositions, int[] indices, float[] textureCoordinates, String texturePath)`. The above task is performed using the method **loadObjModel(String fileName, String texturePath)**.
  - **fileName** corresponds to the name of the .obj file in the resources/models/ folder. Example: The fileName for file `resources/models/cube.obj` is `cube`
  - **texturePath** corresponds to the full path to the corresponding texture image (it's preferred to keep it stored inside `resources/textures`)

At the start of the method, a couple of lists and arrays are defined:
```
  - List<Vector3f> vertices
  - List<Vector2f> textures
  - List<Vector3f> normals
  - List<Integer> indices

  - float[] vertexPosArray
  - float[] texturesArray
  - float[] normalsArray 
  - int[] indicesArray

  - String line
```
The _**List**_s will be used as storage for the data which is read from the .obj file. This data is read and stored dynamically, which renders arrays useless, as they have to be created with pre-specified fixed ranges. The arrays, however, are used for storage for vertex data after the .obj file is completely read. First, vertex data is reordered and then added to the array of corresponding vertex data (either vertex position, texture or normal).

An additional String called **line** is added, which is later used by a _**BufferedReader**_ instance to read through the file.

Then, the code steps into a "big hefty" try loop. The following steps will analyse the code line by line:
1. Create a new _**FileReader**_ instance based on the specified file name: `FileReader fr = new FileReader(new File("resources/models/" + fileName + ".obj"));`
2. Create a new _**BufferedReader**_ instance using _**FileReader**_ instance from (1)
3. Initialize variables:
```java
vertices = new ArrayList<>();
textures = new ArrayList<>();
normals = new ArrayList<>();
indices = new ArrayList<>();
```
4. Read vertex position, vertex texture and vertex normal elements of the file:
```java
while((line = br.readLine()) != null) {
				
	if (!line.equals("") || !line.startsWith("#")) {
	    String[] splitLine = line.split(" ");
					
	    switch(splitLine[0]) {
	    case "v":
		Vector3f vertex = new Vector3f(Float.parseFloat(splitLine[1]), Float.parseFloat(splitLine[2]), Float.parseFloat(splitLine[3]));
		vertices.add(vertex);
		System.out.println("[OBJLoader.loadObjModel]: Vertex " + vertex.toString() + " has been added to vertices from " + fileName);
		break;
	    case "vt":
		Vector2f texture = new Vector2f(Float.parseFloat(splitLine[1]), Float.parseFloat(splitLine[2]));
                textures.add(texture);
        	System.out.println("[OBJLoader.loadObjModel]: Texture coordinate [" + texture.x +  ", " + texture.y  + "] has been added to textures from " + fileName);
        	break;
	    case "vn":
		Vector3f normal = new Vector3f(Float.parseFloat(splitLine[1]), Float.parseFloat(splitLine[2]), Float.parseFloat(splitLine[3]));
        	normals.add(normal);
        	System.out.println("OBJLoader.loadObjModel]: Normal " + normal + " has been added to normals from " + fileName);
        	break;
	    }
       }
}
```
   - First, a new **line** is read as the condition to the while loop. If the end of the file is reached, the **line** variable will be assigned value **null** and the while loop will be terminated: `while((line = br.readLine()) != null)`
   - Then it is checked whether the **line** is not empty and that it doesn't start with a hashtag. If the condition is met (the line isn't empty and the line doesn't start with a hashtag), the contents of the if loop are executed:` if (!line.equals("") || !line.startsWith("#"))`. If the above condition is met, the following steps are executed:
      - **Split the line wherever there a spacebar characters**: `String[] splitLine = line.split(" ");` Each split part of the line (represented as a String) can be accessed in the **splitLine** String array: `String[] splitLine = line.split(" ");`. For example, say we have a line `"I am a fisherman."` represented by a String called **line1**. Then, if this string was to be split at spacebar characters (`String[] splitLine1 = line1.split(" ");`), it would be split into the following Strings: `"I"`, `"am"`, `"a"`, `"fisherman"`. The array representing the split line (`splitLine1`) would have 4 Strings. Index 0 of this array refers to `"I"`, index 1 to `"am"` and so on.
      - Based on the first String in **splitLine** (accessed by index 0), determine whether to execute code for `v`, `vt` or `vn`: `switch(splitLine[0])`
      - If the line begins with `v` (`case "v":`), then create a _**Vector3f**_ instance called **vertex** out of the data (three numbers) that follows the `v` in line. These three numbers are initially represented as Strings (accessed by a corresponding index in splitLine array), so they **have to be parsed to floats** prior to being sent to the constructor for _**Vector3f**_: `Vector3f vertex = new Vector3f(Float.parseFloat(splitLine[1]), Float.parseFloat(splitLine[2]), Float.parseFloat(splitLine[3]));`. Then, **vertex** is stored in the **vertices** _**ArrayList**_: `vertices.add(vertex);`
      - If the line begins with `vt` (`case "vt":`), then create a _**Vector2f**_ instance called **texture** (which represents u and v texture coordinates) out of the data (two numbers) that follows the `vt` in line. As above, these two numbers are initially _**Strings**_, so they have to be parsed to floats: `Vector2f texture = new Vector2f(Float.parseFloat(splitLine[1]), Float.parseFloat(splitLine[2]));`. Then, add **texture** to the **textures** _**ArrayList**_: `textures.add(texture);`
      - If the line begins with `vn` (`case "vn":`), then create a _**Vector3f**_ instance called **normal** (which represents a normal vector) out of the data (three numbers) that follow the `vn` in line. Parse each "String number" to float prior to sending it to the constructor for _**Vector3f**_. Then, add **normal** to the **normals** _**ArrayList**_: `normals.add(normal);`
   - /end of while loop/ 

Now that vertex coordinates (positions), texture coordinates and normal vectors for each vertex are extracted from the file:
  - The number of vertices comprising the model can be determined: `int numVertices = vertices.size();`. Note that the **vertices** _**ArrayList**_ stores vertices represented as Vector3f models. If it stored individual components of each vertex, then the size of the vertices array would have to be divided by three, as each vertex is represented by three float components.
  - The size of the textures array can be determined: `texturesArray = new float[numVertices*2];`. Note that the range of _**texturesArray**_ has to be twice as big as the number of vertices, since each vertex has two associated vertex coordinates.

Then, another while loop is introduced, the task of which is to read and process the lines starting with `f`: `while((line = br.readLine()) != null && line.startsWith("f"))`. This is the process which is repeated for each iteration.
  - Split the line into an array of Strings where there are spacebar characters: `String[] splitLine = line.split(" ");`
  - Split each of the polygonal face elements (i.e `8/4/2`) based on the slash characters to extract three additional Strings: `String[] v1 = splitLine[1].split("/");`, `String[] v2 = splitLine[2].split("/");`, `String[] v3 = splitLine[3].split("/");`. Each of this polygonal face elements describes the **vertex which is to be used**, **the corresponding texture coordinate** and the **corresponding normal**. For example 8/4/2 means: use the 8th vertex, accompany it by the 4th (and 5th) texture coordinate and 2nd normal vector.
  - Process each individual polygonal face element using `processVertex(String[] vertexData, List<Integer> indices, List<Vector2f> textures, List<Vector3f> normals, float[] textureArray, float[] normalsArray)`.
  - Read another line

This is a description of **processVertex(String[] vertexData, List<Integer> indices, List<Vector2f> textures, List<Vector3f> normals, float[] textureArray, float[] normalsArray)** method.
  - **String[] vertexData** refers to the polygonal face element data which is extracted from a line beginning with an `f`. This is a line in a .obj file starting with `f`: `f 8/4/2 6/5/2 5/6/2 `. vertexData refers to either `8/4/2`, `6/5/2` or `5/6/2`.
  - `List<Integer> indices` refers to **indices** _**ArrayList**_, which will be used to store the position vertex indices (which tells OpenGL how vertices with corresponding texture coordinates should be bound together)
  - `List<Vector2f> textures` represents the **textures** _**ArrayList**_ and is used to retrieve a _**Vector2f**_ , representing a specific set of texture coordinates (u, v) which is determined by the second String of the polygonal face element (and that second polygonal face element String is accessed through **vertexData**)
  - `List<Vector3f>` normals represents the **normals** _**ArrayList**_ and is used to retrieve a **Vector3f**, representing a specific normal vector which is determined by the third String of the polygonal face element  (and that third polygonal face element String is accessed through vertexData)
  - **float[] textureArray** represents the final and ordered array of texture coordinates, into which texture coordinates from **textures** _**ArrayList**_ are stored. These texture coordinates are stored at index specified by the first polygonal face element String (representing a vertex index), so that the vertices and textures are sorted inside their corresponding arrays is the correct order
  - **float[] normalsArray** represents the final and ordered array of vertex normal components, into which normal vector components from **normals** _**ArrayList**_ are stored. These normal vector components are stored at index specified by the first polygonal face element String (representing a vertex index), so that the vertices and normal vectors are sorted inside their corresponding arrays in correct order