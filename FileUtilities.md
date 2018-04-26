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
