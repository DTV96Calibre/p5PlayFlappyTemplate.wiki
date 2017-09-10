Welcome to the p5PlayFlappyTemplate wiki!
Here you'll learn how to make a clone of Flappy Bird.
### "p5.play is a p5.js library for the creation of games and playthings"
We'll be using [p5.play](), a JavaScript library, to write the game's logic. p5.play extends another library, [p5](https://github.com/processing/p5.js/wiki/p5.js-overview), to allow you to easily code **sketches**. Programs that use p5 are referred to as sketches, as p5 allows you to draw shapes and colors with your code.

To begin, download the code from this repository. _sketch.js_ has some skeleton code which will run when you open _index.html_ with a web browser.

In p5 (and therefore p5.play), there are two functions that are called. `setup` is called once at the start of the program and `draw` is called 60 times per second. The draw function is the heart of the game, otherwise known as the [game loop](http://gameprogrammingpatterns.com/game-loop.html). Because it's constantly being executed, we can put the main game logic here, allowing for things to change over time. Not only will the draw function draw everything on the screen, but it will also call functions that control the logic of the game, such as making the flappy bird flap or collide with a pipe. As defined in gameprogrammingpatterns.com, **"A game loop runs continuously during gameplay. Each turn of the loop, it processes user input without blocking, updates the game state, and renders the game. It tracks the passage of time to control the rate of gameplay."**

## First steps
