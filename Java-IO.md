# Files and Streams
## [File](https://docs.oracle.com/javase/7/docs/api/java/io/File.html) object
  - Creation: via constructor **File(String pathname)**, _which creates a new _**File**_ instance by converting the given pathname string into an abstract pathname_
  - Check for existence: via method **public boolean exists()**: `file.exists()`
  - Check if it represents a directory: **public boolean isDirectory()**: `file.isDirectory()`

### Writing to a file
Writing to a file can be acheieved through an _**OutputStream**_ instance and using **write(byte[] b)** method, which writes **b.length** bytes from the specified byte array to that output stream. Furthermore, a **_[FileOutputStream](https://docs.oracle.com/javase/7/docs/api/java/io/FileOutputStream.html)_** (direct subclass of _**OutputStream**_) instance has to be used, since we will be writing to a file.

A _**FileOutputStream**_ can be created with the following constructors:
  - **FileOutputStream(File file)**, _which creates a file output stream to write to the file represented by the specified **File** object_
  - **FileOutputStream(String name)**, _which creates a file output stream to write to the file with the specified name (path)_

This instance (of _**FileOutputStream**_) can be created like this (**filePath** is a String representing the file path to which we wish to write): 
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
	public static void writeToFile(String filePath, String text) throws IOException {
		OutputStream outStream = new FileOutputStream(filePath);
		outStream.write(text.getBytes());
		outStream.close();
	}
```
### Using FileReader to read the contents of a file
The _**[FileReader](https://docs.oracle.com/javase/7/docs/api/java/io/FileReader.html)**_ class (java.io.FileReader) makes it possible to read the contents of a file as a stream of characters. It works much like the _**[FileInputStream](https://docs.oracle.com/javase/7/docs/api/java/io/FileInputStream.html)**_ except the _**FileInputStream**_ reads bytes, whereas the _**FileReader**_ reads characters. The _**FileReader**_ is intended to read text, in other words. One character may correspond to one or more bytes depending on the character encoding scheme.

Creation:
  - FileInputStream(File file), _which creates a **FileInputStream** by opening a connection to an actual file, the file named by the **File** object **file** in the file system_
  - FileInputStream(String name), _which created a **FileInputStream** by opening a connection to an actual file, the file named by the path name (**name**) in the file system_

### Using a BufferedReader to read from a file
The _**BufferedReader**_ class (java.io.BufferedReader) provides buffering to your _**Reader**_ instances. Buffering can speed up IO quite a bit. Rather than read one character at a time from the network or disk, the _**BufferedReader**_ reads a larger block at a time. This is typically much faster, especially for disk access and larger data amounts.

To add buffering to a _**Reader**_ instance, simply wrap it in a _**BufferedReader**_:
```java
BufferedReader bufferedReader = new BufferedReader(new FileReader("c:\\data\\input-file.txt"));
```

# References
  - [Jenkov Tutorials: FileIO](http://tutorials.jenkov.com/java-io/)