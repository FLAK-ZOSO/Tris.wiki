**Wrong games** are those matches in which the human player makes a wrong move, so that the computer can manage to win even if it plays bad moves.

# About matches
The structure of the `.json` file used to store the games is like this:
```json
{
    "69": ["1", "3", "4", "2", "7", null, null, null, null, false]
}
```
To get a winning match similar to the current one, the `Moves.Moves.winningEqualsList()` function searches for a `true` value at `dictionary['ID'][-1]`.

# Problem
The problem, as often with machines learning from humans, is when the human does something wrong, and the computer can't understand that it's a wrong move.
### Example
Imagine a match like this:
```python
>>> m.list2 # Moves.list2 is the list of int moves
[1, 3, 5, 6]
```
**THEN** the human player should simply win the game playing `9`, and the saved match would be...
```json
["1", "3", "5", "6", "9", null, null, null, null, false]
```
...and the `bool(game[-1])` value would be `False` (in Python), so it wouldn't be in the `Moves.winningEqualsList()`.<br>

**BUT** imagine if the human player makes a mistake, and plays `2`, then the computer will have a possibility of `25%` (there are only 4 boxes still avaiable) to win.<br>
The result would be...
```json
["1", "3", "5", "6", "2", "9", null, null, null, true]
```
...and the `bool(game[-1])` value would be `True` (in Python), so it would be in the `Moves.winningEqualsList()`.<br>

If there's a new game which begins with `[1]`, the computer will think the best move is `3`, since in the previous game `[1, 3]` led it to victory.<br>

### And so?
The human's mistakes can be used by human player to always defeat the computer, since the `game()` function looks for a "winning equal" before a "losing equal" when choosing a move (at least with `V <= v2.0.0`).
```python
if (m.hasEquals()):
    if (m.hasWinningEquals()): 
        case = int(m.winningEqualsList()[-1][m.counter])
    else:
        ...
        for game in m.equalsList(): # It includes also lost games
            ...
```
The human can so make the computer think that the move (in the example `3`) is correct, and then defeat it simply playing the same moves each time. 
It isn't really fun to play against an always-losing computer, but it's an unacceptable weakness for the project's scope.


# How to solve it?
...