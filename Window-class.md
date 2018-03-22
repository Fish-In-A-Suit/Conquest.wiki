## Class layout
### Static imports
  - org.lwjgl.glfw.GLFW.*;
  - org.lwjgl.opengl.GL11.*;
  - org.lwjgl.System.MemoryUtil.*;
 
### Regular imports
  - org.lwjgl.glfw.GLFWVidMode

### Public instance fields
  - long windowHandle

###  Private instance fields
  - int WIDTH
  - int HEIGHT
  - int TITLE

### Public methods
  - init()

## Prerequisites/theory
This class deals with creating the window and initializing OpenGL context. Then, the **windowHandle** variable which holds the reference to the window object is set as public, so that it can be used elsewhere in the code, particularly the Main class.

### Why is the windowHandle of type long?
Shouldn't it be an object? LWJGL is an extension library for OpenGL (which was written in C). There are no objects in C. Instead, you create them as "handles" - which point to a specific memory location. Therefore, the **windowHandle** field is of type long - it holds numbers which point to a location in memory.

### Difference between C and Java methods
C is a function (method) - oriented language, while Java is object oriented. In C you therefore pass an "object" reference as a parameter. This looks like:

_**glfwMakeContextCurrent(long window)**_

In Java, on the other hand, you first create an object reference of a particular type/class and then call the type-specific methods of that class through the reference created.

`Window window = new Window();`

`window.makeContextCurrent();`
(only as an example)

### Data structures
Data stucture is a particular way of storing data in a computer so that it can be accessed and modified efficiently. It is a collection of data values, the relationships between them and the operations that can be performed on the data.

There are various different data structures, which are mostly built upon simpler primitive data types:
  - **array**: a number of same- data -typ elements in a specific order.
  - **linked list**: a linear connection of various different types of data types
  - **struct** (also called a "record" or a "tuple") is a value that contains other values, typically in fixed number and sequence and indexed by names. The elements of a struct are called fields or members. For example, the struct GLFWVidMode contains width, height, 
  - **union**:  is a data structure that specifies which of a number of permitted primitive types may be stored in its instances, e.g. float or long integer. Contrast with a record, which could be defined to contain a float and an integer; whereas in a union, there is only one value at a time
  - **class**: is a data structure that contains data fields, like a struct, as well as various methods which operate on the contents of the record. In the context of object-oriented programming, records are known as plain old data structures to distinguish them from classes

### Opaque types
In computer science, an **opaque data** type is a data type whose concrete **data structure** is not defined in an interface. This enforces information hiding, since its values can only be manipulated by calling subroutines that have access to the missing information. The concrete representation of the type is hidden from its users, and the visible implementation is incomplete. A data type whose representation is visible is called **transparent** (opposite to opaque).

An opaque class could be visualised as a class which has all of it's fields private, while the methods for accessing the values of those fields public. The only thing which programmer can do in such case is to take the memory address of that object, to produce an **opaque pointer** and then call the methods for that data type through that pointer.

A **pointer** is a variable (or object) whose value refers to (or points to) an another value - the memory address of another object (for example, `long window;`, which holds the memory address of the monitor). Obtaining the value of that memory address is known as **deferencing the pointer**.

An **opaque pointer** is a pointer referencing an opaque type (class).

### Anonymous inner classes
"the basic element of understanding lambda expressions"

In Java, anonymous inner classes provide a way to implement classes that may occur only once in an application. For example, in a standard Swing or JavaFX application a number of event handlers are required for keyboard and mouse events. Rather than writing a separate event-handling class for each event, you can write something like this:
```java
JButton testButton = new JButton("Test Button");
testButton.addActionListener(new ActionListener(){
 @Override public void ActionPerformed(ActionEvent ae) {
     System.out.println("Click detected");
 }
}
```

Otherwise, a separate class that implements _**ActionListener**_ is required for each event. By creating the class in place where it is needed, the code is a little easier to read. This is also used with the _**GLFWKeyCallback**_ class - instead of creating a separate _**Input**_ class (which is now deprecated in my code) to provide the functionality of _**GLFWKeyCallback**_, you "create an inner class" with the use of lambda expressions.

The interface of _**ActionListener**_ looks something like:
```java
package java.awt.event;
import java.util.EventListener;

    public interface ActionListener extends EventListener {
        public void actionPerformed(ActionEvent e);
    }
```

The _**ActionListener**_ example is an interface with only one method. With Java SE 8, an interface that follows this pattern is known as a **functional interface**.

**Note**: This type of interface, was previously known as a **Single Abstract Method type (SAM)**.

Using functional interfaces with anonymous inner classes are a common pattern in Java. In addition to the _**EventListener**_ classes, interfaces like _**Runnable**_ and _**Comparator**_ are used in a similar manner.

**Therefore, functional interfaces are leveraged for use with lambda expressions.**


### Lambda expressions
Lambda expressions are an important feature to Java 8. They provide a clear and concise way to reresent a interface using an expression. 

