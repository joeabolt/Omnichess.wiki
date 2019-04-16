# Overview

The notation described in this document is used throughout the project to efficiently notate a set of spaces on the board relative to a starting space. The starting space is always (0, 0). These coordinates are X and Y, respectively, with X representing horizontal movement (positive to the right of the board) and Y representing vertical movement (positive toward the far end or top side of the board).

# Basic Notation

The two most basic forms of notation are ```(1, 0)``` and ```(0, 1)```. These mean all spaces one space away in either the horizontal or vertical directions, respectively. That is, ```(1, 0)``` are adjacent spaces to the left and right, and ```(0, 1)``` are adjacent spaces forward and backward.

A larger number indicates a larger gap. ```(2, 0)``` are all spaces 2 spaces away horizontally. 

Numbers are not optional, so diagonals can be expressed with ```(1, 1)```, which indicates all spaces diagonally adjacent to the starting space.

| | | | | |
|---|---|:---:|---|---|
| |```(1, 1)```|```(0, 1)```|```(1, 1)```| |
|```(2, 0)```|```(1, 0)```|Start|```(1, 0)```|```(2, 0)```|
| |```(1, 1)```|```(0, 1)``` |```(1, 1)```| |

# Repetition

A vector can be allowed to repeat one or more times to describe a larger set. 

Note that this is the same as applying the vector again to every space included in the set from the previous repetition. This means repeating the vector ```(0, 2)``` repeated will not include the space immediately in front or behind of the starting space. However, if these spaces are occupied or do not exist, the vector will not be able to continue past them. Also note that, as a set, even if repetition would include the same space multiple times, it is never duplicated in the output set.

### Fixed Repetition

To fix the number of times a vector can repeat, use the ```{<count>}``` annotation. For example, being able to move one, two, or three spaces forward or backward would be ```(0, 1){3}```. 

These annotations can be applied to individual vector components as well. For example, ```(1, 1{3})``` marks out spaces horizontally adjacent to spaces one, two, or three units forward or backward. Alternatively, a piece with that movement must move left or right one space, and can move between one and three units forward or backward as part of the same movement.

### Infinite Repetition

The ```+``` annotation allows a vector to repeat any number of times, but at least once. For example, ```(1, 0)+``` describes a horizontal line stretching to the edges of the board from the starting space, but not including the starting space.

As with fixed repetition, this can be applied to only one component. ```(1, 1+)``` notes all spaces that are one space away horizontally and at least one space away vertically.

# Other Annotations

### Directional
The ```d``` annotation can be appended to a vector or vector component to indicate that it is directional. That is, positive values indicate the far side of the board from the player, or the right side respective to a player, and negative values indicate the left or bottom.

For example, a piece that can only move forward would use ```(0, 1)d``` while a piece that can move forward or backward may use ```(0, 1)``` and a piece that can only move backward would use ```(0, -1)d```.

| | | |
|---|:---:|---|
| |```(0, 1d)```| |
| |p| |
| | | |

### Jump
The ```j``` annotation can be appended to a vector or vector component to indicate that intervening obstacles are ignored. For movement, this does not allow movement into an occupied space, but it allows movement over an occupied space. For capture, this allows ranged capture of a piece behind a piece (effectively makes all pins into forks). While ```j``` can be applied on a fixed-length vector, it usually does not make sense to, as it has no effect then. 

A simple example is ```(1, 2)j; (2, 1)j``` which describes a standard knight's movement in chess - either two vertically and one horizontally or two horizontally and one vertically, ignoring intervening pieces.

An archer with a capture vector of ```(0, 1)+j``` can ranged capture any piece in the same vertical line as it, even if other pieces are in the way.

| | | | | |
|---|---|:---:|---|---|
| |```(1, 2)j```| |```(1, 2)j```| |
|```(2, 1)j```| | | |```(2, 1)j```|
| | |N| | |
|```(2, 1)j```| | | |```(2, 1)j```|
| |```(1, 2)j```| |```(1, 2)j```| |

### Hop
The ```h``` annotation can be appended to a vector or vector component to indicate that the squares immediately past an intervening obstacle are the only squares included. This allows pieces to "hop" past other pieces.

The grasshopper moves like a queen in chess, but must hop over other pieces. Its vectors are: ```(1, 0)+h; (0, 1)+h; (1, 1)+h```.

For movement vectors, hop captures the piece hopped over, if it is not allied. For capture vectors, hop can capture pieces in a line, excepting the first in the line. Hop should probably only be used for movement.

| | | | | | | |
|---|---|---|---|---|---|---|
|G| |p|```(1, 0)+h```| |p|```(1, 0)+h```|

### Initial
The ```i``` annotation can be appended to vector or vector component to indicate that vector can only be used on this piece's first action. For example, in chess, a pawn can move two squares forward, but only on its first action. This is why a pawn's move vectors are: ```(0, 1d); (0, 1{2}di)```.
