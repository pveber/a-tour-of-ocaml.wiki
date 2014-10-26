Vector graphics is a style of drawing where images are defined by composing geometric primitives. This approach blends nicely with functional programming, and the goal today is to play a bit with these notions. We'll use the [Vg](http://erratique.ch/software/vg/doc/Vg.html) library, which can be installed with `opam`:
```bash
$ opam install vg uutf otfm
```
We shall present the library briefly first. However, `Vg` is a pretty advanced tool, so I'll start giving you some code that will make its use simpler for us. Open a new file `misc/functional_drawing.ml` and paste the following code:
```ocaml
#require "uutf"
#require "vg"
#require "vg.pdf"
#require "core"

open Core.Std
open Gg
open Vg

let render img fn =
  let aspect = 1. in
  let size = Size2.v (aspect *. 100.) 100. (* mm *) in
  let view = Box2.v P2.o (Size2.v aspect 1.) in
  let xmp = Vgr.xmp () in
  let warn w = Vgr.pp_warning Format.err_formatter w in
  Out_channel.with_file fn ~f:(fun oc ->
      let r = Vgr.create ~warn (Vgr_pdf.target ~xmp ()) (`Channel oc) in
      ignore (Vgr.render r (`Image (size, view, I.move (V2.v 0.5 0.5) img)));
      ignore (Vgr.render r `End)
    )

let cut_outline path img =
  let area = `O { P.o with P.width = 0.04 } in
  I.cut ~area path img
```
There's a lot of complicated stuff in there, let's just say that we've defined a function `render` that takes an image as a first argument and a string as second argument. `[render img "drawing.pdf"]` will write the image `[img]` as a PDF file named `drawing.pdf`. We'll introduce the rest later.

### Constant images