Lambda expressions address the bulkiness of anonymous inner classes by converting five lines of code into a single statement. They consist of the following parts:

| argument list | arrow token | body |
| ------------- | ----------- | ---- |
| (int x, int y)|     ->      | x + y|

The argument list refers to the method of the interface which you're trying to use lambda expressions for. For example, if you wanted to acces the `run()` method of the _**Runnable**_ interface, you'd write ` () -> System.out.println("lel");`. Whereas, if you're trying to use the `invoke(long window, int key, int scancode, int mods)` method of the GLFWKeyCallbackI interfact with lambdas, you'd write: `(long window, int key, int scancode, iny mods) -> {/block of code/}`

The body can be either a single expression or a statement block. In the expression form, the body is simply evaluated and returned. In the block form, the body is evaluated like a method body and a return statement returns control to the caller of the anonymous method.

Now, three different approaches will be shown of implementing a Runnable object and starting it's thread:
Approach one: create and start a thread by creating an anonymous class that implements the _**Runnable**_ interface:
```java
Runnable task1 = new Runnable(){
    @Override
    public void run(){
        System.out.println("Task #1 is running");
    }
};
Thread thread1 = new Thread(task1);
thread1.start();
```

Or pass the anonymous class directly in the thread constructor:
```java
Thread thread1 = new Thread(new Runnable() {
    @Override
    public void run(){
        System.out.println("Task #1 is running");
    }
});
thread1.start();
```

Now, for the part with lambda expressions:
```java
Runnable task2 = () -> { System.out.println("Task #2 is running"); };
new Thread(task2).start();
```

