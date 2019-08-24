# Operators

Basically, operators work as builtin functions, the only difference is in the implementation: every function which is used very often, and thus shouldn't waste execution time, are implemented as operators and directly handled by the virtual machine.

The consequence is that things like `(type +)` will raise a runtime error, because `+` is an operator and not a function.

## Mathematics

The operators are `+`, `-`, `*`, `/` (floating point division) and `mod` (floating point modulo). These are the few operators (among 2 others) which can be chained: expressions like `(+ 1 2 3 4 5 6)` are expanded by the compiler into multiple smaller operations: `(+ (+ (+ (+ (+ 1 2) 3) 4) 5) 6)`.

The operator `+` can be used to put 2 strings together: `(+ "hello world" ", I am SuperFola")`, otherwise all the mathematics operators work only on numbers.

## Comparison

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

## Lists and strings

Many list operators work as well on strings, since they are basically the same thing: a string is nothing more than a list of characters internally.

To get the length of a list or string: `(len object)`. The character `\0` at the end of the string isn't counted.

To check if a string or a list is empty: `(empty? object)`. Returns `true` if the list is equal to `[]` ; or if the string is equal to `""`, false otherwise.

To get the first element of a list or string: `(firstOf object)`. If the object is empty (length is 0), returns `nil`.

To get the tail of (everything but not the first element) a list or string: `(tailOf object)`. If the object has a length less or equal to 1, returns `nil`.

To get the head of (everything but not the last element) a list or string: `(headOf object)`. If the object has a length less or equal to 1, returns `nil`.

To get an element at a given index in a list or string: `(@ object index)`. Raises a non-recoverable runtime error if the index is out-of-range. Examples: `(@ "hello world" 4)  # "o"`, `(@ [1 2 42 64] 2)  # 42`.

## Miscellanous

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

# Builtin functions

TODO