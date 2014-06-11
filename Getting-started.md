### Install OPAM
OCaml is available on Linux, MacOS and Windows platforms and can be installed in various ways. We'll use [OPAM](http://opam.ocaml.org/), which is a source-based package manager. OPAM is available on Debian/Ubuntu with a simple
```bash
sudo apt-get install opam
```

To setup a fresh install of OCaml:
```bash
opam init --comp=4.01.0
```
and follow instructions. This command will download the compiler, compile and install it. At the end of the installation, accept the modification of your `.bashrc` and do not forget to 
```bash
eval `opam config env`
```
Note that in case you're using `csh` instead of `bash` (no, really?), you shoud instead
```sh
eval `opam config env --csh`
```

We'll need a few libraries to get started, and that's what OPAM's for:
```bash
opam install utop core
```

### Using the toplevel
A simple way to program in OCaml is to use the **toplevel** (or interpreter). Like in python or R, a toplevel is a program that lets you enter OCaml expression and evaluates them. This kind of program is known as a [REPL](http://en.wikipedia.org/wiki/Read%E2%80%93eval%E2%80%93print_loop). `utop`, which we have just installed, is an advanced toplevel for OCaml. Try to run it and compute a couple of simple arithmetic expressions:
```ocaml
        OCaml version 4.01.0

# 0;;
- : int = 0
# 1 + 1;;
- : int = 2
```
In addition to evaluating the expression, the toplevel infers its type, here an `int` which is the basic OCaml type for bounded integers. You can also name a result with a `let` construct to reuse it afterwards:
```ocaml
# let a = 1;;
val a : int = 1
# a + 41;;
- : int = 42
```
Here, the toplevel knows we are dealing with integers because there are strict lexical conventions to distinguish from floats:
```ocaml
# let x = 2.;;
val x : float = 2.
# x ** 2.;;
- : float = 4.
# x ** 2. /. 42. -. 0.5;;
- : float = -0.404761904761904767
```

The toplevel has a number of predefined values available, that are documented in [this page](http://caml.inria.fr/pub/docs/manual-ocaml/libref/Pervasives.html) of the manual. Notably, it has a handful of usual mathematical functions. To see them, check the section of the afore mentionned manual page dedicated to floating-point arithmetic. 

To call a function (we say apply a function to an argument), just put an argument at its right side:
```ocaml
# cos 0.;;
- : float = 1.
# cos (0.);;
- : float = 1.
# cos(0.);;
- : float = 1.
# exp 0. *. 2.;;
- : float = 2.
```
Note that by surrounding the argument with parentheses, and sticking the function to it, we obtain the usual notation for function call. In functional programming, it is considered more convenient to drop them when possible. Note also (last expression) that function application has syntactic priority over binary operators: `exp 0. *. 2.` exactly means `(exp 0.) *. 2.`.

**QUESTION** Open a file named `misc/getting_started.ml`, define a variable `pi`, which has the expected value. Then eval the file in the toplevel using the directive #use (see below). An easy way to compute ![img](http://www.sciweavers.org/tex2img.php?eq=%5Cpi&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=0) is to use [particular values of sin/cos](http://en.wikipedia.org/wiki/List_of_trigonometric_identities#A_useful_mnemonic_for_certain_values_of_sines_and_cosines), and the inverse trigonometric functions (check the manual to find 'em). At the end you should obtain something like that:
```ocaml
# #use "misc/getting_started.ml";;
val pi : float = 3.14159265358979312
```
Now that you have made your first steps, I recommend reading [this chapter](https://realworldocaml.org/v1/en/html/a-guided-tour.html) and [this one](https://realworldocaml.org/v1/en/html/variables-and-functions.html). Just read them quickly, we'll have many occasions to come back on these notions.
