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

public static String readFile(String filePath) {
    String line = null;
    StringBuilder stringBuilder = new StringBuilder();
    String lineSeparator = System.getProperty("line.separator");

    InputStream filePathStream = loadPathAsInputStream(filePath);
    
    BufferedReader bufferedReader = new BufferedReader(new InputStreamReader(filePathStream));

    while((line = bufferedReader.readLine()) != null) {
        stringBuilder.append(line);

        while((line = bufferedReader.readLine()) != null) {
            stringBuilder.append(lineSeparator);
            stringBuilder.append(line);
        }
    }
    bufferedReader.close();
    return stringBuilder.toString();
}

private InputStream loadPathAsInputStream(String inPath) {
    InputStream result = null;
 
    try {
        result = Class.forName(FileUtilities.class.getName()).getResourceAsStream(inPath);
    } catch (ClassNotFoundException e) {
        System.out.println("Couldn't convert file path of file " + path + " to InputStream..." + "\n" + e.printStackTrace());
    }

    return result;
}
```
The method **public static void readFile(String filePath)** takes in a path of a file, reads it, stores it's contents inside a String, which it then returns. First, the method-local variables are declared and initialized. Take note of the **lineSeaparator**, which is used to insert line breaks after reading each line of a file. Each operating system has it's own specific character to represent a line separator, so it's best to use `System.getProperty("line.separator")` to acquire the system-specific line separator.

Then, the private **filePath** parameter is sent to the **InputStream loadPathAsInputStream(String inPath)** method, which creates an _**InputStream**_ connection to the file with that address. Then, this _**InputStream**_ is used by the first method to create a new _**BufferedReader**_ instance (which in turn uses InputStreamReader to read the bytes from the file which is represented by InputStream).

Now all there is to do is to read the file! This is done with a nested while loop. The condition we are checking is if **_BufferedReader_** ever reads the end of the file (a line which **bufferedReader** object reads is represented as _**String**_ variable **line**). In this case, it returns null --> check when that occurs as the condition for the while loop: `while ((line = bufferedReader.readLine()) != null)`.

In the first section of the while loop, the first line of the file is read. Then, it makes sense that the line has to be broken, so the new call to readLine() starts in a new line and not in the same as the previous call. This would look like so:
```java
while ((line = bufferedReader.readLine()) != null) {
    stringBuilder.append(line);
    stringBuilder.append(lineSeparator);
}
```
This is not satisfactory. When the end of the file is reached, no more line breaks should be appended, as this might cause bugs. The above code, however, does just that. When the final line of code is read, it is followed by an appended line separator. To get rid of this issue, create a nested while loop with the same condition as the "parent" while loop, just make it so that the call to separate the lines is made first and the call to append a new line second:
```java
while ((line = bufferedReader.readLine()) != null) {
    stringBuilder.append(line); //this appends the first line
			
    while((line = bufferedReader.readLine()) != null) {
	    stringBuilder.append(lineSeparator);
	    stringBuilder.append(line);
    }			
}
```
When the final line is reached, no more line breaks are added, which is AWESOME.
