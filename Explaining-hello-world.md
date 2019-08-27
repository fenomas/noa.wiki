This page will show you how to make a simple game using Noa.

First follow the steps [here](https://github.com/andyhall/noa-examples#usage) and continue reading when you are done.

Next let's look through all the code in the `hello-world` example, and explain what each line does.

```js
'use-strict'
```
[Click here](https://www.w3schools.com/js/js_strict.asp) to learn what it does.

```js
import Engine from 'noa-engine'
```
Imports the Noa Engine

```js
var opts = {
    debug: true,
    showFPS: true,
    chunkSize: 32,
    chunkAddDistance: 2.5,
    chunkRemoveDistance: 3.5,
}
```
These are the main options for the game. Here is a list of them and what they do:
* `debug: boolean` - Turns on or off debug mode for Noa.
* `showFPG: boolean` - Turns on or off the FPS counter on the top right side of the screen.
* `inverseY: boolean` - Invert the mouse Y.
* `inverseX: boolean` - Invert the mouse X.
* `chunkSize: int` - The size of chunks. Recommended value is 32.
* `chunkAddDistance: float` - How far away you have to be before a chunk loads.
* `chunkRemoveDistance: float` - How far away you have to be before a chunk unloads.
* `blockTestDistance: int` - ? (someone please fill this)
* `texturePath: string` - The main texture path.
* `playerStart: float[3]` - The starting position of the player.
* `playerHeight: float` - The height of the player.
* `playerWidth: float` - The width of the player.
* `playerAutoStep: boolean` - Weather the player can step up blocks or not.
* `useAO: boolean` - Use [Ambient Occlusion](https://en.wikipedia.org/wiki/Ambient_occlusion),
* `AOmultipliers: float[3]` - ? (someone please fill this)
* `reverseAOmultiplier: float` - ? (someone please fill this)