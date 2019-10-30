Take note: everything right after an opening paren is a function (sometime a special function called a keyword). The only exception is when defining functions, the argument block isn't considered as a function call.

A block is a piece of code surrounded by parens, for example: `(+ 1 2 3)` or even `(print "hello")` (print returns `nil`). `(begin)` is equal to `{}`, an empty block doing nothing, with no value.

# Variables and constants

We can create variables using `mut` (as in `mutable`) and modify them using `set`. Constants are defined using `let` and can not be modified/redefined.

Example:
```clojure
(let const0 12)
(mut change-me 4)
(set change-me 42)
```

We can use the return value of another expression as a value for a variable or constant:

```clojure
(mut are-you-ok (if (= status "sad") false true))
```

To undefine a variable, we use the keyword `del`: `(del a)`. Can be useful to delete a constant and redefine it again, but it's a lot more useful when it comes to releasing huge chunks of memory (for example very big lists you don't need anymore).

# Conditions

Conditions are written using the keyword `if`, followed by a condition block (the value of the condition must be either false or true), a `then` block *and* an `else` block which is mandatory even if empty.

Example:
```clojure
(if (<= 12 a)
    (print "a > 12")
    (print "a <= 12"))
```

# Loops

Loops only exists under the form of `while` loops, with no possibly to use `break`. Thus you need to be very careful when writing the quit condition of a loop. Loops work like conditions, they need a condition block, and a body block.

Example:
```clojure
(mut continue true)
(while continue {
    (print "hello")

    (if quit-condition-here (set continue false) {})
})
```

# Functions

We define functions using the keyword `fun`, followed by an argument block and a body block. The body can be either `()` (evaluated to `nil`) or an empty begin block, shortened as `{}`. The *return value* of a function is the value of the last block executed.

We can also define closures using the keyword `fun`, by specifying which variable(s) the function should capture, using the `&var-name` notation in the argument list (the order of the variable(s) to capture isn't important and can mixed with *normal* argument(s)).

Example:
```clojure
(let foo (fun (a b) {
    (print a)
    (print b)
    (+ a b)
}))

(mut a 12)
(let closure (fun (c &a b) {
    (print c)
    (set a (+ a c b))
    (+ a b)
}))

(closure 12 14)  # c=12, b=14
# global a is still equal to 12
# internal a is equal to 12+12+14
(print a)  # 12
(print closure.a)  # we can read (but not modify) the value of the variables captured by a closure
                   # prints 38
```

# Importing code from another ArkScript souce file

This can be done through the `import` keyword, taking a string as a relative path to the file to include.

Files from standard library start with a capital letter, and can be included without giving the relative path to the file, for example:

```clojure
(import "Functional/Reduce.ark")  # will include the file into path/to/lib/Functional/Reduce.ark
```

We can also include plugins (which must use the ArkScript C++ API) with the `import` keyword. Example: `(import "console.bin")` (console.bin is a builtin module to play with the console).

ArkScript `import` rules behave as C++ include rules: code from the given file is copied then pasted into the current file, if it wasn't already included by a previous file.

# Quoting code

Quoting code doesn't behave as it does in other lisp like languages, it's only creating an anonymous function with 0 arguments. You can see it as a way to delay code execution:

```clojure
(let foo (fun (a) (print a)))
(let egg (quote (foo 1)))  # is equivalent to (let egg 'foo)
(print egg)  # will print Function @ 1
(egg)  # calling the function, will print 1
```