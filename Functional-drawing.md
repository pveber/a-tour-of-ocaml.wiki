Vector graphics is a style of drawing where images are defined by composing geometric primitives. This approach blends nicely with functional programming, and the goal today is to play a bit with these notions. We'll use the [Vg](http://erratique.ch/software/vg/doc/Vg.html) library, which we'll present briefly first. However, `Vg` is a pretty advanced tool, so I'll start giving you some code that will make its use simpler for us. Open a new file `misc/functional_drawing.ml` and paste the following code:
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

### Turtle graphics
Back in the 80's, many teachers in elementary used to screw kid's future in programming by teaching them [Turtle graphics](http://en.wikipedia.org/wiki/Turtle_graphics), which basically is an imperative programming language dedicated to graphics. There is a cursor on the screen that can move and/or draw, based on the instruction it receives. In this part, we are going to implement an interpreter for a minimal set of instructions. This interpreter will take a program on input and provide an image as its output.

Let's start defining the language. A *program* is a list of *instructions* that modify a cursor. The cursor has a direction, and either rotate of a certain angle (i.e. change its direction) or move forward (and it draws when doing so). The language in itself seems pretty boring, as you can only draw continuous lines that are a succession of segments. Yet, we'll see we can already do a couple of nice pictures with it.

**Q** Define types representing a program and an instruction

**Q** Now the interpreter: write a function `interpreter` of type `program -> path` and use it in a `render` function that takes a program and produces a picture.

**Q** Provide a program to draw a square.