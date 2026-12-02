# C Pool - Day 08

An exercise in dynamic memory allocation and string parsing. `my_str_to_word_array` splits a string into words and stores them in a null-terminated array of strings. The repository also includes the shared C Pool library.

Completed as part of the Epitech Barcelona minor.

## Techniques covered

- Tokenization of a C string into separate words.
- Dynamic allocation of a null-terminated array of strings.

## Build and run

These exercises provide functions you can call from a small C test program. Include `my.h` and call `my_str_to_word_array("hello world")` from your own `main`.

To compile the exercise source from the repository root:

```sh
cc -Iinclude -c my_str_to_word_array.c lib/my/my_strncpy.c
```

Link the resulting object file(s) with your test program and any helper functions they call, then run the resulting executable.
