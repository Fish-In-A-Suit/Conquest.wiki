The game loop is the heart of your game and is responsible for updating it and rendering onto the screen. A game loop runs continuously during gameplay. Each turn of the loop, it **processes user input** without blocking, **updates the game state**, and **renders the game**. It tracks the passage of time to **control the rate of gameplay**. 

It is said that the program spends nearly 90% of it's time in 10% of the code. Your game loop represents that 10%, so it has to be structured wisely so as not to cause any prooblems. The first key part that you should be familiar with is that while a game loop processes user input, it doesn't wait for it (for example, like text-editing software). It just keeps running - at it's simplest, it boils down to:

```java
while (true) {
  processInput();
  update();
  render();
}
```
- processInput() handles any user input that has happened since the last call
- update() advances the game simulation by one stop
- render() draws the game so the player can see what happened 

Each loop advances the state of the game by some amount. If we measure how quickly the game loop cycles in terms of real time, we get the game's frames per second - FPS.

There's a problem with the above game loop, however. It doesn't run at constant speed (which would later prevent accurate physics/simulation calculations). Two factors determine the frame rate. The first is the amount of work the game loop has to perform each cycle (more work = longer cycle), while the second is the speed of the underlying machine itself.

NOTE: **frame rate/frames per second(FPS)** is not the same as **ms (milliseconds) per frame**. Frame rate is the frequenc at which consecutive images called frames appear on display - in terms of the game loop, how many times the rendering method draws to the screen. Ms per frame is the amount of time it takes for one frame to be displayed onto the screen.


