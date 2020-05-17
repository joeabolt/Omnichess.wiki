Don't do weird definitions based on relative positioning, do it based on defined actions

E.g., define the whole language for moves and captures, but then define checkmate as no valid actions and enemy pieces can attack

## Commands
```[action] valid for [..inputs]``` ```[action] not valid for [..inputs]```  
Evaluate to true if [action] would evaluate to true (at left) or false (at right) for the given inputs; false otherwise.

```set [input] [variable] to [value]```  
Always evaluates to true if well-formed.

```get [input] [variable]```  
Evaluates to the value of the variable for the given input.

```[action] [..inputs]``` ```try [action] [..inputs]``` ```elsetry [action] [..inputs]``` ```else [action] [..inputs]```  
Executes the given action. Evaluates to true if the action completes successfully, false otherwise. The try, elsetry, else construct allows branching - trying another action if the first failed. Once one action in a try-else chain succeeds, all elsetry and else commands are skipped and the next command is executed.

```[condition] applies to [target]``` ```[condition] does not apply to [target]```  
Evaluates to true if the condition currently applies (left) or does not apply (right) to the specified target.

```[vector] reaches [location] from [location]``` ```[vector] does not reach [location] from [location]```  
Evaluates to true if the VectorSet extended from the second LocationSet reaches every location in the first LocationSet. Somewhat intended to be used with individual locations for most sensibility.

```[variable] in [variable]``` ```[variable] not in [variable]```  
Test for set inclusion. Makes most sense to test equality between pieces, locations, et cetera.

```[player] wins``` ```[player] loses```
Always evaluates to true. If all players but one have lost, the game ends and the remaining player wins. If a player is designated the winner, the game ends and all other players lose.

## Data Definitions
```Piece{X{+|-|}, [allied|enemy|], [...legal state-value pairs]}```  
Defines a PieceSet. If multiple PieceSets satisfy, each is tried in turn. E.g., ```Piece{1, allied}``` will be tried for each allied Piece until one resolves. Can be set to grab exactly X, X or more, or X or fewer. Can select only allied, only enemy, or either pieces. Can additional define constraints by the Piece values. For a complete example: ```Piece{1+, allied, royal=true}```.

```Location{X{+|-|}, {empty|piece|}, [...legal state-value pairs on the piece]}``` or ```Location{[...coords]}```  
Defines a LocationSet. If multiple LocationSets satisfy, each is tried in turn. Can select exactly X, X or more, or X or fewer. Can specify only empty or only occupied locations. Can also be set with coordinates, which always selects one location and due to disambiguation only works on 2D or higher-dimensional boards.

```Vector{[...offsets], [...jump, hop, repeat, directional]}```  
Defines a VectorSet.

```Player{[..legal state-value pairs]}```
Defines a PlayerSet.

## Rough draft of chess
```
Pieces: [
  {
    name: "K",
    moveVectors: ["Vector{0,1}", "Vector{1,0}", "Vector{1,1}"],
    moveCaptureVectors: ["Vector{0,1}", "Vector{1,0}", "Vector{1,1}"],
    rangedCaptureVectors: [],
    royal: true
  },
  {
    name: "N",
    moveVectors: ["Vector{1,2, jump}", "Vector{2,1, jump}"],
    moveCaptureVectors: ["Vector{1,2, jump}", "Vector{2,1, jump}"],
    rangedCaptureVectors: [],
    royal: false
  },
  {
    name: "p",
    moveVectors: ["Vector{0,1,directional}"],
    moveCaptureVectors: ["Vector{1,1, directional}", "Vector{-1,1, directional}"],
    rangedCaptureVectors: [],
    royal: false
  }
]
Conditions: [
  {
    name: "check",
    appliesTo: "player",
    conditions: ["capture valid for Piece{1+, enemy}, Piece{1+, allied, royal=true}"]
  },
  {
    name: "checkmate",
    appliesTo: "player",
    conditions: ["top-level-action not valid for Piece{1, allied}, Location{1}", "check applies to target"],
    onTrue: ["target loses"]
  }
]

Actions: [
  {
    name: "top-level-action",
    visible: true,
    inputs: ["Piece{1, allied}", "Location{1}"],
    beforeValidation: [],
    actions: [
      "try move_to input0 input1",
      "else capture input0 (get input1 occupants)"
    ],
    afterValidation: []
  },
  {
    name: "move_to",
    visible: false,
    inputs: ["Piece{1, allied}", "Location{1, empty}"],
    beforeValidation: ["(get input0 moveVectors) reaches input1 from (get input0 location)"],
    actions: ["set input0 location to input1"],
    afterValidation: ["check does not apply to (get input0 player)"]
  },
  {
    name: "rangedCapture",
    visible: false,
    inputs: ["Piece{1}, "Piece{1}"],
    beforeValidation: ["(get input0 rangedCaptureVectors) reaches input1 from (get input0 location)"],
    actions: ["set input1 location to null"],
    afterValidation: ["check does not apply to (get input0 player)"]
  },
  {
    name: "moveCapture",
    visible: false,
    inputs: ["Piece{1}", "Piece{1}"],
    beforeValidation: ["(get input0 moveCaptureVectors) reaches input1 from (get input0 location)"],
    actions: [
      "set input0 location to input1",
      "set input1 location to null"
    ],
    afterValidation: ["check does not apply to (get input0 player)"]
  },
  {
    name: "capture",
    visible: false,
    inputs: ["Piece{1}", "Piece{1}"],
    beforeValidation: ["(get input0 player) not in (get input1 player)"],
    actions: ["try rangedCapture input0 input1", "else moveCapture input0 input1"],
    afterValidation: []
  }
]
```