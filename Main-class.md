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

The `start()` method first sets the `running` variable to **true** (which will be used later by the `run()` method). Then, it creates a reference to an object of type _**Thread**_ called **renderingThread**. This is done through the following constructor for *Thread* class:

**Thread(Runnable target, String name)**

The target parameter must be an object which implements the **Runnable** interface - in our example; target is set to **this**, which corresponds to the **Main** object.

Then, the *start()* method of that thread object is called, which "indirectly" calls the **run()** method. The **run()** method is provided by the **Runnable** interface. All of the code that resides within the run method will be executed on the **renderingThread**. 

Inside the **run** method, first the init() method of the window is called (*window.init()*). This sets up the window. 

Then, the main loop is started if boolean **running** is **true** (*while(running){}*). 

Inside the *while(running){}* loop, first all updates are collected via **update()**. Then, a new image is rendered on screen via **render()**.

Inside **update()**, first all of the pending input events (keyboard, mouse, etc) are collected by **glfwPollEvents()**. Simultaneously, if a key is pressed of course, the invoke method from the Input class is called and true/false are assigned whether a specific key was pressed or released.

Then, the program checks whether the statement *Input.keys[GLFW_KEY_SPACE]* evaluates to **true**. Here, the value of the **GLFW_KEY_SPACE** (which is respresented as an int) plays as an index in the array **keys**, and we are checking it's value, which had been set by the invoke(...) method in the Input class. If it is true, then execute the code inside of the if statement:

-------------------------------------------------------------
if (Input.keys[GLFW_KEY_SPACE]) {
			System.out.println("SPACEBAR was pressed");
		}
-------------------------------------------------------------




