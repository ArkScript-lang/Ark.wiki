Functions in ArkScript are the same as the mathematical functions like `f(x) = 5 * x`: they take arguments and return a value, but can be used to achieve much more than multiplications and additions!

Imagine having to write a message like `"I have x rock(s)"`, with x varying during the execution of your script, each time the user collects a rock. You would have to fetch the player's inventory, count the rocks, then display the message. A lot of repetitions in your code, uh?  
Functions are here to help you reduce these repetitions.

# Syntax of functions

A function is declared using the keyword `fun`, and takes 2 blocs: a list of arguments, and a body.

Example:

```clojure
{
    (let test (fun (foo bar)
        (print foo bar)))
    (test 1 "hello") # prints "1 hello", return `nil` because print returned `nil`

    (let egg (fun (a b)
        (+ a b)))
    (print (egg 1 4))  # prints 5, since egg returned 1+4
}
```

*Nota bene*: if we want to create a function returning a single value, we *can't* just write `(fun () 12)`, because here, `12` is a value, not a bloc. We need to put it in a `begin` bloc, using either `(begin 12)` or `{12}`, like so: `(fun () {12})`

# Returning a value

Every function **must** return a value, even if it's `nil`. The value returned by a function is always the last bloc executed.

Example:

```clojure
{
    (let foo (fun (a b) (begin
        (set a (+ a b))
        a  # return value
    )))

    (let egg (fun (a b) (begin
        (if (< a b)
            a
            b)
        # the return value will be either a or b
        # depending on the result of the condition
    )))
}
```

# Dynamic scopes

A program is cut into scopes, and in Ark, they are *dynamic* scopes. All the variables are defined in a scope, and a scope can contain other scopes.

You can see it as an elevator capable of going down only: when you're on floor 0, you can only stay on this floor (and access variables defined in this scope) ; when you're on floor 12, you have access to all the scopes below.

Example:

```clojure
{
    (let foo (fun ()
        (print x)))
    
    (let dummy1 (fun () {
        (let x 5)
        (foo)}))
    
    (let dummy2 (fun () {
        (let x 10)
        (foo)}))
}
```

When we call `(dummy1)`, we'll see 5 displayed on the screen, and we call `(dummy2)`, we'll see 10 displayed.

Each function introduce its own dynamic scope, and have access to the previous scopes.

# Closures

Closures are functions with a prefilled set of variables. In Ark, they are created using functions and the `&` notation in the argument list of your soon-to-be closure.

Example:

```clojure
{
    (let make-a-closure (fun (name age)
        (fun (&name &age) (print name age))))

    (let closure (make-a-closure "Bob" 38))
    (closure)  # prints `Bob 38`
}
```

Closures are functions declared with at least one captured variable in the argument list. A captured variable starts with a `&`.

We can read the variables captured by a closure using the dot notation: `(print closure.name)` will print "Bob".

----

[Previous](Control-flow) - [Next](Importing-code)