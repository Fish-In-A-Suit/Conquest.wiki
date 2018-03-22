## Class layout
### static imports
  - org.lwjgl.glfw.GLFW.*
  - org.lwjgl.opengl.GL11.*
  - org.lwjgl.system.MemoryUtil.*,
### private instance fields
  - Thread renderingThread;
  - boolean running;
  - Window window;
 
### public methods
  - void start();
  - void run();
  - void update();
  - void render();
  - static void main(String[] args);

## Explanation
This is the class from where the whole of the program starts.

It implements the _**Runnable**_ interface. This interface should be implemented by any class whose instances are intended to be executed by a thread. That class MUST define a method with no arguments `run()`.

The `Runnable` interface provides only one method, and that is `run()`. Starting the thread (executing the `start()` method on a _**Thread**_ object) causes the object's `run()` method to be called in a separately executing thread.

 In the `main()` method, a new instance of class **Main** is created and then immediately called it's `start()` method.

The `start()` method first sets the `running` variable to **true** (which will be used later by the `run()` method). Then, it creates a reference to an object of type _**Thread**_ called **renderingThread**. This is done through the following constructor for _**Thread**_ class:

**Thread(Runnable target, String name)**

The target parameter must be an object which implements the _**Runnable**_ interface - in our example; target is set to **this**, which corresponds to the _**Main**_ object which calls the method.

Then, the `start()` method of that thread object is called, which "indirectly" calls the `run()` method. The `run()` method is provided by the _**Runnable**_ interface. All of the code that resides within the `run()` method will be executed on the **renderingThread**. 

Inside the `run()` method, first the `init()` method of _**Window**_ is called (`window.init()`).

Then, the main loop is started if boolean **running** is **true** (`while(running){}`). 
Inside the `while(running){}` loop, first all updates are collected via `update()`. Then, a new image is rendered on screen via `render()`.

Inside `update()`, first all of the pending input events (keyboard, mouse, etc) are collected by `glfwPollEvents()`. Simultaneously, if a key is pressed, the `invoke(...)` which is "hidden" in the second parameter of `glfwSetKeyCallback(...)` is activated and the code inside it executed:
```java
         glfwSetKeyCallback(windowHandle, (window, key, scancode, action, mods) -> {
             if (action != GLFW_RELEASE) {
		keys[key] = true;
	     } else {
		keys[key] = false;
	     }
	 });
```


Then, the program checks whether the statement `window.keys[GLFW_KEY_SPACE == true]` evaluates to **true**. Here, the value of the **GLFW_KEY_SPACE** (which is respresented as an int) plays as an index in the array **keys[]**, and we are checking it's value, which had been set by the second parameter in the `glfwSetKeyCallback(...)` method in the _**Window**_ class.




