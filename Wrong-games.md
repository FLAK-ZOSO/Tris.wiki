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
...

# How to solve it?
...