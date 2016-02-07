# Understanding fold

The first and foremost feature of a functional language is that variables can't be modified (they are said to be *immutable*). A direct implication of this is that `for` or `while` loops become useless: since iterations can't modify variables, they are doomed to reproduce the same calculation each time. In functional programming, loops are replaced by *recursive functions* to perform iterative calculations. Let us start with an example.

## Sum of integers

Given a list of $n$ integers $x_1,\dots,x_n$, 