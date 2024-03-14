Welcome to the Tic-Tac-Toe wiki!

This is a resource to document the sketching of the minimax decision tree. The tree is drawn and can be shown to the user when there are roughly 50 or fewer game states to generate (i.e. 50 or fewer calls to the minimax function).  For sense of scale, when the game is started, if the intelligent computer player goes first, there are 549,945 calls to the minimax function.  If the user goes first, this number drops down to 63,904 function calls as there are only 7 moves for the computer to consider. Once the number of available moves is 4 or less, visualization of the tree becomes more or less possible. Note there are some situations where with 4 moves left, 60 game states must be generated which does look crowded on the visual.

*Note this documentation assumes understanding of how the minimax algorithm works. See [this](https://cs.stanford.edu/people/eroberts/courses/soco/projects/2003-04/intelligent-search/minimax.html) reference for details.*

## Setup
Once the intelligent computer player reaches a point with 4 or fewer moves to consider, the View Minimax button is enabled and the user can click on it to trigger the event listener.  The callback function which gets passed in, implements the [p5.js](https://www.p5js.org) instance mode to create a drawing canvas.  This enables us to use a coordinate system to draw shapes and figures without having to use a bunch of HTML elements.

```
viewMinimax.addEventListener("click", startSketch);

function startSketch() {

	const s = function(sketch) {
		...
                ...
        };

	let myp5 = new p5(s, p5Container);
}
```
Next to begin drawing the tree diagram there are two essential arrays required: a mapping array and a board states array.

## Mapping Array
The mapping array is created in a two step process. The first step is to keep track of the current depth of each minimax function call as they are made. This creates a sequential trail to link game states with the correct branch and parent node. Take the example below:

![alt text](https://github.com/adam-p/markdown-here/raw/master/src/common/images/icon48.png "Logo Title Text 1")

