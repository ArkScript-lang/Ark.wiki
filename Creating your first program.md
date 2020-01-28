# Understanding blocs

Everything surrounded by parens is a bloc in ArkScript.

*Nota bene*: A program is composed of **a single bloc**.

Example:
```clojure
1  # this is NOT a bloc
(foo 5)  # this is a bloc
(print (foo 5) -6)  # this is a bloc with another bloc inside it
[12]  # this is a bloc, since [...] is a shortcut for (list ...)
{}  # this is a bloc: {...} is a shortcut for (begin ...)
```

A variable (immutable or not) declaration is a single bloc. A function call is a single bloc. **A program is a single bloc** composed of multiple blocs following each other, using each other.

Thus, to have multiple blocs in one, we use the bloc `begin` which can take any amount of blocs you want. They will be executed one after another, in the same scope.

## Shortcuts

As seen above, there are a few shortcuts in Ark to ease programming:

* `{...}` is a shortcut for `(begin ...)`
* `[...]` is a shortcut for `(list ...)`
* `'...` is shortcut for `(quote ...)`

# Hello world

Since a program must be one bloc, we use `{}` all around our code, as following:

```clojure
{  # same as a (begin ...)

    (let a "Hello")
    (print a " world")  # remember: print puts a space between each displayed value
    # will display `Hello world
}
```

Since this is a single bloc, this is also a valid Ark script:

```clojure
(print "Hello world")
```

----

[Previous](Introduction) - [Next](Control-flow)