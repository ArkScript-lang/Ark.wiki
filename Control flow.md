We know how to create variables, lists, strings and numbers, and how to display them in the terminal. Now, what if we wanted to add some conditions, for example we ask the age of the user and check if it is above 18 or not to display different messages? Or what if we wanted to print 100 times "I shall not tell lies" (Harry Potter, The Order of the Phoenix)?

Two keywords will be very handy: `if` and `while`.

# Conditions

A condition is created using the keyword `if`, as following: `(if cond then else)`.

As you can see, it takes 3 other blocs: a condition, a then-clause (if the condition is true) and an else-clause (if the condition is false). Even if you don't have an else-clause, you **must** specify it, using the empty bloc `()`.

Example:

```clojure
{
    (let age 14)  # we'll say the user inputed the value 14
    (if (>= age 18)
        (print "You can come in")
        (print "Go away, you're too young!"))
}
```

As you can see, we used the function `>=` to compare `age` and the value `18`. It returns a boolean, as well as its siblings: `<`, `>`, `<=`, `!=` and `=`. They all take 2 arguments and can raise a type error if you pass 2 heterogeneous values, for example:

```clojure
(= "hello world" 12)  # type error: arguments of `=' must have the same types
(< -12 13)  # true
```

# Loops

A loop is defined using the keyword `while`, and takes 2 other blocs to create: `(while cond body)`. While the `condition` is true, the `body` will be (re)executed, as many times as needed.

Example:

```clojure
{
    (mut continue true)
    (while (= continue true)
        (print "hello"))

    # this is the same code:
    (while continue
        (print "hello"))
}
```

----

[Previous](Creating-your-first-program) - [Next](Functions-and-closures)