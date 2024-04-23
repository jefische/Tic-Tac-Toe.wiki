Welcome to the Tic-Tac-Toe wiki!

This is a resource to document the sketching of the minimax decision tree. The tree is drawn and can be shown to the user when there are roughly 60 or fewer game states to generate (i.e. 60 or fewer calls to the minimax function).  For sense of scale, when the game is started, if the intelligent computer player goes first, there are 549,945 calls to the minimax function.  If the user goes first, this number drops down to 63,904 function calls as there are only 7 moves for the computer to consider. Once the number of available moves is 4 or less, visualization of the tree becomes more or less possible. Note there are some situations where with 4 moves left, 64 game states must be generated which does overcrowd the visual.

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
Next to begin drawing the tree diagram there are two primary arrays required: a mapping array and a board states array.

## Mapping Array
The mapping array is essentially a multi-dimensional array which acts as a skeleton for the tree structure, wherein nodes that branch out from a parent node (generating additional game states) are represented as nested elements under the parent. This array is created in a two step process. The first step is to keep track of the current depth of each minimax function call as they are made. This creates a sequential trail to link game states with the correct branch and parent node. In the source code this tracking is stored in the `depthMapping` array. Take the example below:

![alt text](https://github.com/jefische/Tic-Tac-Toe/blob/main/assets/TTT_game_13_v2.png "13 function calls")

The computer player is 'O' and the user is 'X' in the game shown above. The last move made is the square highlighted in yellow, which was the computer player. For the computer to make this decision, there were 3 open squares to consider. As the minimax algorithm progresses, calls are made down a single possible game until an end state is reached, and then works it's way back up the branch. In this case the depth array would look like this:

`depthMapping = [1,2,3,2,3,1,2,2,3,1,2,2,3];`

With the start of the decision tree being a depth of 0, the algorithm steps through a game simulation until reaching an end state which in this example happens at depth's 2 or 3. See the corresponding tree diagram below for clarity:

![alt text](https://github.com/jefische/Tic-Tac-Toe/blob/main/assets/TTT_tree_13_v2.png "decision tree")

The next step is to convert the `depthMapping` array into a nested format which we can use to recursively draw the tree. Using the same example from above, the nested array would look like the following:

```
mapNested = [[[3],[3]],[2,[3]],[2,[3]]];

OR

mapNested = [ [ [3],
                [3] 
	      ],
	      [  2,
                [3] 
	      ],
	      [  2,
                [3] 
	      ]
	    ];
```
The code for transforming this array uses a recursive function [mutateArray](https://github.com/jefische/Tic-Tac-Toe/blob/main/js/sketch.js?plain=1#L170) which can be reviewed in the repository. With the mutated array, the `drawTree` function will sketch all sibling nodes together before moving down the tree to the next nested structure. Note this ordering is not identical to the minimax algorithm ordering (shown in `depthMapping`) but does move top to bottom, left to right in a similar fashion.

## Board States Array
The board states array captures the current 'X' and 'O' positions in the game, at a particular state in the simulation. Thus for each game state or node that is sketched in the decision tree, a corresponding board state is captured in the `boardStates` array. This array is also a nested array, where each nested element represents all captured game states at a particular depth. Continuing with the same example as above, the `boardStates` array would look like the following:

```
boardStates = [
	[	[-1,-1,1,1,1,undefined,-1,undefined,undefined]], // depth 0

	[	[-1,-1,1,1,1,-99,-1,undefined,undefined],  // depth 1
		[-1,-1,1,1,1,undefined,-1,-99,undefined],
		[-1,-1,1,1,1,undefined,-1,undefined,-99]],

	[	[-1,-1,1,1,1,-1,-1,99,undefined],  // depth 2
		[-1,-1,1,1,1,-1,-1,undefined,99],
		[-1,-1,1,1,1,99,-1,-1,undefined],
		[-1,-1,1,1,1,undefined,-1,-1,99],
		[-1,-1,1,1,1,99,-1,undefined,-1],
		[-1,-1,1,1,1,undefined,-1,99,-1]],

	[	[-1,-1,1,1,1,-1,-1,1,-99],  // depth 3
		[-1,-1,1,1,1,-1,-1,-99,1],
		[-1,-1,1,1,1,-99,-1,-1,1],
		[-1,-1,1,1,1,-99,-1,1,-1]],

];
```

In each game captured, 1 represents an 'X', -1 represents an 'O', 99 represents an 'X' as the last move made, -99 represents an 'O' as the last move made, and undefined are empty squares. As a side note, in the source code the `boardStates` and `depthCount` arrays are the same with one being a deep clone of the other. 

## The drawTree Function
With the two primary arrays created, the `drawTree` function can use the mapping and game states to sketch the decision tree. This function takes 5 arguments: the mapping array, an initial x-coordinate from the canvas, a current depth integer, a row spacing integer, and a height spacing integer.

```
sketch.drawTree = function(mapArray, corner, depth, spacing, height) {
     ...
}
```

When thinking through the logic to drawing a decision tree systematically, the positioning and spacing aspect between boards becomes quite challenging as terminal nodes (i.e. game end states) can be reached at different depths for a single tree. Thus while the following solution works for trees with 64 or fewer nodes, it is by no means the only way to space the nodes or even the most effective way. One can imagine there is a much cleaner mathematical approach which could scale to larger trees if desired.

Nonetheless, this solution starts with a single x-coordinate which in the source code is represented as `firstCornerX` and is the second argument passed to `drawTree`. `firstCornerX` centers the initial board at the top of the canvas. In a p5.js canvas the x-values increase from left to right, and the y-values increase from top to bottom. Importantly the origin (0,0) is the top left corner of the canvas, and negative values simply wrap around the canvas moving right to left, bottom to top. As mentioned previously, the initial board is the top of the tree which is depth 0, and can be thought of as the root node. This is the third function argument and each branch down the tree then represents the next depth. 

How to size each node can be solved by first considering the width of the tree. This is determined by identifying the depth with the most number of nodes, which will often be depth 2, and adding a spacing multiplier.  To illustrate let's work with the same example from before. As shown below, depth 0 is always 1 node, depth 1 has 3 nodes, depth 2 has 6 nodes, and depth 3 has 4 nodes.

![alt text](https://github.com/jefische/Tic-Tac-Toe/blob/main/assets/TTT_tree_13_v2.png "decision tree")

Because depth 2 has the most number of nodes, the width of the tree needs to accommodate at least this many nodes along with sufficient space between them. This is reflected in the source code by setting the size dimension of each node to be the width of the viewport divided by the product of the max nodes per depth and a spacing factor. For example:

```
dimX = sketch.width/(maxColumns*2.5);
```

The fourth argument is the row spacing value which is the most challenging. The row spacing value is used to separate sibling nodes and also to calculate the row length required for each node family. Using the same example above, moving from depth 1 to depth 2 it becomes clear that the spacing between nodes on the x-axis changes. Furthermore, we want to center align child nodes underneath their parent nodes without overlapping other node families in the same depth. To see this more clearly consider the following example with 46 nodes.

![alt text](https://github.com/jefische/Tic-Tac-Toe/blob/main/assets/TTT_tree_46_v2.png "decision tree")

To handle this the spacing needs to shrink as we move down the tree. With 4 nodes in depth 1 the default spacing value is 11, which means that from the corner of one board to the next is 11 units (10 units between boards). Alternatively with 3 nodes in depth 1 the default spacing is 5. Dividing the spacing by the depth provides an updated spacing value for subsequent recursive calls to `depthTree`.

For more clarity, let's step through some of the nuance for the board above:

With 4 nodes in depth 1, spacing of 11 divides into depth 2 to provide an updated spacing of 5.5 (or 4.5 units between boards), which ultimately is too big. This leads to a `subRowLength` of 12 (5.5*2 + 1) which causes overlapping game states with other node families in the same depth. To fix this we subtract 4 units of total spacing (2 from each spacing length) to get an updated spacing value of 3.5 (or 2.5 units between boards). This corrects the overlapping issue, and also updates `subRowLength`, the x-value for spacing node corners, the branches, and the next `newCorner` argument passed to `drawTree`. With 3 nodes however, spacing of 5.5 is sufficient creating a spacing of 4.5 between nodes and no overlap.

For the fifth argument, an arbitrary initial height (y-value) of 10 is passed in to draw the first board, then each subsequent depth a fixed height value is used to move down the tree. 

