Our goal here is to program a clone of the famous `wc` command. In our way, we'll play a lot with lists, which is why it is a good time to read the [third chapter](https://realworldocaml.org/v1/en/html/lists-and-patterns.html) of RWO.

Create a `wc.ml` file in the `misc` directory. We'll make a thorough use of the `core` library, to obtain the desired result with a minimal number of locs. To make the functions from `core` available, start your script with the following lines:
```ocaml
#require "core"
open Core.Std
```

### Counting lines
We start by simply counting the lines of a file. Here are two useful functions for that:

* `In_channel.read_lines` of type `string -> string list`. `[In_channel.read_lines "foo"]` returns the lines of the file `"foo"` as a list of strings

* `List.length` of type `'a list -> int` which returns the length of a list.

**Q** Make a function that returns the number of lines of a file, given its path as an argument.

### Counting characters
Let's say we have a list `l = [ e1 ; e2 ; ... ; en ]` of integers and that we'd like to compute the sum of its elements.

**Q** Write a recursive function to do that. The type of your function should be `int list -> int`. Is it tail-recursive?

**Q** Write a tail-recursive version of your function.

**Q** Write yet another version using `List.fold`.

**Q** Counting the total number of characters in a file is as simple as summing the length of all lines in the file (well, not quite, there's a small trap). Using `String.length` and `List.fold`, write a function that computes the total number of characters in a file. We suppose the file is passed as the list of its lines, so the function should have type `string list -> int`.

### Counting words

The last step is to count words, that is streches of characters separated by space characters (space, TAB, etc ...). The proposed strategy is to split lines on spaces using the function `split_on_chars` of type `string -> on:char list -> string list`, and sum the number of words in each line.

**Q** Write a function that counts the number of words in a file. The expected type is `string list -> int`

### Command-line interface

The array `Sys.argv` contains the arguments passed on the command line when calling an OCaml program. It follows the same convention than in C, where the first element of the array is the name of the executable, and the other elements corresponds to the actual arguments.

**Q** Write a function `main` that searches in `Sys.argv` the name of a file, and prints the count of lines, words and characters of this file. Make it so that the program can detect and signal incorrect arguments on the command-line (for instance, check that the given path exists with `Sys.file_exists_exn`, and the path corresponds to a file (and not a directory) thanks to `Sys.is_file_exn`.
