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

