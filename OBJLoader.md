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