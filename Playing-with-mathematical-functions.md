In this session, we'll try to program a handful of usual (and hopefully simple) functions to get familiar with the syntax. We'll also start using recursion and higher order functions, which are two of the three main aspects of functional programming (the third being static type inference). Put the function definitions in `misc/some_mathematical_functions.ml`.

### Simple functions

**Q** Write the square function for `floats`. Very often when asking to write a function, we'll provide its **signature**, that is its name and type. Here for instance we expect: 
```ocaml
val square : float -> float
```
A signature is a description of a set of types and values that is at the core of program organization in ML (more on that later).

**Q** Use an `if .. then .. else ..` construct to write the function that computes the absolute value of a number (`val abs : float -> float`)

**Q** Define a function `mean` with two arguments that compute the arithmetic mean of two `float` numbers. Same for the geometric mean (you'll need the `sqrt` function, see the [doc](http://caml.inria.fr/pub/docs/manual-ocaml/libref/Pervasives.html)).

The simplest function you can write is the identity, which basically returns its argument. Evaluate it in the toplevel and you should see the following signature: `val identity : 'a -> 'a`. The `'a` is called a *type variable* and the whole type means that you can apply `identity` to any other value, and will obtain a value of the same type at the end. The possibility to apply a function to values of various types is called *polymorphism* and this particular kind of polymorphism is called *parametric polymorphism*. In essence it is pretty close to [Java's generics](http://en.wikipedia.org/wiki/Generics_in_Java).

**Q** Define the function `eval` that takes two values in argument, and applies the first to the second. Check its type and describe in comments what the type means (The syntax for comments is `(* ... *)`).

`eval` is a *higher order function*, that is a function that takes functions as arguments. Here is a more complicated one:

**Q** Define a function `compose` that takes two functions as argument and returns the [composition of the two functions](http://en.wikipedia.org/wiki/Function_composition). Explain the type you obtain in comments.

These two functions can be very useful in some contexts, we'll come back to this some other time.

### Functions on 2d vectors

2d vectors can be simply represented as a pair of `float` values.

**Q** Define `origin`, `ex` and `ey` as the null vector, the unit vector of x-axis and the unit vector of y-axis respectively.

**Q** Define the function `val norm2 : float * float -> float`, which computes the Euclidean norm of a vector.

[Infix operators](http://en.wikipedia.org/wiki/Infix_operator) like +, *, ... in OCaml are just like other functions, in particular you can evaluate them in the toplevel with the following syntax:
```ocaml
# ( + );;
- : int -> int -> int = <fun>
```
You can redefine (that is mask the original definition) of the existing operators, or create new ones:
```ocaml
# let ( ++ ) x y = max x y;;
val ( ++ ) : 'a -> 'a -> 'a = <fun>
# 1 ++ 5;;
- : int = 5
```

**Q** Create new operators `+|` and `*|` for the addition between vectors and multiplication of a vector by a scalar. 

**Q** What is the norm of `ex +| 2. *| ey`?

### First steps with recursion

Recursivity is a way to solve a problem where you have basically two cases:
* either the problem is trivial and you can give the answer right away
* either the problem is difficult but you can decompose into a simpler problem of the same kind plus an easy operation. By simpler, we mean here closer to a trivial case. Let's take an example: to compute the sum of all positive integers from 0 to `n`, we should consider two cases: either `n = 0`, and in that case the sum equals 0 too; either n > 0 and then it suffices to compute the sum up to `n - 1` and add `n` to obtain the final result. Easy right? Let's do that:

**Q** Write the recursive function `val sigma : int -> int` such that `sigma n` is the sum of all positive integers up to `n`. Don't forget to use the `rec` keyword in the definition.

A note on error handling: what happens if you feed `sigma` with a negative number? It happens that OCaml does not prevent you from doing that: since the type of the function is `int -> int`, this would be perfectly legal. It depends on how you wrote the function: either it returns 0 (if you decided to complement the definition your-self), either it enters an infinite recursion (which is analoguous to infinite loop in imperative programming) -- be sure to understand why. When a function is not defined for some arguments (here for negative integers), it is called a *partial function* (otherwise it is called a *total function*). One way to react when a function is called with improper arguments is to *raise an exception*, much like in Java, Python or C++.  For now we'll just say that to signal an error you can simply call the function `failwith`, which takes a string as argument.

**Q** Rewrite the `sigma` function so that it will check its argument is correct, and fail otherwise.

**Q** Apply the same principles to write the [factorial](http://en.wikipedia.org/wiki/Factorial) function.

Now let's do something that looks more difficult but is essentially the same: the `compose` function you wrote earlier can be used to apply a function twice:
```ocaml
# let apply_twice f = compose f f;;
val apply_twice : ('a -> 'a) -> 'a -> 'a = <fun>
```
We now want to apply the function `f` `n` times where `n` is a positive integer. 

**Q** With the convention that applying a function 0 times is like applying the identity, write a function `val power : int -> ('a -> 'a) -> 'a -> 'a` that applies a function `n`times.

### Application: derivatives of a function
A common way to approximate the derivative of a function at some point is to use the [finite difference formula](http://en.wikipedia.org/wiki/Numerical_derivative#Finite_difference_formula). Use it to answer the following question:

**Q** Write the function `derivative`, such that `derivative eps f` is a function providing an approximation of the derivative of `f`. Check `derivative` on the function `square`, put the results in comment in your code.

**Q** To better test the quality of the approximation, write a function `relative_error` (see [the definition in Wikipedia](http://en.wikipedia.org/wiki/Approximation_error)).

**Q** Compute the value of the second derivative of the (natural) logarithm using a combination of `power` and `derivative`. Compare the quality of the approximation with using the exact derivative.

### Application: computing a root square by dichotomy
The definition of recursion above is a bit restrictive, it better corresponds to the notion of mathematical induction, and as a matter of fact, the recursive functions we defined up to now more or less ressemble a simple for loop in imperative programming, starting from `n` down to 0.  More generally, a recursive function simply is a function which calls itself. Here we'll see that using recursive functions, we can mimic a general while loop, but with sensibly more safety.

The goal here is to find an approximation of the square root of a number using dichotomy. Given a number `x`, the algorithm is as follows:

1. set a = 0 and b = x

2. the square root of `x` is in the interval `[a;b]`

3. compute `m` as the mean of a and b

4. if `m^2` is superior to x then set b = m else set a = m

5. go back to 2., unless b - a is inferior to some tolerance eps

6. at the end, the real square root of x is still between a and b

This algorithm was written in an imperative style on purpose, and could easily be implemented with a while loop in C.

**Q** Write a recursive function `dichotomic_square_root`, such that `dichotomic_square_root eps x` returns a pair `(a,b)` no broader than `eps` and containing the square root of `x`.

You can print strings easily with the `Printf.printf` function, which is very similar to its counterpart in C:
```ocaml
...
let () = Printf.printf "Current value of the interval: (%f,%f)\n" a b in
...
```
**Q** Modify your function to print the value of the dichotomic interval at each iteration.

### Application: Babylonian method to compute a root square

The goal here is to program an algorithm based on the [Babylonian method](http://en.wikipedia.org/wiki/Methods_of_computing_square_roots#Babylonian_method). Have a look at the Wikipedia paragraph before doing the rest of the questions.

**Q** Implement a function `val babylonionan_square_root : int -> float -> float` that computes the nth term of the recurrence in the babylonian method. For the initial term, either choose a simple value, or you can try to compute a better value using the guess described in the webpage (more difficult).

**Q** (more difficult) Modify your function so that it keeps an interval containing the value of the square root, and print this interval at each iteration.

**Q** Compare the converge rate of the dichotomic and the Babylonian version. Which method is the best?