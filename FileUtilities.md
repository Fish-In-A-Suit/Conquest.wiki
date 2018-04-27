This class provides functionality to handle files. Currently, this class contains only one method, which is **public static String loadResource(String fileName) throws Exception**. This method takes in a path of a file, reads it and returns the full content of that file represented as a String.

First, all of the method-local variables are initialized and declared. I've also added a a start and end measurement in nanoseconds, which is then used to calculate the amount of time it took to read the whole file:

```java
    	System.out.println("[FileUtilities.loadResource]: Loading file " + filePath + "...");
    	double start = System.nanoTime();
    	
        String line = null;
        StringBuilder stringBuilder = new StringBuilder();
        String lineSeparator = System.getProperty("line.separator");
```
A StringBuilder instance (stringBuilder)

Then, to create a connection to and read the while, a try-with-resources statement is used (basically a try statement which declares one or more resources inside parentheses). It ensures that each object specified as resource is closed at the end of the statement by itself, regardless of whether the try statement completes normally or abruptly:
```java
        try (
            InputStream in = Class.forName(FileUtilities.class.getName()).getResourceAsStream(filePath);
            BufferedReader bufferedReader = new BufferedReader(new InputStreamReader(in));
            )
        {

        	while((line = bufferedReader.readLine()) != null) {
        		stringBuilder.append(line);
        		
        		while((line = bufferedReader.readLine()) != null) {
        			stringBuilder.append(lineSeparator);
        			stringBuilder.append(line);
        		}
        	}
        	bufferedReader.close();
        } 
```
The resources to the try statement are **in** (an instance of [InputStream](http://tutorials.jenkov.com/java-io/inputstream.html)) and **bufferedReader** - an instance of BufferedReader, which provides buffering to the types of Readers (ex. FileReader, InputStreamReader). Rather than having to read one byte at a time, BufferedReader can read the whole lines which speeds up IO a lot.

Then, inside the "main" try block, a nested while loop is in place to read through the file. The order of reading the contents of the file goes like this:
  - read  the first line
  - insert linebreak
  - read next line
  - // make sure not to insert line break at the end

