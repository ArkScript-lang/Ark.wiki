# Coding in Ark

* Each file of the standard library should start with an uppercase letter.
* Blocks like function, loops, conditions, should be on multiple lines:
```clojure
(fun (arg1 arg2) {
    (while (< arg1 arg2) {
        (set arg1 (+ arg1 arg2))
    })

    (if (= arg1 12)
        arg2
        (* arg1 4)
    )
})
```
* Each subblock must be indented by 4 spaces
* The C block notation and the Lisp block notation are accepted as long as they don't get mixed up in the same file:
    * C block notation:
    ```clojure
    (if (= true a) {
        # then
        (set b false)
        (print "ok")
    }
    {
        # else
        (set b 12)
        (print "nope")
    })
    ```
    * Lisp block notation:
    ```clojure
    (if (= true a)
        (begin
            (set b false)
            (print "ok"))
        (begin
            (set b 12)
            (print "nope")))
    ```
* A space should be left after the `#`: `# comment`

## Naming conventions

All functions in `lib/` should be named using camelCase, and optionally with a suffix if there can be a conflict between two functions, for example: `reverseStr` and `reverseList`.

All functions from the modules should be named using camelCase, with their namespace(s), for example: `sf::Window::Graphics::RenderWindow` will become `sfWindowGraphicsRenderWindow`.