### Depth test
todo
[Depth test](https://www.khronos.org/opengl/wiki/Depth_Test)

### Difference between an expression and a statement
todo: https://www.thoughtco.com/expression-2034097

## Explanation
  - `int WIDTH`: the width of the window
 in pixels
  - `int HEIGHT`: the height of the window in pixels
  - `String TITLE`: the title of the window


The main method provided by the Window class is `init()`. It is responsible for:
  - initializing GLFW and checking if it was properly initialized
  - setting the window hints (those are some of the variables which determine the context - how OpenGL operates)
  - creating a window
  - handling failed window creation
  - setting the key callback
  - centering the window to the centre of the screen
  - making the context current on the specified window

### Initialize GLFW and check if it was properly initialized
GLFW is initialized with the method **public static boolean glfwInit()**. 

Before most GLFW functions can be used, GLFW must be initialized, and before an application terminates GLFW should be terminated in order to free any resources allocated during or after initialization.

If this function fails, it calls `glfwTerminate()` before returning. If it succeeds, you should call `glfwTerminate()` before the application exits.

There are two return values for this method:
  - **GL_TRUE** (if initialization succeeded)
  - **GL_FALSE** (initialization failed)

### Setting up window hints
Window hints are a way of determining properties of a to-be-created window and context. Some affect the window itself, others affect the framebuffer and context.

Make sure to set the desired window hints BEFORE the creation of the window. 

These hints are set to their default values at the point of GLFW initialization (`glfwInit()`). They can be set to different values manually, one by one:
**glfwWindowHint(int hint, int value)**

  - **hint** = the window hint name
  - **value **= mainly **GL_TRUE** or **GL_FALSE**, look up the API for more different options... values are hint-specific!

They can be reset to their default values all by once using:
`glfwDefaultWindowHints()`.

Some of the more widely used window hints are:
  - **GL_RESIZABLE**; specifies whether the window can be resized
  - **GL_VISIBLE**; specifies whether the window is visible

### Creating the window
The window and it's associated OpenGL context are created with the method:

**public static long glfwCreateWindow(int width, int height, String title, long monitor, long share)**

This method returns type **long** which corresponds to the memory address of the window. Therefore, it's safe to create a variable that holds this long address in your code:

`windowHandle = glfwCreateWindow(...)`

**NOTE:** Before you can use the context, you need to make it current!

If monitor is set to null, then the created window will be in windowed mode. If you want to create a fullscreen window, you should specify the primary monitor as the **monitor** parameter inside the `glfwCreateWindow(...)` method. 

### Handle failed window creation
Failed window creation throws a _**RuntimeException**_.

RuntimeException is the superclass of those exceptions that can be thrown during the normal operation of the Java Virtual Machine.

RuntimeException and its subclasses are **unchecked exceptions**. Unchecked exceptions do not need to be declared in a method or constructor's throws clause if they can be thrown by the execution of the method.

A runtime exception can be created with the constructor:

**RuntimeException(String message)** - it constructs a new runtime exception with the specified 

### Position the window to the center of the screen
The process of doing it:
  - get the properties of the video mode of the monitor
  - extract the width and height from the video mode 
  - set the window position based on the "extracted" width and height

The properties of a monitor are captured inside the video mode of that monitor. The video mode in LWJGL3 is represented as a class - GLFWVidMode, which holds all of the information about the properties of a monitor.

To capture the properties of a monitor, first create a reference to the GLFWVidMode class:

`GLFWVidMode vidmode` ... (1)*

then, to assign the reference vidmode the current video mode of a monitor:

(1) ... `= glfwGetVideoMode(glfwGetPrimaryMonitor());`*  

`public static GLFWvidmode glfwGetVideoMode(GLFWmonitor monitor)`:

This method  returns the current video mode (hence, the return type is _**GLFWVidMode**_) of the specified monitor, or **NULL**, if an error occurred.

The method 
**public static GLFWmonitor glfwGetPrimaryMonitor()** returns the primary monitor (and we need to pass that as a parameter to `glfwGetVideoMode()`).

The monitor object is represented as an opaque type _**GLFWmonitor**_. What the hell was just told!? -> GLFWmonitor is a "**struct**", meaning that it holds several private values which we can acces via methods (such as `width()` and `height`).

The properties of the monitor are captured inside the _**GLFWVidMode**_ struct (which we assigned the reference/pointer called **vidmode**). 

The height and width of the window can be expressed in screen coordinates like so:
  - `vidmode.height()`
  - `vidmode.width()`

To position the window to the center of the screen, you need to subtract the width and height of window from the width and height of the screen and divide that by two.

Poisition the window using the following method:
**public static void glfwSetWindowPos(window, xpos, ypos)**, where:
  - **window** represents the variable that holds the information (therefore, is a pointer) about the window's memory location 
  - **xpos** and **ypos** represent the x and y coordibates of the screen (expressed in screen pixels)

### Set up a key callback
**DEPRECATED:**
> To get the input events, you need to create a new _**GLFWKeyCallback**_ object. To start getting input you will need to set a key callback to GLFW using that GLFWKeyCallback object. 

> **glfwSetKeyCallback(long window, GLFWkeyfun cbfun);**

> This method sets the key callback of the specified window, which is called when a key is pressed, repeated or released.

> You pass in a window handle as the first parameter and an instance of a class which implements the _**GLFWKeyCallback**_ with the method `invoke(...)` as the second parameter.

> The key callback is called every time a key is pressed, released or held. The information about the event is sent off to the `invoke(...)` method, inside which code is written to handle that event.


Another way of achieving the same effect is to use lambda expressions:

```java
glfwSetKeyCallback(window, keyCallback = GLFWKeyCallback.create((window, key, scancode, action, mods) -> {
        if (action != GLFW_RELEASE) {
		keys[key] = true;
	} else {
		keys[key] = false;
	}
}));
```

or: 

```java
glfwSetKeyCallback(windowHandle, (window, key, scancode, action, mods) -> {
	if (action != GLFW_RELEASE) {
		keys[key] = true;
	} else {
		keys[key] = false;
	}
});
```


### Make the context current
Think of a context as an object that holds all of OpenGL; when a context is destroyed, OpenGL is destroyed. It comprises various resources/variables, such as:
  - driver resources in RAM
  - texture IDs assigned
  - VBO IDs assigned
  - enabled states (ex. GL_BLEND, GL_DEPTH_TEST)
  - etc

**No calls to OpenGL methods can be made on a desired thread until the context is made current**

Contexts are localized within a particular process of execution (an application, more or less) on an operating system. A process can create multiple OpenGL contexts. Each context can represent a separate viewable surface, like a window in an application.

Each context has its own set of OpenGL objects, which are independent of those from other contexts. A context's objects can be shared with other contexts.

In order for any OpenGL commands to work, a context must be current; all OpenGL commands affect the state of whichever context is current. The current context is a thread-local variable, so a single process can have several threads, each of which has its own current context. However, a single context cannot be current in multiple threads at the same time.

To make the context current, use the **public static void glfwMakeContextCurrent(long window)** method. Pass in windowHandle.

## Create the GL capabilities - enable OpenGL methods to be called
Instances of GLCapabilities can be created with the `GL.createCapabilities()` method. An OpenGL context must be current in the current thread before it is called.  When the aforementioned method is called, a new instance of _**GLCapabilities**_ is created. A complete reference for the GLCapabilities class can be seen [here](https://javadoc.lwjgl.org/org/lwjgl/opengl/GLCapabilities.html).

To create a new instance of _**GLCapabilities**_, call the method `GL.crateCapabilities()` and make sure that the glfwContext is already created.

## Enabling and disabling various gl capabilities
`glEnable` and `glDisable` enable and disable various capabilities. Use `glIsEnabled` or `glGet` to determine the current setting of any capability. The initial value for each capability with the exception of **GL_DITHER** and **GL_MULTISAMPLE** is **GL_FALSE**.
Both glEnable and glDisable take a single argument, cap, which can assume one of the [following values](https://www.khronos.org/registry/OpenGL-Refpages/gl2.1/xhtml/glEnable.xml). Here, only the values that are used in my code will be explained:
* **GL_DEPTH_TEST**: If enabled, do depth comparisons and update the depth buffer.