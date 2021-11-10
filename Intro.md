## Tris
[Tris](https://en.wikipedia.org/wiki/Tic-tac-toe) is a pen-and-paper game, very popular among children.

## Probabilities
> It is a [solved game](https://en.wikipedia.org/wiki/Solved_game), with a **forced draw** assuming [best play](https://en.wikipedia.org/wiki/Best_response) from both players.<br>
> ([Wikipedia](https://en.wikipedia.org) about Tris)<br>

This made me think that it would have been easy to code an unbeatable player. Guess what? I was wrong.<br>
I read [this article](http://www.istitutobartolo.it/hom3_notizie.php?id=107&pop=1), and I assumed that there are exactly **255.168** different combinations for a game.

## Solved game
It would have taken ages to predict all those possibilities, even if:
> [...] considering the symmetrical games (the games that appear the same by rotating the grid), are reduced to **138**.<br>
> (The same article)

In particular, according to [Wikipedia](https://en.wikipedia.org/wiki/Tic-tac-toe#Combinatorics), the win's probabilities are so distibuted:
* 91 distinct positions are won by (X)
* 44 distinct positions are won by (O)
* 3 distinct positions are drawn

## (O) combinations...
...are less than (X) combinations, since the (X) always moves first.<br>
So I chose the computer to be the (O) player, to prevent computer to always start with the same move.