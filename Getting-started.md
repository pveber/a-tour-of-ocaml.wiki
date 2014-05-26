Getting started
===============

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
