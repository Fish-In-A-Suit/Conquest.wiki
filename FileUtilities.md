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

String code = bufferedReader.readLine();
while(code != null) {
    code = bufferedReader.readLine;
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
First, this creates an InputStream from the path of the file, which is then used by BufferedReader to read line by line. However, with every loop of the while loop, the code variable, which was supposed to hold all of the code of the file which we want to read when BufferedReader reaches the end of the file, is assigned a new value with every new cycle through the loop. At the end, when BufferedReader reaches the end of the file to be read, variable code is assigned null, which is absolutely what no one wants.

Trying to change the code from `code = bufferedReader.readLine;` to `code += bufferedReader.readLine;` doesn't work either.

### Using StringBuilder to append lines to a String through every loop.
The above example just changes the content of the final String through every cycle of the loop. Each cycle, it's previous value is deleted and a new value is inserted. This is not what one wants when reading from files. The desired goal is to accumulate (append) new lines to an existing String without deleting it's previous value(s). This can be achieved with _**StringBuilder**_.

```java
//Let this class be called FileUtilitites

public static void readFile() {
}

private void loadPathAsInputStream(String path) {
    InputStream result = null;
 
    try {
        result = Class.forName(FileUtilities.class.getName()).getResourceAsStream(file);
    } catch (ClassNotFoundException e) {
        System.out.println("Couldn't convert file path of file " + path + " to InputStream..." + "\n" + e.printStackTrace());
    }

    return result;
}
        
}
```

