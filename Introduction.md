# Introduction

Ark is a programming language inspired by Lisp syntactically. The language is dynamically and strongly typed, meaning that a variable can not be implicitely converted to another type, and that any variable can hold any type.

*Nota bene*: the words *terminal*, *shell* and *command line* might be used interchangeably in this tutorial

## Using the command line

To compile and launch ArkScript programs, you'll need to use the command line:
* on Windows, press `Win` + `R`, then type `cmd` and press return: a black window with a blinking cursor will spawn
* on Linux, press `CTRL` + `ALT` + `T` to open a terminal

Then, we'll have to type `Ark filename-here.ark` to execute our programs: the compilation is automatically done by the program if needed, there is no use worrying about that. :)

## Comments

A comment is a piece of code which isn't read by the compiler, thus isn't executed. It's useful to leave notes to yourself, to know why you write this or that.

They are written as following:

```
#this is a comment!

# this is also a comment
# bla # bla # this is still valid
```

## Numbers

These are valid Ark numbers: `42`, `+4`, `-12.4`.  
These are **invalid** Ark numbers: `42e10`, `12,4`.

The biggest value which can be held by a number in Ark is `1.79769e+308`.

## Strings


Strings are written using double quotes `"`, example: `"Hello, world!"`.

Unlike other languages, there aren't any *escape chars* in Ark, meaning that `\n` can't be used to add a new line in a string. To have a multi lines string, we would just write:

```
"Hello, world!
this is
a
multi lines
string!"
```

## Lists

Lists in Ark are heterogeneous, meaning that they can hold different types.

Examples:

```
[1 2]  # this is a list of 2 elements
[ 1 4    "hello"]  # this is also a valid list, this time of 3 elements

# we can also write lists using the longer notation:
(list 1 2 "hello" -4)
```

The notations `[...]` and `(list ...)` are interchangeable.

## Variables

In Ark, there are 2 types of "variables": *mutables* and *immutables*.

The immutable variables can't be modified or redefined

## Displaying text in the terminal