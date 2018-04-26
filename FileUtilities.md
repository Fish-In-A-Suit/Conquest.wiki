This class provides functionality to handle files. Currently, this class contains only one method, which is **public static String loadResource(String fileName) throws Exception**. This method takes in a path of a file, reads it and returns the full content of that file represented as a String.

```java
    public static String loadResource(String fileName) throws Exception {
        String result;
        try (
            InputStream in = Class.forName(FileUtilities.class.getName()).getResourceAsStream(fileName);
            Scanner scanner = new Scanner(in, "UTF-8")
            ) 
        {
            result = scanner.useDelimiter("\\A").next();
            System.out.println("[FileUtilities]: result... " + "\n" + result);
        }
        return result;
    }
```

## Using BufferedReader to read files
### How not to use BufferedReader to read files
Constructing a BufferedReader to read files would be by many considered as follows:
```java
InputStream filePathInputStream = loadPathAsInputStream("/shaders/vertexShader.vs/");

BufferedReader bufferedReader = new BufferedReader(new InputStreamReader(filePathInputStream));

String line = bufferedReader.readLine();
while(line != null) {
    line = bufferedReader.readLine;
}
bufferedReader.close();

private loadPathAsInputStream() {
    InputStream result = null;

    try {
         result = Class.forName(*THE_NAME_OF_THIS_CLASS_GOES_HERE*.class.getName()).getResourceAsStream(file);
    } catch (ClassNotFoundException e) {
        e.printStackTrace();
    }

    return result;
}
```

