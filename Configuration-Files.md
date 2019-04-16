# Summary
Configuration files tell Omnichess the rules of the game. They are JSON files that describe the board, the pieces that can appear on it, the players of the game, the ways the game can end, and the initial setup of the board. Since they are complicated, this page will use a chess configuration file as an example. A few rules are changed slightly, and will be called out below (and hopefully fixed in future versions!). The full configuration file appears at the end of this page.

# Overview
    {
        "board": { ... },
        "pieces": { ... },
        "players": { ... },
        "endConditions": { ... },
        "boardState": { ... }
    }

The above lays out the general structure of a configuration file for Omnichess. The order of the five components does not matter. Each section will be explained in more detail below.

# The Board
    {
        "board": {
            "lengths": [8, 8],
            "adjacencyMatrix": null,
        },
        ...
    }

The Board section defines the layout of the board. It is an object with three elements:
 * __Lengths:__ This is an array. It lists the length of the board in each dimension. Above, we define a board with 8 rows and 8 columns. "Higher" dimensions come first. In a three-dimensional board, the first number would be layers, the second would be rows, and the third would be columns.
 * __Adjacency Matrix:__ If you want an ordinary, rectangular board, this argument should be left null. If you would like to define your own adjacency matrix, you may enter it here. A separate article will be written on adjacency matrices, and this will link to it.

# The Pieces
    {
        "pieces": [{
            "move": "(1, 2)j; (2, 1)j",
            "capture": "",
            "moveCapture": "(1, 2)j; (2, 1)j",
            "identifier": "N",
            "value": 1
        },
        {
            ...
        }],
        ...
    }

The Pieces section describes the pieces that the game can be played with. It is an array of objects, each of which has five properties (move, capture, moveCapture, identifier, and value). You only need to define each type of piece once. Although a game of chess has four knights, the above only has to be included once, not four times. The attributes for each piece type work as follows:

 * __Move:__ This is a list of vectors describing where the piece can move.
 * __Capture:__ This is a list of vectors describing where the piece can capture. The piece does not need to move to capture these locations.
 * __MoveCapture:__ This is a list of vectors describing where the piece can capture by moving to that location. In chess, only pawns have a different list for Move and MoveCapture, and no piece has any Capture vectors.
 * __Identifier:__ How to display the piece on the board. It is strongly advised to use short names.
 * __Value:__ The relative value of a piece. If omitted, defaults to 1. Used by the CPU to prefer capturing high-value pieces, and to prefer saving its own high-value pieces.