The most basic image is one with the same color everywhere, a *constant* image. To build such an (admitedly boring) image, use the function `I.const`:
```ocaml
let constant_image = I.const Color.blue
```
And then render it to a PDF:
```ocaml
let () = render constant_image "constant_image.pdf"
```
How crazy is that? Note that other basic colors are provided by the `Color` module, which is defined in another library called [Gg](http://erratique.ch/software/gg/doc/Gg). Gg provides basic operations on 2D vectors and colors (well not only that, but that's what we'll be using). Have a look at the [documentation](http://erratique.ch/software/gg/doc/Gg.Color.html) of the `Color` module and pick a fancier color. For instance, I like this color better:
```ocaml
let constant_image = I.const (Color.v 0.1 0.4 0.8 1.)
```

### Drawing shapes
To draw a shape, you have to define its contour, which is called *path* in `Vg`. To obtain an image from a path, you have to use the *cut* operation, which literrally cuts (like with cissors) an image following the path you provide, and that makes a new image. Let's show an example:
```ocaml
let circle_path = P.empty >> P.circle (V2.v 0. 0.) 0.4
let disc_image = I.cut circle_path constant_image
```
Some explanations here. `P.empty` is an empty path, it has type `path`. `P.circle` has type `V2.t -> float -> path -> path`, which means that `P.circle m x p` adds to the path `p` the circle of center `m` and radius `p`. The operator `>>` is just the apply function as we have seen [previously](https://github.com/pveber/a-tour-of-ocaml/wiki/Playing-with-mathematical-functions), it has type `'a -> ('a -> 'b) -> 'b`. This operator is useful to make syntactically clear that the circle comes after `p`: compare `P.circle m x p` and `p >> P.circle m x`. Now render the image to see what happens.

We'll introduce more ways to draw paths, but before that we need one last operation on images: bleding. This is basically merging two images, putting one on top of another. Here is an example:
```ocaml
let background = I.const (Color.gray 0.9)
let disc = I.cut circle_path constant_image
let disc_on_background = I.blend disc background
```
Render the image and see what happens.

**Q** Make a diagram to show the relative sizes of planets in the solar system (you can find the data on [Wikipedia](http://en.wikipedia.org/wiki/Solar_System)). You should build a list of images and use `List.fold` to blend them. Also, use appropriate colors!

When cutting an image, it is possible to specify that we want only a tiny area around the path. This is what the function `cut_outline` does:
```ocaml
let circle_image = cut_outline circle_path (I.const Color.black)
```


### More shapes
More formally, paths are defined as a list of disconnected *subpaths*, and each subpath as a list of connected (possibly) curved segments. Here is how to build a rectangle with a triangle inside:
```ocaml
let triangle_in_rectangle_path =
  P.empty >>
  P.sub (V2.v (-. 0.2) (-. 0.2)) >>
    P.line ~rel:true (V2.v 0.4 0.) >>
    P.line ~rel:true (V2.v 0. 0.4) >>
    P.line ~rel:true (V2.v (-. 0.4) 0.) >>
    P.line ~rel:true (V2.v 0. (-. 0.4)) >>
  P.sub (V2.v (-. 0.1) (-. 0.1)) >>
    P.line ~rel:true (V2.v 0.2 0.) >>
    P.line ~rel:true (V2.v (-. 0.1) 0.1) >>
    P.line ~rel:true (V2.v (-. 0.1) (-. 0.1))
let triangle_in_rectangle_image = cut_outline triangle_in_rectangle_path (I.const Color.black)
```
The `rel` argument, when set to `true` indicates that the argument should be understood as a relative displacement with respect to the previous point. Without it, the vector is interpreted as absolute coordinates.

**Q** Write a function like `P.circle`, which adds a quadrilateral to a path. The expected type is `V2.t -> V2.t -> V2.t -> V2.t -> path -> path`. Draw an image to test your function.

The `Gg` library is pretty useful for vector calculations, notably thanks to the redefinition of infix operators `+`, `-` and `*`. This can be pretty useful with the notation that allows to open a module locally: if I have a module `M` defining a function `f` and a value `x`, I can write `M.(f x)` instead of `M.f M.x`. Hence, to use infix operators from `V2`, I can write expressions like `V2.( 4.5 * (x - y) + z )` where `x`, `y` and `z` are of type `V2.t`.

**Q** Let A and B be 2 points, we define A' as the barycenter of A and D with weights 0.9 and 0.1 respectively. Write a function that computes the coordinates of A' from A and B. The expected type is `V2.t -> V2.t -> V2.t`.

**Q** Let ABCD a square. If we build A', B', C' and D' as the barycenters (as defined above) of (A,B), (B,C), (C,D) and (D,A) respectively, then A'B'C'D' is still a square. Illustrate this theorem with a picture!

**Q** Using the previous construction, write a recursive function that draws nested squares: a square with a square inside that has a square inside that has a square inside... n times. Any idea what kind of curve is thus drawn? This is a rather hairy question (hint: if A, B, C and D were flies such that A flies after B, B after C, C after D and D after A, you'd observe similar curves).

### Interlude: Koch strings
We now turn for a moment to a very famous notion in theoretical computer science named *rewriting systems*, which is basically a means to generate strings using simple rules. Rather than a complicated definition, let's give an example. Start from the string "S", and apply the rule that "S" should be replaced by "AS". Of course, you obtain "AS". Now if you do it again and again, you obtain "AAS", and "AAAS", and "AAAAS"... etc. In terms of regular expression, you thus generate strings corresponding to A*S (any number of A's followed by a S). Here is another one: start with "S" and apply the rule "S -> SS". From "S", we obtain "SS" and this time the rule can be applied twice, giving "SSSS", and "SSSSSSSS" and so on. We obtain strings where "S" is repeated a power of two times.

In the following, we'll call *Koch strings*, strings generated from the string "F" with the rule `F -> FLFRRFLF`. The first Koch string is "F", the second is "FLFRRFLF", the third is "FLFRRFLFLFLFRRFLFRRFLFRRFLFLFLFRRFLF" and so on. Our goal for now is to generate them in OCaml. We could represent these strings with OCaml strings, but we can do better (as in safer), by defining the *alphabet* for these strings:
```ocaml
type koch_alphabet = F | L | R
type koch_string = koch_alphabet list
```

**Q** Write a function `koch_string` that generates the nth Koch string. Hint: use a proper combination of `List.map` and `List.concat`. Ideally your function should be obtained by applying a more general function that could be used for other rewriting systems on different alphabets.

**Q** What is the 5th Koch string?

### Turtle graphics
Back in the 80's, many teachers in elementary used to screw kid's future in programming by teaching them [Turtle graphics](http://en.wikipedia.org/wiki/Turtle_graphics), which basically is an imperative programming language dedicated to graphics. There is a cursor on the screen that can move and/or draw, based on the instruction it receives. In this part, we are going to implement an interpreter for a minimal set of instructions. This interpreter will take a program on input and provide an image as its output.

Let's start defining the language. A *drawing program* is a list of *graphic instructions* (or orders) to a cursor. The cursor has a direction, and either rotates on itself of a certain angle (i.e. changes its direction) or moves forward (drawing on its way). The language in itself seems pretty boring, as you can only draw continuous lines that are a succession of segments. Yet, we'll see we can already do a couple of nice pictures with it.

**Q** Define types representing a drawing program and a graphic instruction

**Q** Now the interpreter: write a function `path_of_drawing_program` of type `drawing_program -> path` and use it in a `render` function that takes a program and produces a picture.

**Q** Provide a program to draw a square.

### Koch curve
Remember the Koch string? Imagine we give the following meaning to the letters of the alphabet: `F` would mean "move forward of one unit", `L` "turn left of 30°" and `R` "turn right of 30°". Then we could transform a string into a curve!

**Q** Write a function that transforms a Koch string into a drawing program. Beware: choose an appropriate distance when moving forward, so that the curve fits on the paper! Also note that rotation angles are in radians.

**Q** Make a function that assemble the pieces together and renders a Koch curve in PDF!

For the record, the "real" Koch curve is the limit of the nth Koch curve we've drawn when n tends to infinity. It is one of the earliest fractals and is one example of function that continuous everywhere but differentiable in no point. 

This curve is better known as its ["snowflake" variant](http://en.wikipedia.org/wiki/Koch_snowflake#mediaviewer/File:KochFlake.svg). 

**Q** Find a starting point (other than `F`) such that you obtain the snowflake instead of the curve.

Actually with `Vg`, there is more efficient way to draw the snowflake, once we have the curve, by rotating and moving the curve to produce two other copies of it, and blend the three images together.

**Q** Use the functions `I.scale`, `I.rot` and `I.move` to produce an image of the snowflake from an image of the curve. 

### Playing with fractals

**Q** Draw the curve corresponding to the following rewriting system: start from "F" and apply the rule F -> FLFRFRFLF" where `F` means "step forward one unit", `L` "turn left 90°", `R` "turn right 90°". This is a variant of the Koch curve.

**Q** Another one, known as the Sierpinski triangle. Start from "A" and this time apply two rules: "A -> B−A−B" and "B -> A+B+A", where `A` and `B` mean "step forward one unit", `+` "turn left 60°", `-` "turn right 60°"

**Q** Another one, known as the Dragon curve: start from "FX", and apply rules "X -> X+YF" and "Y -> FX-Y" where `F` means "step forward one unit", `+` "turn left 90°", `-` "turn right 90°", and `X` and `Y` do nothing.

Acknowledgement: all these examples were taken from the excellent [Wikipedia page](http://en.wikipedia.org/wiki/L-system) on L-systems.