Our goal here is to program a clone of the famous `wc` command. Create a `wc.ml` file in the `misc` directory. We'll make a thorough use of the `core` library, to obtain the desired result with a minimal number of locs. To make the functions from `core` available, start your script with the following lines:
```ocaml
#require "core"
open Core.Std
```

### Counting lines
We start by simply counting the lines of a file. Here to useful functions for that:

* `In_channel.read_lines` of type `string -> string list`. `[In_channel.read_lines "foo"]` returns the lines of the file `"foo"` as a list of strings

* `List.length` of type `'a list -> int` which returns the length of a list.

**Q** Make a function that returns the number of lines of a file, given its path as an argument.