For more advice on the vector notation used by the Omnichess project, look at [Specialized Vector Notation](https://github.com/joeabolt/Omnichess/wiki/Specialized-Vector-Notation).

# The Players
    {
        "players": [{
            "identifier": "White",
            "color": "#0088FF",
            "direction": [1, -1],
            "dropablePieces": "",
            "capturedPieces": "",
            "isCPU": true,
            "caution": 0.75,
            "weightCapture": 0.8,
            "weightMove": 0.2,
            "weightControl": 0.8,
            "weightInfluence": 0.2
        },
        {
            ...
        }],
        ...
    }

The Players section describes the players of the game. Much like the pieces section, this is an array of objects. Unlike pieces, each object in the list represents a different player, and the order does matter - the first player in this list will play first, the second will play second, and so on and so forth. The attributes for the different players are as follows:

 * __Identifier:__ This is how to identify the player.
 * __Color:__ This is what color to use to mark this player. The color selected should contrast well with both black and white.
 * __Direction:__ This is a direction adjusting what way is "forward" for a player. In this example, white starts at the bottom, so it's y-component is reversed (so "forward" is up, not down).
 * __Dropable Pieces:__ This was planned for supporting dropping pieces (as in Shogi). It has no function at present, and should be left blank, but must be present.
 * __Captured Pieces:__ Much like dropable pieces, this has no function at present, should be left blank, but must be present. 
### CPU-only parameters
 * __isCPU:__ If true, marks this player as a CPU.
* __caution:__ A number between 0 and 1. Higher values make the CPU value its pieces more, while lower values make it more willing to sacrifice its own pieces.
* __weightCapture:__ A number between 0 and 1. Determines the CPU's preference for capturing over moving. Defaults to 1 - weightMove if not set. If neither are set, defaults to 0.8.
* __weightMove:__ A number between 0 and 1. Determines the CPU's preference for moving over capturing. Defaults to 1 - weightCapture if not set. If neither are set, defaults to 0.2.
* __weightControl:__ A number between 0 and 1. Instructs the CPU to value being able to capture more squares more than being able to move to more squares. Defaults to 1 - weightInfluence if not set. If neither are set, defaults to 0.8.
* __weightInfluence:__ A number between 0 and 1. Instructs the CPU to value being able to move to more squares more than being able to capture more squares. Defaults to 1 - weightControl if not set. If neither are set, defaults to 0.8.

# The End Conditions
    {
        "endConditions": [{
            "player": "White",
            "win": false,
            "config": "count K = 0 @ end Black"
        },
        {
            ...
        }],
        ...
    }

The End Conditions section dictates the conditions upon which to end the game. It is also an array of objects, each of which must have the following three properties:

 * __Player:__ The player this win condition applies to.
 * __Win:__ A logical value. If true, the player wins when this condition occurs. Otherwise, the player loses when this conditions occurs.
 * __Config:__ A string describing a state of the board. Right now, it only support counting pieces. It should therefore take the form ```count <piece Identifier> <equality or inequality> <amount> @ <start or end> <playerIdentifier>```. Equality or Inequality can be ```=```, ```<```, or ```>```. Amount can be any number. The last two components dictate when the condition is checked - at the start or end of a given player's turn. The example config string checks to see if White has 0 Kings left at the end of Black's turn. Note that this means Black must capture White's King - right now, Omnichess does not support checkmate.

# The Board State
    {
        "boardState": [{
            "player": "White",
            "piece": "p",
            "location": 48
        },
        {
            ...
        }],
        ...
    }

The Board State sets up the initial state of the board. It states which pieces go where, and to which player they belong. It is an array of objects. Note that locations are based on the adjacency matrix - if you did not create your own, the location 1 is in the top-left, and the numbers increase to the left and then down. The top row in chess is 1 thru 8, the second row is 9 thru 16, and so on.

# Chess Configuration File
    {
	"board": {
		"lengths": [8, 8],
		"adjacencyMatrix": null
	},
	"pieces": [{
			"move": "(0, 1d); (0, 1{2}di)",
			"capture": "",
			"moveCapture": "(1, 1d)",
			"identifier": "p"
		},
		{
			"move": "(1+, 0); (0, 1+):",
			"capture": "",
			"moveCapture": "(1+, 0); (0, 1+)",
			"identifier": "R"
		},
		{
			"move": "(1, 2)j; (2, 1)j",
			"capture": "",
			"moveCapture": "(1, 2)j; (2, 1)j",
			"identifier": "N"
		},
		{
			"move": "(1, 1)+",
			"capture": "",
			"moveCapture": "(1, 1)+",
			"identifier": "B"
		},
		{
			"move": "(1, 0)+; (0, 1)+; (1, 1)+",
			"capture": "",
			"moveCapture": "(1, 0)+; (0, 1)+; (1, 1)+",
			"identifier": "Q"
		},
		{
			"move": "(1, 0); (0, 1); (1, 1)",
			"capture": "",
			"moveCapture": "(1, 0); (0, 1); (1, 1)",
			"identifier": "K"
		}
	],
	"players": [{
			"identifier": "White",
			"color": "#0088FF",
			"direction": [1, -1],
			"dropablePieces": "",
			"capturedPieces": ""
		},
		{
			"identifier": "Black",
			"color": "#FF0000",
			"direction": [1, 1],
			"dropablePieces": "",
			"capturedPieces": ""
		}
	],
	"endConditions": [{
			"player": "White",
			"win": false,
			"config": "count K = 0 @ end Black"
		},
		{
			"player": "Black",
			"win": false,
			"config": "count K = 0 @ end White"
		}
	],
	"boardState": [{
			"player": "White",
			"piece": "p",
			"location": 48
		},
		{
			"player": "White",
			"piece": "p",
			"location": 49
		},
		{
			"player": "White",
			"piece": "p",
			"location": 50
		},
		{
			"player": "White",
			"piece": "p",
			"location": 51
		},
		{
			"player": "White",
			"piece": "p",
			"location": 52
		},
		{
			"player": "White",
			"piece": "p",
			"location": 53
		},
		{
			"player": "White",
			"piece": "p",
			"location": 54
		},
		{
			"player": "White",
			"piece": "p",
			"location": 55
		},
		{
			"player": "White",
			"piece": "R",
			"location": 56
		},
		{
			"player": "White",
			"piece": "N",
			"location": 57
		},
		{
			"player": "White",
			"piece": "B",
			"location": 58
		},
		{
			"player": "White",
			"piece": "Q",
			"location": 59
		},
		{
			"player": "White",
			"piece": "K",
			"location": 60
		},
		{
			"player": "White",
			"piece": "B",
			"location": 61
		},
		{
			"player": "White",
			"piece": "N",
			"location": 62
		},
		{
			"player": "White",
			"piece": "R",
			"location": 63
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 8
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 9
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 10
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 11
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 12
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 13
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 14
		},
		{
			"player": "Black",
			"piece": "p",
			"location": 15
		},
		{
			"player": "Black",
			"piece": "R",
			"location": 0
		},
		{
			"player": "Black",
			"piece": "N",
			"location": 1
		},
		{
			"player": "Black",
			"piece": "B",
			"location": 2
		},
		{
			"player": "Black",
			"piece": "Q",
			"location": 3
		},
		{
			"player": "Black",
			"piece": "K",
			"location": 4
		},
		{
			"player": "Black",
			"piece": "B",
			"location": 5
		},
		{
			"player": "Black",
			"piece": "N",
			"location": 6
		},
		{
			"player": "Black",
			"piece": "R",
			"location": 7
		}
	]
    }