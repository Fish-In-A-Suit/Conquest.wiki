# Files and Streams
## [File](https://docs.oracle.com/javase/7/docs/api/java/io/File.html) object
  - Creation: via constructor **File(String pathname)**, _which creates a new _**File**_ instance by converting the given pathname string into an abstract pathname_
  - Check for existence: via method **public boolean exists()**: `file.exists()`
  - Check if it represents a directory: **public boolean isDirectory()**: `file.isDirectory()`

### Writing to a file
Writing to a file can be acheieved through an _**OutputStream**_ instance and using **write(byte[] b)** method, which writes **b.length** bytes from the specified byte array to that output stream. Furthermore, a **_[FileOutputStream](https://docs.oracle.com/javase/7/docs/api/java/io/FileOutputStream.html)_** (direct subclass of OutputStream) instance has to be used, since we will be writing to a file.

A FileOutputStream can be created with the following constructors:
  - **FileOutputStream(File file)**, _which creates a file output stream to write to the file represented by the specified **File** object_
  - **FileOutputStream(String name)**, _which creates a file output stream to write to the file with the specified name (path)_

This instance (of FileOutputStream) can be created like this (**filePath** is a String representing the file path to which we wish to write): 
```java
OutputStream outStream = new FileOutputStream(filePath);
```

Then, having created the output stream for the specified file, we have to write to it. For this, we use the **write(byte[] bytes)** method, where **bytes.length** of bytes from the specified byte array are written to the outputstream on which this method is called. To get a byte array from a String variable, call the **getBytes()** method on it, which transforms the String into an array of bytes:
```java
outStream.write(text.getBytes());
```
**text** represents the String variable which we wish to write to the file.

Whenever we finish writing to a file (using an output stream), we need to close it, so as to release any system resources associated with that stream. Make sure to call the **void close()** method!
```java
outStream.close();
```

Here is an example of a method which writes text (**text** parameter) to a specified file (which is accessed as thorugh it's string path - **path** parameter):
```java
    /**
     * This method writes text to a file
     * @param file A file to which to write text
     * @param text Text which will be written into the specified file
     * @throws IOException 
     */
	public static void writeToFile(String filePath, String text) throws IOException {
		OutputStream outStream = new FileOutputStream(filePath);
		outStream.write(text.getBytes());
		outStream.close();
	}
```

### Using a BufferedReader to read from a file
The Java BufferedReader class (java.io.BufferedReader) provides buffering to your Reader instances. Buffering can speed up IO quite a bit. Rather than read one character at a time from the network or disk, the BufferedReader reads a larger block at a time. This is typically much faster, especially for disk access and larger data amounts.

To add buffering to a Reader instance, simply wrap it in a BufferedReader:
```java
BufferedReader bufferedReader = new BufferedReader(new FileReader("c:\\data\\input-file.txt"));
```