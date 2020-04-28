*Nota bene*: Basically, operators work as builtin functions, the only difference is in the implementation: every function which is used very often, and thus shouldn't waste execution time, are implemented as operators and directly handled by the virtual machine.

The consequence is that things like `(type +)` will raise a runtime error, because `+` is an operator and not a function.

# Mathematics

The operators are `+`, `-`, `*`, `/` (floating point division) and `mod` (floating point modulo). These are the few operators (among 2 others) which can be chained: expressions like `(+ 1 2 3 4 5 6)` are expanded by the compiler into multiple smaller operations: `(+ (+ (+ (+ (+ 1 2) 3) 4) 5) 6)`.

The operator `+` can be used to put 2 strings together: `(+ "hello world" ", I am SuperFola")`, otherwise all the mathematics operators work only on numbers.

The function `abs` (which returns the absolute value of a number) is available by importing `"Arithmetic.ark"`.

# Comparison

The usual comparison operators are: `<`, `>`, `<=`, `>=`, `=`, `!=`, and take only two arguments which must have the same type.

Examples:
```clojure
(< 3 4)  # true
(>= -3 4)  # false, -3 is < 4
```

The operators `<`, `>`, `<=`, `>=` have been specialized to work with numbers and strings only (who would want to compare booleans using `<`?). Otherwise, the operators `=` and `!=` work with all the types, only the arguments have the same type of course:

```clojure
(= nil 1)  # false, can not compare

(let a 1)
(= 1 a)  # true

(let b [1 2 3])
(= [1 2 3] b)  # true
```

# Lists and strings

Many list operators work as well on strings, since they are basically the same thing: a string is nothing more than a list of characters internally.

To create a list, use either `(list elements...)` or `[elements...]`. This is basically the same thing, the second one is just a shorthand.

To get the length of a list or string: `(len object)`. The character `\0` at the end of the string isn't counted.

To check if a string or a list is empty: `(empty? object)`. Returns `true` if the list is equal to `[]` ; or if the string is equal to `""`, false otherwise.

To get the first element of a list or string: `(firstOf object)`. If the object is empty (length is 0), returns `nil`.

To get the tail of (everything but not the first element) a list or string: `(tailOf object)`. If the object has a length less or equal to 1, returns `nil`.

To get the head of (everything but not the last element) a list or string: `(headOf object)`. If the object has a length less or equal to 1, returns `nil`.

To get an element at a given index in a list or string: `(@ object index)`. Raises a non-recoverable runtime error if the index is out-of-range. Examples: `(@ "hello world" 4)  # "o"`, `(@ [1 2 42 64] 2)  # 42`.

To add one or more elements to a list: `(append list objects...)`. A new list is returned.

To merge multiple lists: `(concat list1 list2...)`. A new list is returned.

To get a portion of a string: `(sliceStr string start length)`. Returns a new string, need to import `"Slice.ark"` from the standard library.

To split a string into multiple strings inside a list, given a separator: `(split string sep)`. `sep` must be a string composed of a single character. Need to import `"Split.ark"` from the standard library.

To reverse a string: `(reverseStr string)`. Returns a new string, need to import `"Reverse.ark"` from the standard library.

To create a list of `n` elements with a given value: `(fill n value)`.

# Miscellanous

To check if any value is equal to nil: `(nil? value)`. Returns either `true` or `false` ; `(= nil value)` does the same thing.

To ensure a condition is true: `(assert condition error-message)`. Raises a runtime error if the condition is `false`, not recoverable, and prints the `error-message` which must be a string. Example: `(assert (= value 12) "Value must be equal to 12!")`.

To convert a string to a number: `(toNumber value)`. Returns `nil` if the conversion failed.

To convert any value to string: `(toString value)`.

The 2 other operators which can be chained are `and` and `or`, they only take booleans. Examples: `(and true true false)  # false` because all the values must be equal to `true`, `(or false true false)  # true` because at least one value must be equal to `true`.

To get the type of a value (returns a string): `(type object)`. The types are:
* `"List"`
* `"Number"`
* `"String"`
* `"Function"` for user-defined functions
* `"Nil"` for `nil`
* `"Bool"` for `true` and `false`
* `"CProc"` for C-implemented functions
* `"Closure"` for user-defined closure

To check if a closure has a given field: `(hasField closure "field")`. Returns a boolean.

To get current unix timestamp in seconds (with precision in milliseconds): `(time)`. Returns a number.

A try/catch/throw implementation is available by importing `"Exceptions.ark"`, and can be use as following:

```clojure
{
    (import "Exceptions.ark")

    (let invert (fun (x) {
        (if (= 0 x)
            (throw "can not divide by zero")
            (return (/ 1 x)))}))
    
    (try (invert 0)
        (fun (inverted) (print inverted))
        (fun (error) (print error)))

    # will print "can not divide by zero"
}
```

Ranges can be created by importing `"Range.ark"` and can be used as following:

```clojure
{
    (import "Range.ark")

    (let it (range 5 10))  # the iterator will go from 5 included to 10 excluded
                           # and return nil if you try to use it when it has reach the end
    (while (= false (nil? it))
        (print (it)))
}
```

A switch implementation is available by importing `"Switch.ark"` and can be used as following:

```clojure
{
    (import "Switch.ark")

    (let foo "abc")
    (let egg (fun (x) (print x)))

    (switch foo [
        ["abc" '(egg "found the value")]  # functions to execute must be quoted, otherwise
                                          # they would executed when declaring the switch
        ["def" '(egg "is the value 'def'?")]
        ["ijk" '(print "hello" "world")]  # we can give any quotable code block
    ])
}
```

# IO

To display any value to the shell: `(print values...)`. Returns `nil`.

To get a string from the user: `(input prompt)`. The prompt is not mandatory and must be a string if given.

To write to a file: `(writeFile filename mode content)`. The filename must be a string (raises a non-recoverable runtime error if the file doesn't exist if the mode is `"a"`), the mode is optional and can be either `"a"` (append to file) or `"w"` (erase file and write all), the content can be of any type.

To read the content of a file: `(readFile filename)`. The filename must be a string (raises a non-recoverable runtime error if the file doesn't exist). Returns a string.

To check if a file exists: `(fileExists? filename)`. The filename must be a string. Returns a boolean.

----

[Previous](Importing-code)