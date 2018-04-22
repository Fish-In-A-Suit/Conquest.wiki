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
 