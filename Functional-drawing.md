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
      ignore (Vgr.render r (`Image (size, view, img)));
      ignore (Vgr.render r `End)
    )
```
There's a lot of complicated stuff in there, let's just say that we've defined a function `render` that takes an image as a first argument and a string as second argument. `[render img "drawing.pdf"]` will write the image `[img]` as a PDF file named `drawing.pdf`.
### Basic shapes