Welcome to the p5PlayFlappyTemplate wiki!
Here you'll learn how to make a clone of Flappy Bird.
### "p5.play is a p5.js library for the creation of games and playthings"
We'll be using [p5.play](), a JavaScript library, to write the game's logic. p5.play extends another library, [p5](https://github.com/processing/p5.js/wiki/p5.js-overview), to allow you to easily code **sketches**. Programs that use p5 are referred to as sketches, as p5 allows you to draw shapes and colors with your code.

In p5 (and therefore p5.play), there are two functions that are called. `setup` is called once at the start of the program. `draw` is called 60 times per second. The draw function is the heart of the game, otherwise known as the [game loop](http://gameprogrammingpatterns.com/game-loop.html). 